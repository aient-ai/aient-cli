# Hand off a Claude Code or Codex session

_Back to the [README](../README.md)_

## Teleport a named session

Run `aient teleport --help` to check availability in your installed CLI. In a
local Claude Code session, run `/rename fix-login`. From its Git checkout, run:

```sh
aient teleport "fix-login" --agent claude --sandbox-login --sync
```

Leave the parent and any Team teammates running when you start teleport.
The CLI identifies the saved Team, prepares the sandbox, then checkpoints and
stops the selected local processes before resuming the session. Claude Code
handles sign-in and renewal in the attached sandbox. Use `/login` if Claude shows
its command prompt. The CLI transfers the saved conversation and workspace.

Aient shows the session too, so that you can read, steer and stop it there. That
needs your own login, because a repository's project login isn't allowed to steer
agents. In a terminal, teleport uses your own login and says which one. If you
have none that fits, it stops before it moves anything and names the command that
helps. A script adds `--login own`. With `--login project`, the session teleports
without Aient showing it. Later commands use the login that started the session.
See [Which login a command uses](authentication.md#which-login-a-command-uses).

Detach with tmux's `Ctrl-B`, then `D`. Repeat the named command to reconnect and
resume two-way file sync. To bring the conversation and the files back into the
project that they left, stop the session and return it:

```sh
aient teleport "fix-login" --agent claude --sync
aient sandbox session stop fix-login --agent claude
aient teleport return fix-login --agent claude --resume
```

[What happens to changes that you made meanwhile](#bring-a-session-back) is below.
For a named Codex session, run `aient teleport "fix-tests" --agent codex --sync`.

That takes along the Codex login on this computer. To give Codex a login of its
own in the sandbox, add `--sandbox-login`:

```sh
aient teleport "fix-tests" --agent codex --sandbox-login --sync
```

Before the session starts, your terminal shows a link and a code from Codex. Open
the link in any browser, sign in with your ChatGPT account and enter the code. If
ChatGPT refuses device codes, switch them on in ChatGPT under **Settings >
Security and login**. In a ChatGPT workspace, an admin allows them in the
workspace's permissions. A code works for 15 minutes, then you get a new one.

Codex keeps and renews that login in the sandbox. Return and
`aient sandbox delete` sign it out again.

If you start Claude with `--sandbox-login --detach`, the session can't work until
you attach and type `/login`. The command says so and shows how to attach.

To keep your Claude or Codex login off the sandbox altogether, teleport with
[your own model proxy](model-proxy.md).

## Let the agent try out its web page

The sandbox has a desktop with Chrome. A teleported Claude can open the web page
or app that it built, click through it and take screenshots. You don't have to
set anything up. Ask for it as you would ask a person: "Open the page and
check that adding a todo works."

A desktop lasts up to 10 minutes, less with a video on the screen. After that,
the agent gets a new one with an empty browser, which can take a minute, and
opens the page again.

## Take your MCP servers along

The first teleport from a folder asks which tools the session gets: Aient's own,
the MCP servers that Claude or Codex uses there on your computer, and those of your
organisation. Aient keeps the logins and makes the calls, and gives no login to the
sandbox. For a server with a sign-in page, sign in once in your browser. If a server's
settings hold a secret, the CLI asks before it hands it to Aient. Servers that run
as a program on your computer stay behind.

A login that stands in a file of the project itself, such as `.mcp.json`, still goes to
the sandbox with that file, and the agent can read it. To keep it out, write `${NAME}`
in the file and the value into your environment.

The CLI remembers your choice for the folder. It asks again when the folder or your
organisation has a new server. When a server gets new tools later, your sessions don't
get them until you choose again.

Only your sessions use the servers that you connected, also while a colleague
steers one. To choose again, add `--choose-tools`. To see your connections, run:

```sh
aient environment mcp list --mine --environment ENV_ID
```

## Native Claude Code and Codex sessions

Continue a stopped local native session in an existing Aient sandbox, then bring
its saved conversation and selected Git worktrees back into your project.
Claude handoffs include the selected parent's saved subagents and checkpointed
Team teammates. Native files remain the conversation authority.

In `teleport <sandbox> [<workspace>]`, `<sandbox>` is a required sandbox name
and `[<workspace>]` is an optional local checkout path. The examples use
`native-work` as the sandbox name. Before exiting Claude, run `/status` in the
parent and copy its full **Session ID** UUID, or name it with `/rename fix-login`.
Pass the UUID or a unique saved name in this checkout with `--session`; a name
must match exactly and uniquely. The resolved UUID remains the handoff identity.
Omit `--session` to select the latest saved parent in that checkout.

For a Claude Team, save its checkpoint while the parent and teammates are still
live. Obtain each selected split teammate's actual Session ID from `/status`
and repeat `--teammate-session NAME=UUID` for every selected split member:

```sh
aient sandbox session checkpoint /absolute/local/worktree \
  --session "fix-login" \
  --teammate-session "worker-one=<worker-session-uuid>"
```

The checkpoint prints its private path and exact teleport command, including
`--team-checkpoint`. In-process teammates come from the parent's saved sidecars;
ordinary saved subagents do not need a Team checkpoint. Exit every local
teammate and the parent before running the printed Team teleport command.
The Team adapter is qualified remotely for the Claude Code version that
`aient sandbox session setup` installs, and locally for 2.1.314. A 2.1.318 source journey has also been exercised through these
remote/local versions; this does not qualify every other source version or
terminal-backend combination. It restores selected saved members and tracks new
teammates Claude creates inside the mapped workspace. New saved histories, unstarted reservations
and their associated worktrees return under execution/checkpoint provenance
checks; roots outside the mapped namespaces are rejected.

Use an authenticated Aient profile and a sandbox you own. Install the pinned
native tools, then teleport the stopped selected session (for Teams, use the
checkpoint's printed command):

```sh
aient sandbox session setup native-work --agent claude
aient sandbox session teleport native-work /absolute/local/worktree \
  --agent claude --session "fix-login"
```

Use `--agent codex` for Codex or `setup --agent both` to install both tools.
The native agent uses your native login. `--config-dir`, `--credential-file`
and `--keychain-service` select a custom native store.

New handoffs use `/workspace/repo` as one envelope, with checkouts under `trees/`.
A single-checkout handoff uses `/workspace/repo/trees/root`. Selected sibling
checkouts preserve their relative layout beneath their common source ancestor,
so the primary checkout can have a different path under `trees/`. Use `pwd` in
the attached native session to find its mapped checkout, then run
`git worktree list` from that path. Both agents can include additional canonical
Git worktree roots with repeatable `--worktree PATH` options; every added root
must share the primary checkout's Git common directory:

```sh
aient sandbox session teleport native-work /absolute/local/worktree \
  --agent claude --session "fix-login" --worktree /absolute/local/other-checkout
```

For Claude, verified native-associated ordinary and Team worktrees are included
automatically. Other worktrees registered in Git are not selected merely because
they exist. Added roots use ordinary nonignored selection, exclusions, reset and
selected-submodule options. Primary-relative `--include` patterns stay limited to
the primary checkout; they do not copy matching ignored files from added roots.
For a Team, add these flags to the checkpoint's printed teleport command.

Claude's default project auto memory also travels with the saved session: its
complete `MEMORY.md` index and topic files shared by the repository's worktrees.
Return brings back the memory files that changed in the sandbox. If one also changed
on your computer, yours stays and return names the other one. A session with
teammates keeps its returned memory in its own Claude config. `--sync` watches selected workspace files, not
config memory. This default-memory scope does not promise custom memory locations
or per-agent memory overrides.

### Claude's permission mode and auto mode rules

A teleported Claude session keeps its permission mode, also when you return it. If
Claude can't use that mode in the sandbox, a line in its window says so.

Your own auto mode rules go along too: the `autoMode` part of
`~/.claude/settings.json`, with `environment`, `allow`, `soft_deny`, `hard_deny`
and `classifyAllShell`. Teleport says how many rules it takes. Other settings, such
as permission rules, hooks and what your organisation manages, don't go along.

Rules can name private systems, for example `artifacts.example.com`. They are stored
in the sandbox, and Claude can quote them in the conversation, which Aient shows to
your organisation. Keep secrets out of them. To leave the rules on your computer:

```sh
aient teleport "fix-login" --agent claude --auto-mode-rules=false
```

To make that your default, put this line into `~/.aient/config.yaml` on your
computer. Teleport ignores it in a project's own `.aient/config.yaml`, so a
repository can't leave your rules behind. Older versions of the CLI refuse a line
that they don't know.

```yaml
auto-mode-rules: false
```

Without your rules, Claude blocks more in auto mode, such as a push to another
organisation that you trust, and it doesn't know what you forbade yourself.

- A rule that names the project folder names its folder in the sandbox there. Other
  paths stay as you wrote them, and may not exist in the sandbox.
- A session gets the rules when it starts. If you change them later, they apply the
  next time that you teleport, not when you connect again.
- What you change in the sandbox stays there. Return doesn't touch your settings.

Aient shows a teleported session as a Thread, and prints the link: members of
your organisation can read the conversation, write to the agent and stop its turn.
Teammates and subagents have Threads below it. Use `session status` to inspect
the execution, and `session attach` to work in the terminal.

The execution budget defaults to eight hours. Choose another finite budget
with `--budget 8h`; it must fit the sandbox's remaining lifetime. In the native
terminal, press tmux's `Ctrl-B`, then `D` to detach. You can close the local
terminal and reconnect to the same running process:

```sh
aient sandbox session attach native-work --agent claude
aient sandbox session status native-work --agent claude
```

The CLI requests 24-hour sandbox retention, capped at the existing hard expiry
of 24 hours from sandbox creation. This leaves a finite recovery window after
the command ends; an older sandbox has less time remaining. Return before that
expiry: surviving execution metadata cannot recover an expired sandbox.

Reattachment never starts a replacement or resets the execution deadline.
`teleport --detach` starts without attaching. `session watch native-work`
runs a separate local observer. Add the native session UUID or execution ID as
`session attach native-work <native-id>` when more than one retained session
matches.

Add `--sync` to `teleport`, `attach` or `watch` for optional continuous
synchronization of regular source files in both directions while that local
observer is running:

```sh
aient sandbox session attach native-work --agent claude --sync
```

The handoff retains its source selection: tracked files stay selected, ordinary
nonignored new files are included, `--include` adds declared ignored paths,
and `--exclude` omits matching non-Git paths. Explicitly selected submodules
retain their selected namespaces. The watcher propagates new files, deletions,
renames and mode changes. Overlapping edits use timestamp-based save ordering
with guest-clock normalization; equal times choose the remote copy.
If both sides changed and one deleted the file, the edit wins because the
deletion time is unknown; a deletion with no other change still propagates.
Synchronization is per file and does not merge concurrent edits. Git metadata
and live symlink changes remain outside the watcher. Files above 32 MiB are
reported and suspended without reading their bodies; other files continue.
Full handoff and return preserve larger files within workspace transfer limits.
A sleeping laptop has no running observer to copy files.

While you are attached, the sync writes nothing over the agent's screen. A
problem, such as a file that changed on both sides, shows in the status line at
the bottom. After you detach, the CLI prints how many files it copied and lists
the problems. `session watch --sync` prints both as they happen, and
ends when the session stops. Technical
details are in `~/.aient/native-sessions/<execution-id>.sync.log`; the summary
names the file when there was a problem, or always with `--verbose`.

If the connection is lost, the CLI connects again by itself, with no time limit.
The session goes on in the sandbox meanwhile. The status line shows that you are
away, and `Ctrl-C` leaves without stopping the session. What you type while the
connection is away is not sent. The sync then goes on from the last state that it
knew, so changes and deletions on either side are copied. For a file that changed
on both sides, the newer version wins and the other one is kept; `aient sandbox
session recovery list native-work` shows it.

The watcher covers only the worktrees selected at handoff. Worktrees created
later stay outside it, even if an include pattern matches their files. New
associated roots return with the full group; returning and teleporting again
selects them for the next watcher.

Exit the remote agent with `/exit` or `Ctrl-D`. For a Team, exit every remote
teammate and the parent; stopping only the parent is insufficient. Then stop
the retained execution to confirm its native writers have stopped and close
any retained tmux pane before returning:

```sh
aient sandbox session stop native-work --agent claude
aient teleport return native-work --agent claude --resume
```

### Bring a session back

`aient teleport return` puts the work into the project and the Git worktrees that
the session left: commits, staged and unstaged changes, deletions, new files that
Git doesn't ignore, and the submodules that you selected. A worktree that Claude's
subagents made in the sandbox is made in your project too. The conversation
continues under its old ID in the same folder. `--resume` opens it at once;
without it, the command prints how.

Return compares both sides with the state at teleport, or after the last `--sync`:

- Your branch moves forward to the sandbox's commits if it has none of its own
  since then. The command prints how to undo that.
- What the sandbox hadn't committed arrives uncommitted. Return never commits.
- What you changed stays. If both sides changed a file in different places, you get
  both changes, and your earlier version is kept in `~/.aient/replaced-files`.
- If both sides have commits, or both changed the same lines, return starts a Git
  merge in the project and names the files with conflicts. Finish it with `git add` and
  `git commit`, undo it with `git merge --abort`, or continue the conversation there
  and let the agent resolve them. If the sandbox also had uncommitted files, run the
  same return command after your commit to get them.
- A merge only starts if `git status` shows no changes of yours, so that undoing it
  can't lose anything. Otherwise your project stays as it is. The sandbox's commits
  are in it as `aient/NAME/BRANCH`, and the command says what to do first:

  ```sh
  git stash -u
  aient teleport return native-work --agent claude
  git stash pop
  ```

`--overwrite-local` takes the sandbox's version of files that both sides changed.
Yours are kept in `~/.aient/replaced-files`. If you continued the conversation on
your computer meanwhile, both stay: the sandbox's one gets a new ID.

The work is checked and on your computer before the project changes and before the
sandbox is deleted. If return is interrupted, run it again: it goes on where it
stopped, also without the sandbox. Until then, `aient teleport` and
`aient sandbox sync` refuse a half-updated project and name that command.

`--output /absolute/new/folder` leaves the project alone and makes a new checkout.
If the session used several worktrees beside each other, each one gets a folder in
it. The conversation there is a copy with its own ID.

A session with teammates still returns to a new folder with a Claude config of its
own. Export needs no local Claude binary: it prints an
`aient teleport return ... --resume` command, which requires qualified Claude Code
2.1.314 when you choose to resume.

After timeout or cancellation with `session stop`, use
the same return command to recover the last persisted conversation and files.
Return requires a recorded native process identity and fresh proof that it and
its process group and terminal session have no live writers. Missing proof,
a live writer or an unknown execution outcome refuses capture. Recovery does
not promise to restore an interrupted model turn or unsaved progress.

Native tools perform OAuth refresh. While attached or watching, the CLI saves
accepted native credential updates to a private host backup and propagates
them to tracked sandboxes with the same native login and Aient identity.
Reconnect catches up unavailable sandboxes. Claude updates follow increasing
credential expiry; changed Codex credentials follow arrival order. Return
brings an accepted renewal back to the login on your computer.
Credentials travel separately from source code and conversation history.

Claude login transfers contain only `claudeAiOauth`. Each destination retains its
own MCP OAuth entries and other independent native fields. A new Claude handoff
binds the exact login to its provider account and organization; different accounts
have separate private backups and propagation targets. Changing the local login
keeps the existing sandbox sessions bound to their original account. Changed login
records require matching account proof before propagation. If that proof is
unavailable, affected credential stores remain intact while terminal access and
workspace synchronization continue. Return preserves the canonical local login
when safe write-back cannot be established, and says so. For a session with
teammates, the selected sandbox login is in its isolated configuration. If the canonical Claude login has
both tokens blank or missing, Aient leaves it signed out instead of restoring it
from a sandbox or backup. Same-account guest updates can still enter the private
backup; return leaves the canonical login as it is. A saved login may still require native sign-in.

A cleared Claude login or a missing native login file no longer blocks returning
saved work. The agent then uses the login on your computer. For a session with
teammates, return uses the session's existing accepted private backup when
available; otherwise it saves the work without a login and prints native sign-in
guidance. Claude's backup remains bound to the same account and organization.
This does not restore a blank canonical login or guarantee that a saved refresh
token remains usable. Malformed, partially populated and unsafe credential
stores still refuse return.

An attached or watching Aient observer maintains the selected shared login. It
may restore a managed guest whose valid JSON contains a `claudeAiOauth` object
with both access and refresh tokens absent, null or blank, using only an
unexpired login proven to belong to the same account and organization. The
guest's MCP OAuth entries and other independent native fields stay intact.
Native `/logout` does not untrack that managed login: stop all Aient observers
for the login to leave the guest signed out. Valid logins for a different
account and malformed credential stores are preserved.

Adapted AgentBox code retains its MIT notice in `LICENSE.agentbox`.

These commands require a compatible Aient sandbox terminal service. They move
saved history and files; the remote native process remains bounded by its
execution budget and the sandbox's finite lifetime.
