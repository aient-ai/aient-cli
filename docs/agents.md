# Aient Agents

_Back to the [README](../README.md)_

Follow and steer the Aient Agents working in your organisation from the terminal: read their status and events, send
messages, answer their questions, cancel work, and run commands in the Agent's own worktree.

Use a named customer OAuth profile (see [Sign-in and credentials](authentication.md)).
From a configured project, select the refresh-backed customer OAuth profile explicitly with `aient --profile NAME agent ...`:
project access is limited to sandboxes and doesn't grant access to Agent conversations.

```sh
PROFILE=aient
aient auth login --profile "$PROFILE"
aient --profile "$PROFILE" auth status
aient --profile "$PROFILE" agent list --search QUERY --status active --limit 20
aient --profile "$PROFILE" agent status THREAD [--json]
aient --profile "$PROFILE" agent events THREAD [--follow] [--json]
aient --profile "$PROFILE" agent message THREAD MESSAGE... [--operation-id UUID] [--immediate] [--capability computer-use] [--json]
aient --profile "$PROFILE" agent respond THREAD INTERACTION ANSWER... [--operation-id UUID] [--json]
aient --profile "$PROFILE" agent cancel THREAD [--operation-id UUID] [--json]
aient --profile "$PROFILE" agent chat THREAD
aient --profile "$PROFILE" agent execution status EXECUTION [--json]
aient --profile "$PROFILE" agent execution attach EXECUTION
aient --profile "$PROFILE" agent execution wait EXECUTION [--json]
aient --profile "$PROFILE" agent execution cancel EXECUTION [--json]
aient --profile "$PROFILE" auth logout
```

Reading needs the `aient.agent.read` scope; messages, answers, cancellation and other changes need `aient.agent.write`.
`status --json` emits one document, and `events --follow --json` emits JSONL that can resume from a sequence number.

## Finding a Thread

The CLI attaches to existing Threads; this release does not start a new Agent Thread. Find a Thread ID with `agent list` or copy it from
another Aient surface:

```sh
aient --profile "$PROFILE" agent list --search QUERY --status active --limit 20
aient --profile "$PROFILE" agent list --include-archived --cursor CURSOR --json
```

An exact Thread ID or title query can be combined with status, archive, page-size and cursor filters. Human output
prints a continuation command that keeps your filters; `--json` emits one page.

## Messages and steering

An ordinary `agent message` may omit `--operation-id`, and the CLI generates one. `--immediate` requires one explicit,
stable operation UUID for one logical message; reuse it only to retry the exact same message. It asks the running task to
take the message at its next stable step, without cancelling it. The result is `steered`, `started`, `queued` or `duplicate`, with the task and message
IDs. If the running task can't take a steering message, the command fails with `cooperative_steering_scope_mismatch`
instead of reporting acceptance.

Use `agent message --capability computer-use` for a browser or Linux desktop task. The selection applies to that
message's task only; it can't change work already running or be combined with `--immediate`. Computer use provides
compact accessibility observations, native input and optional screenshots. Existing permissions and sandbox admission
still apply.

## Chat and remote commands

`agent chat` attaches an interactive terminal to the Thread. Enter `! COMMAND` to run a supervised shell command in the
Agent's own worktree, environment and sandbox. The CLI shows those IDs and the execution ID before the output, sends no
local environment, and sends no message to the Agent for the command. Ctrl-C in ordinary chat detaches without
cancelling the Agent's work; Ctrl-C while a remote command runs cancels that command.

Reconnect to a command with the `agent execution` commands above. If `status`, `wait` or `cancel` can't write its output,
run `agent execution status EXECUTION` to observe the same execution again; it never starts another command or repeats a
cancellation. `wait` keeps a nonzero exit status.

## Sync selected files into an Agent checkout

```sh
aient --profile "$PROFILE" agent worktree sync THREAD /absolute/local/repository \
  --repository OWNER/REPO --path apps/frontend/src/App.tsx --json
```

Repeat `--path` for 1–128 existing regular files, each at most 64 KiB. The command writes to the Agent's current primary
checkout; other repositories are rejected. Selected files follow your Git and include rules; use `--include` to allow an
ignored file. Git control files, `.aient`, credentials, symlinks and submodules are rejected.

Each file is replaced atomically, keeping its remote mode. Remote parent directories and the destination files must
already exist. The last completed write wins; the Agent's own line-hash edit checks still apply. The command doesn't sync
Git metadata or watch for later saves.

The JSON output separates confirmed `writes` from the `notification`. After the batch succeeds, a message asks the Agent
to reread the files; delivery doesn't prove the Agent read them or that an application reloaded. Failed writes send no
notice, and earlier confirmed writes stay. If only the notification fails, retry `agent message` with the returned text,
operation ID and `--immediate`; don't repeat the writes.

## Environment settings

`aient environment list --json` also shows each environment's `remediationDelegatedMergesEnabled` and
`remediationAutoMergeEnabled` preferences. They describe how Agents may merge their pull requests; each merge still
needs current authority and readiness.
