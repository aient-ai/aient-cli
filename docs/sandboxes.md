# Sandboxes

_Back to the [README](../README.md)_

An Aient sandbox is an isolated Linux machine that runs your repository's commands. `sandbox run` creates one, syncs
your worktree into it, runs a command and deletes it. A named sandbox with `--keep` stays for an edit-and-rerun loop.

## Commands

```sh
aient sandbox run --environment development --size medium -- go test ./...

aient sandbox run --environment development --repository owner/repository \
  --size medium \
  --name retained-sandbox --keep -- true
aient sandbox status retained-sandbox \
  --environment development --repository owner/repository
aient --timeout 15m sandbox exec retained-sandbox \
  --environment development --repository owner/repository \
  --workdir /workspace/repo \
  -- go test ./...
# After your next local edit, synchronize and execute in the same sandbox:
aient sandbox exec retained-sandbox --workspace . \
  --environment development --repository owner/repository \
  -- go test ./...
aient sandbox logs retained-sandbox \
  --environment development --repository owner/repository
aient sandbox delete retained-sandbox \
  --environment development --repository owner/repository
```

`exec --workspace PATH` accepts ordinary sync source flags and runs in the synchronized directory unless `--workdir` is
explicit. A failed sync never starts the command; rerun it to sync the worktree as it is now. The sandbox keeps its
existing owner and retention policy; sync may renew its lease. This command neither creates nor releases it.
`--detach` waits for sync and execution acceptance. For this combined command, `--timing-json` reports
synchronization only, not command execution or output latency.

## Environments, repositories and sizes

In a repository-bound Aient project, sandbox commands may omit `--environment`; the organisation's development default
is used, and an explicit `--environment` always wins. `aient environment list [--json]` shows the available
environments, whether CLI development is enabled on each, and the defaults, without exposing secrets.

The CLI may infer a repository from your local Git remotes, but the server verifies access; a configured remote never
grants it. Commands on a retained sandbox bound to an environment and repository must repeat both `--environment` and
`--repository`; a repository-independent sandbox needs only `--environment`.

Sandboxes come in `small`, `medium` and `large`. Omit `--size` to use the environment default.

A sandbox name keeps the options it was created with. Creating under a name that is live, or whose create was refused
in the last few minutes, with a different size, CPU, memory or environment fails with `409`
`sandbox_allocation_terms_conflict` and creates nothing: retry with the original options to reuse the sandbox, choose
another `--name`, or delete it first. Named creation is safe to retry: the CLI refuses to run in or delete a sandbox
whose create response it can't trust as the requested name. When creation is uncertain, it prints the allocation ID and
the exact recovery command.

`aient sandbox create --env KEY=VALUE` (repeatable) sets an environment variable for the sandbox's processes. The values
are stored with the sandbox and are not secret; use environment secrets for credentials. A sandbox whose start-up keeps
failing ends `failed`, and the create prints its reason.

## Network

Sandboxes have outgoing internet access. A VPN client such as Tailscale inside the sandbox connects it to your private
network.

A sandbox can send UDP, which direct Tailscale connections use. HTTP/3 does not work in every sandbox yet; clients fall
back to TCP. `--udp=off` on `aient sandbox create`, `aient sandbox run` or `aient teleport` starts one that can't send
UDP: DNS lookups and ping still work, and programs fall back to TCP. Tailscale then goes through its relays. An
organisation owner or administrator can turn UDP off for all new sandboxes of an environment, and `--udp=on` or
`--udp=off` wins over that default. A sandbox keeps what it was created with. Some sandboxes can't close UDP, such as
those with `--env`, `--block-volume` or a fraction of a CPU core: there `--udp=off` is refused and nothing starts.
With UDP off for an environment, that includes pull request E2E runs, and Aient's pull request reviews when it is the
organisation's default environment. Settings lists what stops before you save.

Start Tailscale in a sandbox with `TS_DEBUG_MTU=1040` in the environment of `tailscaled`. Its default packets are larger
than the sandbox network carries, and large transfers then slow down to a few kilobytes a second.

## Environment secrets

Organisation owners and administrators can set or replace an encrypted environment secret after consenting to the
dedicated write capability:

```sh
aient auth login
printf '%s' "$STRIPE_SECRET_KEY" |
  aient --login own environment secrets set \
    --environment development \
    STRIPE_SECRET_KEY \
    --stdin
```

Your login selects the organisation, and `--environment` is required. A project's login can't set environment secrets,
so the command needs your own; it reads a pipe here, so it can't choose that by itself. Secret values are never returned
by the command.

## What gets synced

A sync replaces the project folder in the sandbox with your local version. Changes and commits that exist only in the
sandbox are removed, so push them with Git from the sandbox or copy them out with `aient sandbox files get` first. To keep a directory that Git does not track, pass `--preserve-remote-dir PATH`; see
[Keeping or resetting remote directories](#keeping-or-resetting-remote-directories). A program that is running in the
project folder can keep working in the old copy of the folder.

Synchronization needs a complete, self-contained local Git repository. Shallow, partial, alternate-backed, grafted or
replace-influenced clones are rejected before upload; make a standalone complete clone first.

A sync goes one way only, from your computer to the sandbox. It never brings files or commits back. By default the CLI
sends your Git-tracked files with their staged and unstaged changes. A tracked file that you deleted is deleted in the
sandbox too, and its deletion shows there as staged, also when it isn't staged locally. To also sync non-ignored
untracked files and filter out generated ones, supply exclusions without includes:

```sh
aient sandbox run --environment development \
  --exclude '**/*.generated' \
  --exclude '**/.env*' \
  -- go test ./...
```

Exclude-only selection starts with the non-ignored untracked files Git reports, omits macOS AppleDouble `._*` files, and
then subtracts the patterns. Git-tracked paths and explicitly named single files stay exact, and your local files are
unchanged. Selection never replaces Git-tracked content or includes `.git` metadata. To send specific ignored files,
add a narrow include such as `--include 'fixtures/local-only/**'`.

`sandbox run` and `sandbox exec --workspace` accept `--workspace-commit` with a full commit ID to sync that commit and
its history without staged, unstaged or untracked edits. Use the default remote directory; extra-file selection, reset
and `node_modules` preservation are unavailable in this mode.

### Work that exists only in the sandbox

A sync replaces the project folder in the sandbox. If commits, uncommitted changes or new files exist only there, the
CLI changes nothing, lists them and exits with an error. Scripts and terminals behave the same. Then choose which
side wins:

```sh
# Bring the sandbox's files here.
aient sandbox sync retained-sandbox . \
  --environment development --repository owner/repository \
  --overwrite-local

# Replace the project folder in the sandbox with your local version.
aient sandbox sync retained-sandbox . \
  --environment development --repository owner/repository \
  --overwrite-sandbox
```

`--overwrite-local` changes only files that differ. Your branches, commits, staged changes, ignored files and new local
files stay. The CLI keeps every file it replaces and prints the folder. Commits made in the sandbox stay there, so push
them from the sandbox to keep them. `aient sandbox exec --workspace` takes only `--overwrite-sandbox`. Files that Git ignores
aren't checked, and a sync removes them unless you preserve their directory. Programs that run in the project folder
keep working in the old folder, so what they write there after the sync is lost.

`aient sandbox session teleport` into a sandbox that is already in use follows the same rule. It takes only
`--overwrite-sandbox`.

Each computer remembers what it sent last. The first sync into a sandbox that another computer or an older CLI synced
can therefore stop once and list files that you changed yourself.

An open terminal or a running command can hold the project folder. The sync then waits for up to 15 minutes and tells
you to close it. Press Ctrl-C to stop waiting.

### Keeping or resetting remote directories

Generated, dependency and cache directories that Git and your file filters don't select are absent from a new sync, so a
build step such as `rm -rf packages/otel/dist` can remove and recreate them normally. To keep an exact remote directory
across syncs, select it explicitly:

```sh
aient sandbox sync retained-sandbox . \
  --environment development --repository owner/repository \
  --preserve-remote-dir .cache/tool
```

`--preserve-remote-dir` is repeatable and takes exact repository-relative non-Git directories that already exist
remotely; it can't overlap Git content, selected uploads, reset paths, symlinks, files or another preserved directory.
`--preserve-node-modules` keeps every pnpm `node_modules` directory that already exists in the sandbox. Use
`--reset-remote-dir` when you want an empty directory instead:

```sh
aient sandbox sync retained-sandbox . \
  --environment development --repository owner/repository \
  --reset-remote-dir packages/otel/dist
```

Both options fail before upload when their meaning would be ambiguous.

### Submodules

By default a sync copies every submodule that you have checked out. When a build needs the parent repository without the
child content, leave the submodules out:

```sh
aient sandbox run --environment development \
  --submodules=gitlinks \
  -- go test ./...
```

Every initialized child must be clean and checked out at the exact commit its parent records; otherwise the command
fails locally before creating a sandbox. When a command needs a child's content, select exactly the children it needs:

```sh
aient sandbox run --environment development \
  --submodules=selected \
  --submodule apps/docs \
  -- pnpm --filter web build
```

Selected children must be initialized, clean, complete-history repositories at their recorded commits. Repeat
`--submodule` for every selected ancestor; selection never expands recursively, and unselected children stay empty. If
a private HTTPS submodule needs a global credential helper or a Git URL rewrite, initialize it with your normal Git setup
or configure an SSH submodule URL.

## Command output and reconnecting

`sandbox run` and `sandbox exec` each start one fresh execution. If the connection drops, the CLI reconnects to the same
execution: recovery inside that process reuses the exact execution ID and never redispatches the command; running the same command in another process starts another execution.
With `--json`, an `execution_started` event carries the `executionId` and `outputCursor` you can reconnect with:

```sh
aient sandbox execution attach SANDBOX EXECUTION --after-cursor CURSOR
```

This replays retained output and then follows it live. A foreground reconnect resumes from its last accepted cursor,
so recovery may repeat one frame but never silently skips output. While a client is connected, the command runs at the client's
pace. If you reconnect after output the server no longer retains, stdout keeps only the bytes received before the gap,
the retained tail goes to stderr between an
`aient: output incomplete: bytes FROM-TO lost; showing retained tail (N bytes); command exited CODE` header and an
`aient: output incomplete: end of retained tail` line, and the exit status is 74 instead of the command's own status.
`--json` reports the gap as an `execution_output_gap` event and also exits 74. Use `--detach` to return once the
execution is accepted. `sandbox shell` opens a fresh interactive terminal that can't be resumed.

The longest supervised command budget is `23h56m18s`; larger values are rejected before the sandbox is contacted.

## Interrupted syncs

A sync that's interrupted is simply rerun: the next command syncs the worktree as it is then, and nothing is resumed.
`sandbox run` deletes its sandbox after a failed sync unless `--keep` is given. The CLI keeps a short-lived local record
of each sync: workspace operations live in `~/.aient/workspace-operations` only while the command that started them
runs. These commands
inspect and clean up records a killed CLI left behind:

```sh
aient sandbox workspace list [--json]
aient sandbox workspace status OPERATION
aient sandbox workspace discard OPERATION
```

## Measuring

`aient sandbox run --timing-json` and `aient sandbox sync --timing-json` print one content-free JSON line on stderr with
the time spent in each phase (inspection, upload, activation, first output, cleanup), without changing command output
or exit status.

## Service mappings

`aient services list`, `services paths`, `services classify` and the dry-run-by-default `services apply` inspect or
update which repository paths belong to which runtime service. They need the `services:read` and `services:manage`
scopes; an older profile may need one interactive login first.
