# Pull request reviews

_Back to the [README](../README.md)_

```sh
aient review OWNER/REPO#NUMBER
```

`aient review` asks aient-cto[bot] for an independent review of a pull request's current head. The GitHub review can be
an approval, a change request with inline comments, or a comment without a verdict. The repository must be connected to
your organisation and have the Aient CTO GitHub App installed. The command needs the `aient.agent.write` scope, and
`aient.agent.read` to wait.

While it waits, the command prints progress (`queued`, then `reviewing`), followed by the outcome and the review link.
Use `--no-wait` to return once the review is requested, or `--json` for structured output. If the request is still
queued when the server stops waiting, the command exits zero; with `--json` it returns
`{"status":"accepted","repositoryFullName":"owner/repo","prNumber":123}`. Run the same command again to follow the
request or fetch the existing review for that head.

The request, including signing in, ends at `--timeout` (5 minutes by default), and so does each status read while
waiting. When Aient answers that the service is unavailable (429, 502, 503 or 504), the command waits for its
`Retry-After` (1 s without one, at most 10 s) and retries once with the same request key, so it never starts a second
review. A failed request prints the request ID Aient returned. When no review can be given, the command says what to do
and exits non-zero.
