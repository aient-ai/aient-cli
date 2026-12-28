# Teleport a session that uses your own model proxy

_Back to the [README](../README.md)_

With a model proxy that you run yourself, a teleported Claude Code or Codex session works without your Claude or Codex
login in the sandbox:

- The sandbox gets only the proxy's address and a key for it. You can revoke the key at any time.
- The CLI copies no saved Claude or Codex login, and starts no background service for them. Your Aient login is separate:
  in a repository set up as an Aient project, `aient auth login` sets up a service that keeps the project's access renewed.

You need the Aient CLI 0.12.17 or later and a running proxy. Step 1 sets up CLI-API Proxy. If you have another proxy, go to
step 2. Any proxy works that:

- has an `https://` address
- asks its clients for a key, sent as `Authorization: Bearer`
- speaks the API of your agent: `/v1/messages` for Claude Code, `/v1/responses` for Codex

## 1. Run CLI-API Proxy

You need a Mac or Linux computer that stays on, with [Docker](https://docs.docker.com/get-started/get-docker/) and
[Tailscale](https://tailscale.com/). It can be the computer that you work on.

**Start it.** Make a folder with a configuration and a key for your agents:

```sh
mkdir -p ~/cli-api-proxy/data && cd ~/cli-api-proxy && chmod 700 data
KEY=$(openssl rand -hex 32)
(umask 077; cat > data/config.yaml) <<EOF
config-version: 8
server:
  port: 8317
access:
  api-keys:
    - "$KEY"
management:
  secret-key: ""
  allow-remote: false
oauth:
  auth-dir: /data/auth
routing:
  strategy: round-robin
  session-affinity: true
EOF
echo "The key for your agents: $KEY"
```

Save the key in your password manager. Then start the proxy. It listens only on this computer:

```sh
docker run -d --name cli-api-proxy --restart unless-stopped \
  --user "$(id -u):$(id -g)" \
  --read-only --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  --cap-drop ALL --security-opt no-new-privileges \
  -v "$HOME/cli-api-proxy/data:/data" -p 127.0.0.1:8317:8317 \
  ghcr.io/aient-ai/cli-api-proxy:8.1.35-1
```

**Sign in to Claude**, if you use Claude Code:

```sh
docker exec -it cli-api-proxy /CLIProxyAPI/CLIProxyAPI \
  -config /data/config.yaml -claude-login -no-browser
```

Open the printed link in your browser and approve it. You don't need the SSH commands that the output mentions. The browser
then goes to an address that starts with `http://localhost` and does not load. After about 15 seconds the terminal asks
for the callback URL: paste that whole address.

**Sign in to Codex**, if you use Codex. Open the printed link and enter the printed code:

```sh
docker exec -it cli-api-proxy /CLIProxyAPI/CLIProxyAPI \
  -config /data/config.yaml -codex-device-login -no-browser
```

If your ChatGPT account does not allow device codes, use `-codex-login` instead, and paste the address as for Claude.

**Give it an `https://` address.** In the Tailscale admin console, turn on MagicDNS and HTTPS certificates. Then:

```sh
docker restart cli-api-proxy
tailscale serve --bg --set-path=/v1 http://127.0.0.1:8317/v1
tailscale serve status
```

On Linux, put `sudo` before the second command. If a Mac does not know `tailscale`, install the
[command-line tool](https://tailscale.com/kb/1080/cli).

The last command prints the address, for example `https://proxy.your-tailnet.ts.net`. Only devices in your Tailscale network
can open it, and only the paths under `/v1`.

## 2. Let the sandbox reach the proxy

If the proxy has an address on the internet, go to step 3.

If it is in your [Tailscale](https://tailscale.com/) network, the sandbox joins that network as a device with a tag of its
own. Define the tag in your [tailnet policy](https://tailscale.com/kb/1018/acls), and let it reach nothing but the proxy.
Replace `100.64.0.10` with the Tailscale address of the proxy's machine, and `443` with the port in the proxy's address if
it has one:

```json
"tagOwners": {"tag:aient-sandbox": ["autogroup:admin"]},
"grants": [{"src": ["tag:aient-sandbox"], "dst": ["100.64.0.10"], "ip": ["tcp:443"]}]
```

Rules that allow more elsewhere in the policy still apply. If the policy lets every device reach everything, narrow that
rule first.

A proxy that speaks only `http://` gets an `https://` address inside your network from
[Tailscale Serve](https://tailscale.com/kb/1312/serve).

## 3. Use the proxy on your computer

The CLI takes the address and the key from the agent's own settings, so the session must use the proxy before you teleport
it. If your agent already uses it, go to step 4.

**Claude Code:** add this to `~/.claude/settings.json`, and start Claude Code again. The address has no `/v1` at the end.

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://proxy.your-tailnet.ts.net",
    "ANTHROPIC_AUTH_TOKEN": "YOUR-KEY"
  }
}
```

**Codex:** add this to `~/.codex/config.toml`, and set the variable `MODEL_PROXY_KEY` in your shell. The address ends with
`/v1`. `model_provider` must be above the first `[section]` of the file.

```toml
model_provider = "model-proxy"

[model_providers.model-proxy]
name = "Model proxy"
base_url = "https://proxy.your-tailnet.ts.net/v1"
wire_api = "responses"
env_key = "MODEL_PROXY_KEY"
```

Check the proxy from your computer, if it has a list of models:

```sh
curl -H "Authorization: Bearer YOUR-KEY" https://proxy.your-tailnet.ts.net/v1/models
```

It prints the models that the proxy offers, and with a wrong key the proxy refuses. Then ask the agent something: if it
answers, the proxy and its login work.

## 4. Teleport

In a Claude Code session, run `/rename fix-login`. Then, from its Git checkout, teleport it. From CLI 0.12.18 on, you can leave
out `--model-proxy`: teleport uses the proxy in the agent's settings unless you say otherwise, and prints a line about it.
With CLI 0.12.17 in an Aient project, write `aient --profile aient teleport` in the commands below.

```sh
aient teleport "fix-login" --model-proxy --tailscale-tag tag:aient-sandbox --sync
```

For Codex, add `--agent codex`. If the sandbox can reach your proxy over the internet, leave `--tailscale-tag` out.

The CLI prints a Tailscale link. Open it and approve the sandbox.

To join without a browser, give the CLI a one-time auth key. In the Tailscale admin console, open
[**Settings > Keys**](https://login.tailscale.com/admin/settings/keys) and select **Generate auth key**:

- **Reusable:** off
- **Ephemeral:** on
- **Tags:** on, with `tag:aient-sandbox`. The tag can be chosen once it is in your tailnet policy (step 2).
- **Pre-approved:** on, if your tailnet requires device approval

Select **Generate key** and copy the key. Save it in a file that only you can read, and run this instead of the command
above:

```sh
(umask 077 && pbpaste > ~/tailscale-key)
aient teleport "fix-login" --model-proxy \
  --tailscale-tag tag:aient-sandbox --tailscale-key-file ~/tailscale-key --sync
```

`pbpaste` prints the clipboard on macOS. Delete the file once the sandbox has joined: `rm ~/tailscale-key`.

From CLI 0.12.18 on, you can pipe the key in instead, so that it is stored in no file:

```sh
pbpaste | aient teleport "fix-login" --model-proxy \
  --tailscale-tag tag:aient-sandbox --tailscale-key-file - --sync
```

If the sandbox joins without exactly that tag, the CLI logs it out again and stops.

## 5. Check that the session uses the proxy

- **The agent answers.** Ask it something in the attached terminal. The sandbox holds no Claude or Codex login, so an answer
  can only have come through the proxy.
- **The proxy saw it.** `docker logs --since 5m cli-api-proxy` lists each request to CLI-API Proxy with its result.
- **The address is right.** In Claude Code, run `/status`. It shows the proxy's address as the base URL.
- **You see it in Aient.** The CLI prints a link. The conversation is there, and members of your organisation can write to
  the agent.

Syncing files, attaching again and bringing the session back work as for every other
[teleported session](native-sessions.md). After the return, the session uses the proxy from your computer again.

## Look after CLI-API Proxy

**Update.** Fetch the new version, remove the old container, and run the `docker run` command from step 1 with the new
number. The configuration and the logins stay in the `data` folder. To go back, do the same with the old number.

```sh
docker pull ghcr.io/aient-ai/cli-api-proxy:NEW-VERSION
docker rm -f cli-api-proxy
```

**Change the keys.** The keys are in `~/cli-api-proxy/data/config.yaml` under `api-keys`, one per line. Add or remove a
line, then run `docker restart cli-api-proxy`.

**Use the management page.** It shows accounts, usage and routing, and is off until it has a key. In `config.yaml`, set
`secret-key` to a new random value and `allow-remote` to `true`, and restart the proxy. Then open
`http://127.0.0.1:8317/management.html` on the proxy's computer. From another computer, run
`ssh -L 8317:127.0.0.1:8317 PROXY-COMPUTER` first.

Guard the `data` folder and the management key like a password: whoever has one of them can use your logins.

## If something is wrong

| What you see | What to do |
| --- | --- |
| The CLI found no proxy or no key | Step 3: the CLI reads the settings of the agent that you teleport, and the shell it runs in |
| The CLI wants an address that starts with `https://` | Use the proxy's `https://` address, not `http://` and not `localhost` |
| The sandbox joined your tailnet but cannot see the proxy | Step 2: the tag must be allowed to reach the proxy's machine on the port in its address |
| The agent waits and gives no answer | The proxy is off, its login has ended, or it refuses the key. Fix that, then run the same teleport command again: it attaches and sends the current key |

## What to know

- Every program that runs as the same user in the sandbox can read the key. Use a key of its own for sandboxes, and guard
  one-time Tailscale keys like the model key itself.
- To revoke a key, remove it in your proxy. [CLI-API Proxy](#look-after-cli-api-proxy) keeps its keys in `config.yaml`.
- The key is kept in the sandbox's memory, never on its disk. Before a return, the CLI takes the sandbox out of your
  tailnet. After `aient sandbox delete`, its device disappears from your tailnet by itself a while later.
