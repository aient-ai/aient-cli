# Security

Triple Alpha AB, the company behind Aient, maintains the Aient CLI.

## Report a vulnerability

Email [security@aient.ai](mailto:security@aient.ai). Do not open a public
issue, and do not put credentials, customer data or exploit details in one.

Our disclosure policy is also published at
[aient.ai/.well-known/security.txt](https://aient.ai/.well-known/security.txt).

Please include:

- the CLI version (`aient --version`) and your operating system;
- what an attacker can do, and the impact;
- steps to reproduce, or a proof of concept;
- any mitigation you know of;
- how we can reach you.

## What happens next

- We aim to acknowledge your report within five business days and keep you
  informed until it is resolved.
- After triage we mitigate a critical vulnerability within 72 hours and fix it
  within 14 days. We fix a high-severity vulnerability within 30 days.
- We publish a fixed release and an advisory, and credit you if you wish.
- We report actively exploited vulnerabilities to CERT-SE, as the EU Cyber
  Resilience Act requires.

Security fixes go into the latest release.

## Safe harbour

If you act in good faith, we will not take legal action against you. Acting in
good faith means that you:

- report to us first;
- test only against accounts and data that are yours;
- avoid privacy violations, data destruction and service disruption;
- give us reasonable time to fix the issue before you disclose it.

## Release identity

`aient-ai/aient-cli` is a binary-only public distribution repository. Aient
builds releases from the private `haf/glimt` repository with GitHub Actions,
then mirrors the resulting bytes without rebuilding or re-signing them.

The expected Sigstore identity for a release tag is therefore:

```text
https://github.com/haf/glimt/.github/workflows/aient-cli-release.yml@refs/tags/aient-cli-v<VERSION>
```

with OIDC issuer:

```text
https://token.actions.githubusercontent.com
```

Verification must use that exact identity. Do not replace it with a permissive
regular expression. The distinct SLSA provenance builder is selected by the numeric release core;
prereleases use the same core as their final release. The existing mirror
verification policy through core 0.11.25, including published 0.11.24, pins:

```text
https://github.com/haf/glimt/.github/workflows/aient-cli-provenance.yml@refs/tags/v1.0.1
cdab76e75fef610b59a7f528a6dba359e624d6af
```

Cores 0.11.26 through 0.12.5 pin this exact builder identity and workflow signer digest:

```text
https://github.com/haf/glimt/.github/workflows/aient-cli-provenance.yml@refs/tags/v1.0.2
b8a0804fa277bbc2ec297c7c2f0c8b9376c482a8
```

Core 0.12.6 and later pin this exact builder identity and workflow signer digest,
and require a GitHub-hosted runner (`gh attestation verify --deny-self-hosted-runners`):

```text
https://github.com/haf/glimt/.github/workflows/aient-cli-provenance.yml@refs/tags/v1.0.3
7bddfaaf64be735f2b2668bdb7a4659bb5f3aeb7
```

Each builder must be protected against creation, update, and deletion with no
bypass actors before signing a release. The v1.0.1 and v1.0.2 tags are
protected; activating v1.0.3 requires creating it at the exact signer commit
above and verifying its protection before the signing canary. No older builder
identities are added to this policy, and no runtime fallback is permitted.

Use a current GitHub CLI's `gh attestation verify` with the release bundle. Pin
the exact certificate identity, OIDC issuer, signer digest, and source tag. The
public verification flow reads the certificate's authenticated source repository
digest only from exactly one successful verification result, requires an exact
40-hex Git commit, and pins that digest in a second verification. It then requires
the verified statement's tagged config source and source material to carry the
same digest. This preserves exact-commit verification without asking a release
commit to contain its own not-yet-created SHA.

The verifier owns the Sigstore signature, Rekor inclusion, certificate, artifact
digest, and source checks. The mirror additionally requires the verified
statement to be in-toto v0.1 with SLSA provenance v0.2, exactly 18 release
subjects, the exact builder and generic build type, and the exact tagged config
source and release-workflow entrypoint. Predicate parsing never substitutes for
cryptographic verification.

The private repository identity is public in the transparency and provenance
records; private source content is not.

GitHub's generated source archives contain only this repository's public
documentation and are not part of the verified Aient CLI release.
