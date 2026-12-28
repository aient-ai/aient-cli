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

The first login becomes your default, and `aient auth login` without a name signs in to it again. Use a name for each
further login, for example to a second organisation.

## Which login a command uses

In a folder set up as an Aient project, commands use the project's login. It covers sandboxes and can do less than your
own. When a command needs more and you are at a terminal, the CLI uses your own login for the project's organisation and
says so before it does anything. If you have several, it takes your default one, or the only one that can do it; if it
can't tell, it lists the commands to choose from. It never signs in or asks for more access by itself: if no login fits,
the error names the `aient auth login` command to run.

Scripts and coding agents don't get your own login by themselves. `--login own` asks for it, and `--login project` keeps
the project's login also at a terminal. `--profile NAME` still names one exact login. An access token from
`AIENT_ACCESS_TOKEN`, `AIENT_ACCESS_TOKEN_FILE` or `--access-token-file` wins over saved logins, as in CI.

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
