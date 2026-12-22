# Verify a release

_Back to the [README](../README.md)_

The [Quickstart](../README.md#quickstartthe-commands) verifies the signed checksum manifest. This page adds the full build-provenance check.

For the full build-provenance check, also download `multiple.intoto.jsonl` and
use a current [GitHub CLI](https://cli.github.com/) to verify the Sigstore
signature, Rekor entry, exact workflow certificate, artifact digest, and source
identity. The first verification authenticates the exact source commit in the
workflow certificate. The second verification pins that certificate digest
explicitly, avoiding a self-referential release-commit SHA in these instructions:

```sh
curl -fsSL "${BASE}/multiple.intoto.jsonl" \
  -o "${RELEASE_DIR}/multiple.intoto.jsonl"
cd "${RELEASE_DIR}"
# Keep the existing verifier policy for release cores through 0.11.25.
PROVENANCE_BUILDER_ID="https://github.com/haf/glimt/.github/workflows/aient-cli-provenance.yml@refs/tags/v1.0.1"
SIGNER_DIGEST="cdab76e75fef610b59a7f528a6dba359e624d6af"
if [ "$(printf '%s' "${VERSION%%-*}" | jq -R 'split(".") | map(tonumber) | . >= [0, 11, 26]')" = "true" ]; then
  PROVENANCE_BUILDER_ID="https://github.com/haf/glimt/.github/workflows/aient-cli-provenance.yml@refs/tags/v1.0.2"
  SIGNER_DIGEST="b8a0804fa277bbc2ec297c7c2f0c8b9376c482a8"
fi
RUNNER_POLICY=""
if [ "$(printf '%s' "${VERSION%%-*}" | jq -R 'split(".") | map(tonumber) | . >= [0, 12, 6]')" = "true" ]; then
  PROVENANCE_BUILDER_ID="https://github.com/haf/glimt/.github/workflows/aient-cli-provenance.yml@refs/tags/v1.0.3"
  SIGNER_DIGEST="7bddfaaf64be735f2b2668bdb7a4659bb5f3aeb7"
  # v1.0.3 signs only on GitHub-hosted runners.
  RUNNER_POLICY="--deny-self-hosted-runners"
fi
verify_provenance() {
  gh attestation verify "${ARCHIVE}" \
    --bundle multiple.intoto.jsonl \
    --repo haf/glimt \
    --predicate-type https://slsa.dev/provenance/v0.2 \
    --cert-identity \
      "${PROVENANCE_BUILDER_ID}" \
    --cert-oidc-issuer https://token.actions.githubusercontent.com \
    --source-ref "refs/tags/${TAG}" \
    --signer-digest "${SIGNER_DIGEST}" \
    ${RUNNER_POLICY} \
    "$@" \
    --format json
}
verify_provenance > provenance-verification.json

SOURCE_DIGEST="$(
  jq -er '
    if type != "array" or length != 1 then
      error("expected exactly one verified provenance result")
    else
      .[0].verificationResult.signature.certificate.sourceRepositoryDigest as $digest
      | if ($digest | type) != "string" or
          (($digest | test("^[0-9a-f]{40}$")) | not)
        then error("verified certificate has no exact source repository digest")
        else $digest
        end
    end
  ' provenance-verification.json
)"

verify_provenance --source-digest "${SOURCE_DIGEST}" > \
  provenance-verification-pinned.json

jq -e --arg source "git+https://github.com/haf/glimt@refs/tags/${TAG}" \
  --arg sha "${SOURCE_DIGEST}" --arg builder "${PROVENANCE_BUILDER_ID}" '
    length == 1 and
    .[0].verificationResult.signature.certificate.sourceRepositoryDigest == $sha and
    .[0].verificationResult.statement._type ==
      "https://in-toto.io/Statement/v0.1" and
    .[0].verificationResult.statement.predicateType ==
      "https://slsa.dev/provenance/v0.2" and
    (.[0].verificationResult.statement.subject | length) == 18 and
    .[0].verificationResult.statement.predicate.builder.id == $builder and
    .[0].verificationResult.statement.predicate.buildType ==
      "https://github.com/slsa-framework/slsa-github-generator/generic@v1" and
    .[0].verificationResult.statement.predicate.invocation.configSource == {
      uri: $source,
      digest: {sha1: $sha},
      entryPoint: ".github/workflows/aient-cli-release.yml"
    } and
    .[0].verificationResult.statement.predicate.materials == [{
      uri: $source,
      digest: {sha1: $sha}
    }]
  ' provenance-verification-pinned.json > /dev/null
```

The verified source is `haf/glimt` and the provenance builder is the immutable
repository-owned `aient-cli-provenance.yml` workflow, while this public
repository is only the byte-for-byte release host. The existing verification
policy through release core 0.11.25 pins `v1.0.1`; cores 0.11.26 through 0.12.5
pin `v1.0.2`; core 0.12.6 and later pin `v1.0.3`, each including their
prereleases. Each release verifies against the one builder that signed it,
without accepting an arbitrary builder ref. That distinction is
intentional. `gh attestation verify` performs the cryptographic and identity
verification; the final exact predicate check is not a replacement for it. See
[Security](../SECURITY.md).
