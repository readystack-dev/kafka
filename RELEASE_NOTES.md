# Apache Kafka 4.4.0 — ReadyStack release `4.4.0-CE-ubuntu24.04-r10`

Generated 2026-12-02 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/kafka:4.4.0-CE-ubuntu24.04-r10` (linux/amd64). Index digest `sha256:18f8dc2b16e3109a9ccc8fe13f5a917853ce97ef66614b66d09692cac4176a6c` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:6eb56091f4e6883077e1f31ada4054aeb77782e65657f3735c15536efc8c9c89` [`TARGET_DIGEST.txt`].
- **Upstream:** Apache Kafka 4.4.0 built from source at `4.4.0-rc4` of https://github.com/apache/kafka — upstream notes: https://github.com/apache/kafka/releases/tag/4.4.0-rc4 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `eclipse-temurin:25-jre-noble`; runtime user `kafka`.
- **Build:** `source-rebuild-java`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `4.4.0-CE-ubuntu24.04-r9`.

## What changed in this release

- Upstream version unchanged (4.4.0); ReadyStack rebuild.
- Apache Kafka 4.4.0 is unchanged from the release this supersedes (4.4.0-CE-ubuntu24.04-r9); this release rebuilds it. Changes: libexpat1 moves from 2.6.1-2ubuntu0.7 to 2.6.1-2ubuntu0.8 (USN-9276-1). Settings, ports and data volumes are those of 4.4.0-CE-ubuntu24.04-r9: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-02)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `kafka` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/kafka:4.4.0-CE-ubuntu24.04-r10` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** The PLAINTEXT listener on port 9092 has no authentication and no encryption (upstream's default): any client that can reach it can create, read, write and delete topics. Keep it on a private network, or configure SASL/SSL listeners with KAFKA_* variables.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:6eb56091f4e6883077e1f31ada4054aeb77782e65657f3735c15536efc8c9c89`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 12 of 12 use cases passed (12 authored) against the running image [`docs/validation/test-results.json`].

## Known issues

- **high** (upstream): Unauthenticated access by default [`RSD-kafka-4d93679717`]

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/kafka:4.4.0-CE-ubuntu24.04-r10
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

