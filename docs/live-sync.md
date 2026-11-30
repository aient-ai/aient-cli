# Experimental selected-file live sync

_Back to the [README](../README.md)_

Select existing local regular source files
in an already running sandbox, publish them once, then watch ordinary local saves.
Pass the actual remote worktree explicitly:

```sh
aient sandbox sync SANDBOX /absolute/local/repository \
  --environment development --repository owner/repository \
  --live-stream --remote-dir /workspace/repo/actual-worktree \
  --live-path src/app/page.tsx
```

Repeat `--live-path` for 1–128 exact repository-relative files, each at most 32 MiB.
The initial upload overwrites those selected files: choose files whose overwrite
is intended. The ordinary tracked Git and non-Git include/exclude policy applies;
Git control paths, credentials, symlink sources and submodules are rejected.
Parent directory watches support ordinary editor atomic saves; identical captured
content is skipped. The sandbox keeps running when the watcher ends.

`--live-stream` requires a compatible attested workspace, existing
remote parent directories and normal customer shell permission. It sends captured
bytes over one authenticated terminal WebSocket. Each file replaces atomically;
the exact sequence, byte count and SHA-256 acknowledgement proves individual file
delivery. Setup and helper READY are measured separately from per-file delivery.
The session holds a shared workspace fence, blocking ordinary full sync and
exclusive files API writes. Ctrl-C requests helper STOP and waits for terminal
command completion. Missing proof prints `termination UNVERIFIED`: the helper and
fence may remain active and keep blocking those writes. The reported session/PID
is diagnostic metadata, not authority to kill a process. Restarting a watcher
does not recover an unverified session and overwrites the selected files again.

Use the separate experimental `--live` mode instead of `--live-stream` to upload
selected files through the files API. It requires an attested existing workspace
and normal files permission, and reads the workspace binding for each save batch.
Its diagnostics distinguish binding reads and upload duration. The files transport
remains the default. A long-running app on a compatible runtime holds a shared workspace fence,
which can block those exclusive binding reads and uploads.

For a compatible customer workspace bound to its original allocation, opt into
finite supervised execution for each selected file:

```sh
aient sandbox sync SANDBOX /absolute/local/repository \
  --live --live-transport exec --remote-dir /workspace/repo/actual-worktree \
  --live-path src/example.ts
```

Start this watcher before starting a long-running app: the one-time capability
bootstrap still requires an exclusive fence. After bootstrap, each initial write
and changed save uses normal customer exec authorization and a shared fence,
compatible with ordinary app execution. There is no per-save capability read or
files API upload. Each selected file must already exist remotely as a single-link
regular file with existing ordinary parent directories, and each captured source
is limited to 64 KiB. Replacement preserves the remote mode. Unsupported targets reject
this transport; there is no automatic fallback.

Only an exact path, byte-count and SHA-256 ACK together with terminal exit 0
confirms delivery. Missing proof reports `write UNCONFIRMED`, stops the watcher
without retry, and means remote bytes may have changed; reconcile selected files
before restarting. Each command is bounded to 30 seconds, and sandbox hard expiry
still applies. Diagnostics measure save detection through confirmed ACK;
application visibility must be measured separately.

Both live modes require explicit `--remote-dir` and `--live-path`; choose only one
mode. `--live-transport` requires `--live`.

Both modes perform no snapshot activation, application restart or Git metadata
synchronization. Deletions, renames, new unselected files, mode changes, concurrent
edit protection, submodules, overflow/reconnect recovery and multi-file consistency
are unsupported. Errors stop the watcher. Delivery does not prove application
readiness or browser HMR, and there is no universal subsecond latency guarantee.
Existing finite sandbox leases and hard expiry apply.
