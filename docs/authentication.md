# Sign-in and credentials

_Back to the [README](../README.md)_

## Profiles

```sh
PROFILE=aient
aient auth login --profile "$PROFILE"
aient --profile "$PROFILE" auth status
aient --profile "$PROFILE" auth logout
```

`auth login` opens Aient's consent page in your browser. To print the one-time URL instead, run
`aient auth login --print-url` and open it in the browser you want while the command waits. Logging in never asks for an
API key.

## Organisation selection

The CLI shows your organisation's name beside its ID, but only the ID decides which organisation a command acts on. The
project, profile, access token and server must all agree on that ID. A project configured with an older organisation
name fails before running anything and prints the name and ID to migrate to.

## Managed project access

From a repository configured as an Aient project, `aient auth login` also sets up project access: ordinary repository
commands then work without `--profile` or token flags. On macOS, the refresh credential stays in Keychain and a launchd
user service renews a 15-minute, repository-private access token for up to 90 days, including after sleep. Login returns
only once renewal is verified. No foreground terminal or PID owns that renewal.

Use `--project-access=none` to keep only the host login and remove managed access for the nearest project. Use
`aient --profile NAME auth export --store-in-project` to repair an existing managed installation.

Linux managed renewal remains preview. Use `--project-access=none` for a host-only login unless you want to opt into
it.

## Giving a wrapper a credential

`aient auth exec --profile NAME -- COMMAND...` gives a trusted host wrapper one renewable, access-only Aient credential. The
command gets no refresh token, profile, credential store entry or administrator credential. This limits what the
credential can do; it doesn't sandbox the process. Untrusted processes running as your user need their own confinement
that denies your other credentials and grants only the task's credential file.
