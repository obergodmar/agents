# Parallel branches with Git worktrees and devenv

Use one main clone and a separate working directory for each active branch. Worktrees share Git history and refs, while editors, terminals, and agents operate on separate checked-out files. This avoids repeated clones and switching the main checkout between tasks. The workflow is language-independent: inspect the repository before choosing setup commands, settings files, dependency directories, or build outputs. A package manager, application, and `.env` file are not prerequisites.

## Choose the layout

Select these values for the repository and record them in project instructions:

- `rootRepo`: the main clone, retained as the repository anchor.
- `worktreesPath`: a persistent directory outside the main checkout and environment caches.
- `environmentRoot`: the selected devenv configuration directory.
- Optional paths to shared application environment files.

A useful convention is `<worktreesPath>/<full-branch-name>`: `feat/search` becomes a nested directory. Git does not require this mapping. Never put worktrees in `.devenv`, `.direnv`, or disposable caches. Retain the main clone because linked worktrees refer to its Git metadata.

## Create or reopen a task

Inspect `git status --short` and `git worktree list --porcelain`. Follow project naming conventions and the selected base. In these examples, shell variables contain the user-selected paths and branch names.

For an existing local branch:

```sh
git -C "$rootRepo" worktree add "$worktreesPath/$branch" "$branch"
```

For a new branch from an explicit base:

```sh
git -C "$rootRepo" worktree add -b "$branch" "$worktreesPath/$branch" "$startPoint"
```

For a branch available only as an origin remote-tracking ref:

```sh
git -C "$rootRepo" worktree add --track -b "$branch" "$worktreesPath/$branch" "refs/remotes/origin/$branch"
```

Fetch when current remote state is required; creation does not refresh refs. Preserve the selected source rather than resetting a local branch to its remote implicitly.

A branch normally cannot be checked out in two worktrees. Reuse its existing worktree or arrange an explicit move. If the main checkout holds the branch and relocating that task is authorized, inspect changes and switch it to a suitable free branch or detach it at the same commit. Do not force duplicate checkouts or silently move uncommitted changes.

## Declare the environment and commands

When the project uses devenv, keep toolchain versions, packages, selected paths, and command declarations in `devenv.nix`. If it instead uses a flake development shell, another environment manager, or no environment wrapper, preserve that entrypoint; Git worktrees do not require devenv. Preserve the existing ownership model: configuration may be tracked in the repository or shared externally. Do not relocate an established environment solely to adopt worktrees.

For an external environment, a checkout-local `.envrc` can use `source_env` to load the selected environment's `.envrc`. Exclude local-only glue through Git's exclude file when it should not be committed. In linked worktrees `.git` is a file; obtain metadata paths through Git, such as `git rev-parse --git-path info/exclude`.

Run project commands from the target worktree with an explicit environment entrypoint:

```sh
cd "$worktreesPath/$branch"
direnv exec "$environmentRoot" <project-command>
```

Use a configured checkout entrypoint instead if that is how the environment is loaded. Verify activation preserves the working directory and that tooling satisfies the selected branch's manifests. Shared tooling does not resolve incompatible runtime requirements automatically.

When implementing a helper through `scripts.<name>` in devenv, use this contract:

- Validate literal branch names with Git; reject path traversal and symlink escapes.
- Reuse an existing path only after checking its repository, worktree root, and branch. Preserve dirty changes.
- Use the existing local branch, an agreed remote-tracking ref, or a new branch from the selected base. Never overwrite refs or occupied paths silently.
- Create only agreed environment links; preserve and report conflicting files.
- Print only the absolute worktree path on stdout. Send diagnostics and hook output to stderr; propagate failures.

An optional interactive companion captures that path, changes directory, and executes the user's shell. This opens a child shell; `exit` returns to the previous one. Repeated invocations can nest shells.

`devenv switch` is not a native custom-command mechanism. A declared script is available by name inside the environment, through `direnv exec <entrypoint> <script> ...`, or through `devenv shell -- <script> ...` from the configuration directory. An executable cannot change its parent shell's directory. Do not edit generated shell startup files to disguise this limitation. Users can instead capture the helper's successful output and explicitly run `cd` in their current shell.

## Share settings, isolate mutable state

Share local settings only when the repository actually uses them and tasks need identical values. A dotenv file, a tool-specific configuration file, or an external secrets-provider reference may be appropriate; do not assume a filename or application directory. Projects without such settings need no links. Suitable local files may link to a user-selected external file. Declare only its path in Nix; do not read secret contents into derivations or put them in the Nix store. Create missing links but refuse to overwrite tracked files, different links, or independent local settings. Initial conversion requires comparing contents without printing secrets. Changes affect all linked checkouts; restart affected development processes as needed.

Determine which state is checkout-local and which is designed for safe sharing. Keep mutable environments and outputs separate by default: examples include JavaScript `node_modules`, Python virtual environments, and compiler build directories. Do not create these directories for projects that do not use them. Content-addressed stores and documented concurrency-safe caches can be shared. Run the selected ecosystem's setup commands only when required, using the worktree's manifests and locks through its environment. Inspect checkout hooks rather than assuming they prepare fresh worktrees. Run setup explicitly when needed; do not hide dependency installation or migrations inside shell activation.

Allocate ports, databases, and other mutable service state per task when concurrent processes need isolation. Sharing environment files does not isolate external services. If project rules require one development port, stop the previous process before starting another. Do not start servers without authorization.

## Nix and infrastructure repositories

A Nix or NixOS configuration repository can use the same branch-to-worktree mapping without Node, a language package manager, or dotenv files. Use its existing `nix develop`, direnv, or devenv entrypoint when present. Evaluate the selected worktree's `flake.nix` and `flake.lock`, not the main clone's configuration by accident. If shared external tooling is used, keep the target configuration explicitly rooted in the worktree.

The immutable `/nix/store` and substitution caches are shared naturally. Keep checkout-local `.direnv`/`.devenv` state and mutable service data isolated unless the existing environment explicitly supports sharing. Build output links such as `result` belong to the invoking worktree; use distinct output links or `--no-link` for parallel builds within the same directory. Do not link one branch's lockfile or tracked host configuration to another branch.

Run the repository's documented checks and build the user-selected flake output from the worktree. For example, `nix flake check` or `nix build --no-link '.#<selected-output>'` may be appropriate; inspect the available outputs first. New source files in a Git-backed flake generally need to be added to Git's index to participate in evaluation. Stage only intended task files, and do not work around a missing source file by evaluating a different checkout.

A worktree isolates source changes, not machines or system profiles. Building and checking do not authorize NixOS, nix-darwin, or Home Manager activation, deployment, service restarts, or secret changes. Select the target and follow the repository's deployment policy separately; do not run competing activations from different worktrees against the same target.

## Git operations and cleanup

Commit, rebase, merge, cherry-pick, fetch, and push work normally from the selected worktree. Files, index, HEAD, and operation state are separate. Branches, tags, remote-tracking refs, objects, and stash are shared. Fetch updates are visible everywhere; stash entries are not scoped to tasks. Avoid concurrent mutations of the same branch or shared refs.

Follow the project's rebase-backup policy when present. A backup is an ordinary local ref and needs no checkout or worktree. For a policy that snapshots a freshly fetched remote branch:

```sh
git -C "$rootRepo" branch --no-track "$backupBranch" "refs/remotes/origin/$branch"
```

Choose a unique name under local conventions; never overwrite backups. Remote snapshots do not preserve local-only commits or uncommitted edits; preserve those separately when needed. Rebase in the original branch's worktree. Local setup does not authorize pushing or rewriting remote history.

Use `git worktree move` for agreed path changes; renaming a branch does not move its directory. Use `git worktree remove` for cleanup after checking tracked, untracked, and valuable ignored files and stopping task processes. Clean status can hide ignored data. Removal preserves the branch. Do not force removal or delete branches without authorization. `git worktree prune` cleans stale registrations; it does not replace removal of a live directory.

## Agents and existing tasks

Agents use the noninteractive helper and set subsequent tool calls' working directory to its returned path. Do not launch an interactive shell to change an agent workspace. Filesystem permissions may need to include the worktree; respect approval boundaries.

Open the worktree as the editor or agent workspace. Git does not move conversation history or change a thread's root. Use the client's supported workspace or resume mechanism and verify directory and permissions. Do not promise automatic thread migration.

Consolidating independent clones is a separate operation. Inventory branch tips, backup refs, stash, dirty/untracked/ignored files, attached worktrees, and task associations. Identical branch names can contain different histories. Retain source copies until verification; adopting worktrees for new tasks does not authorize migration or deletion of old clones.
