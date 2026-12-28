# Aient CLI

`aient` runs your local work in an isolated Aient sandbox, so tests, builds and coding agents run away from your
laptop and its credentials.

## Why use it

- **Your laptop stays yours.** Long test suites, Docker builds and agent sessions run in a sandbox with the size you
  pick. Close the lid; the work keeps going, and you reattach when you're back.
- **Secrets aren't copied from your laptop.** Environment secrets and GitHub access reach the sandbox through Aient,
  scoped to one environment and repository, and your repository's remotes never grant access on their own.
- **Hand off a coding agent.** Move a stopped Claude Code or Codex session, with its conversation and worktrees, into a
  sandbox, keep it running there, and bring it back to your laptop when it's done.
- **Work with Aient's agents from the terminal.** Follow an Aient Agent's progress, answer its questions, steer it, or
  ask the aient-cto reviewer for an independent review of a pull request.
- **A release you can verify.** Every release is a static binary with signed checksums, an SBOM and SLSA provenance.

The current release is `0.12.17` for macOS and Linux on Intel and Arm.

## Quickstart—prompt version

> Please install and configure aient-ai/aient-cli locally so that I can call the aient binary on my path. Then spawn a sandbox after enabling sandboxes in the dev environment for aient using the MCP, and set up a hello world example with a port forward. Preview for that hello world example.

## Quickstart—the commands

### 1. Install

Download the release for your machine and its signed checksum manifest:

```sh
VERSION=0.12.17
case "$(uname -s)-$(uname -m)" in
  Darwin-x86_64) TARGET=darwin_amd64 ;;
  Darwin-arm64) TARGET=darwin_arm64 ;;
  Linux-x86_64) TARGET=linux_amd64 ;;
  Linux-aarch64|Linux-arm64) TARGET=linux_arm64 ;;
  *) echo "Unsupported platform: $(uname -s)-$(uname -m)" >&2; exit 1 ;;
esac

TAG="aient-cli-v${VERSION}"
ARCHIVE="aient_${VERSION}_${TARGET}.tar.gz"
BASE="https://github.com/aient-ai/aient-cli/releases/download/${TAG}"
RELEASE_DIR="$(mktemp -d)"
curl -fsSL "${BASE}/${ARCHIVE}" -o "${RELEASE_DIR}/${ARCHIVE}"
curl -fsSL "${BASE}/checksums.txt" -o "${RELEASE_DIR}/checksums.txt"
curl -fsSL "${BASE}/checksums.txt.sigstore.json" \
  -o "${RELEASE_DIR}/checksums.txt.sigstore.json"
```

`curl` is deliberate on macOS: it avoids the browser quarantine attribute that would otherwise block this currently
unnotarised binary. Verify the signed checksum manifest before trusting the archive:

```sh
cd "${RELEASE_DIR}"
cosign verify-blob \
  --bundle checksums.txt.sigstore.json \
  --certificate-identity \
    "https://github.com/haf/glimt/.github/workflows/aient-cli-release.yml@refs/tags/${TAG}" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  checksums.txt

awk -v archive="${ARCHIVE}" \
  '$2 == archive && NF == 2 && length($1) == 64 && $1 !~ /[^0-9a-f]/ { print }' \
  checksums.txt > "${ARCHIVE}.sha256"
if [ "$(wc -l < "${ARCHIVE}.sha256" | tr -d ' ')" -ne 1 ]; then
  echo "Expected exactly one checksum for ${ARCHIVE}" >&2
  exit 1
fi

if command -v sha256sum >/dev/null 2>&1; then
  sha256sum -c "${ARCHIVE}.sha256"
else
  shasum -a 256 -c "${ARCHIVE}.sha256"
fi
```

Install without requiring Python, Node.js, `uv`, or a package manager:

```sh
ARCHIVE_MEMBERS="$(tar -tzf "${ARCHIVE}")" || exit 1
SORTED_MEMBERS="$(printf '%s\n' "${ARCHIVE_MEMBERS}" | LC_ALL=C sort)"
case "${SORTED_MEMBERS}" in
  aient|"LICENSE.agentbox
aient") ;;
  *) echo "Archive must contain aient and optionally LICENSE.agentbox, with no other paths" >&2; exit 1 ;;
esac
ARCHIVE_DETAILS="$(tar -tvzf "${ARCHIVE}")" || exit 1
if ! printf '%s\n' "${ARCHIVE_DETAILS}" | awk 'substr($1, 1, 1) != "-" { invalid = 1 } END { exit invalid }'; then
  echo "Every archive member must be a regular file" >&2
  exit 1
fi
STAGE_DIR="$(mktemp -d)"
tar -xzf "${ARCHIVE}" -C "${STAGE_DIR}" aient
mkdir -p "${HOME}/bin"
install -m 0755 "${STAGE_DIR}/aient" "${HOME}/bin/.aient.new"
mv "${HOME}/bin/.aient.new" "${HOME}/bin/aient"
"${HOME}/bin/aient" version
```

Make sure `${HOME}/bin` is on your `PATH`. To upgrade, repeat these steps with a newer version.

### 2. Sign in

```sh
aient auth login --profile aient
aient --profile aient environment list
```

`auth login` opens Aient's consent page in your browser. An administrator must first enable CLI development on the
environment you want to use.

### 3. Run something in a sandbox

From your repository:

```sh
aient sandbox run --environment development --size medium -- go test ./...
```

The CLI syncs your worktree, including uncommitted changes, runs the command in a fresh sandbox, streams its output and
deletes the sandbox afterwards. To keep a sandbox for an edit-and-rerun loop:

```sh
aient sandbox run --environment development --repository OWNER/REPO \
  --name my-sandbox --keep -- true
# after each local edit, sync and run in the same sandbox:
aient sandbox exec my-sandbox --workspace . \
  --environment development --repository OWNER/REPO -- go test ./...
aient sandbox delete my-sandbox --environment development --repository OWNER/REPO
```

### 4. Hand off a coding agent (optional)

Exit Claude Code in your checkout, then move its latest saved session into a sandbox and attach to it there:

```sh
aient sandbox run --environment development --name native-work --keep -- true
aient --profile aient sandbox session setup native-work --agent claude
aient --profile aient sandbox session teleport native-work "$PWD" --agent claude
```

Detach with `Ctrl-B` then `D`; `session attach` reconnects and `aient teleport return` brings the work back. See
[Native sessions](docs/native-sessions.md).

## Further documentation

| Guide | What it covers |
| --- | --- |
| [Sandboxes](docs/sandboxes.md) | `sandbox run`, `exec`, `sync`: file selection, submodules, environments and sizes, secrets, reconnecting to output |
| [Native Claude Code and Codex sessions](docs/native-sessions.md) | Teleport a session into a sandbox, attach, sync, and return it to your laptop |
| [Teleport with your own model proxy](docs/model-proxy.md) | Run a proxy that keeps your Claude or Codex login on your own machine, and teleport a session that uses it |
| [Live file sync](docs/live-sync.md) | Experimental: stream selected file saves into a running sandbox |
| [Aient Agents](docs/agents.md) | Follow, message, steer and answer an Aient Agent; run commands in its worktree |
| [Pull request reviews](docs/reviews.md) | `aient review` and the aient-cto reviewer |
| [Sign-in and credentials](docs/authentication.md) | Profiles, managed project access, `auth exec`, organisation selection |
| [Verify a release](docs/verify-release.md) | Full SLSA provenance verification |
| [Agent skill](docs/agent-skill.md) | Teach Claude Code or Codex to use the CLI |
| [Security](SECURITY.md) | Reporting vulnerabilities |

This repository distributes the CLI's binaries and documentation; the source is private.

> GitHub automatically adds "Source code (zip)" and "Source code (tar.gz)" to every release. Those archives contain
> only this documentation. They are not Aient CLI source, are not listed in `checksums.txt`, and are not verified
> release artifacts.

For help, contact [support@aient.ai](mailto:support@aient.ai).
