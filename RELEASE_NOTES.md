# Apache Kafka 4.4.0 — ReadyStack release `4.4.0-CE-ubuntu24.04-r9`

Generated 2026-11-30 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/kafka:4.4.0-CE-ubuntu24.04-r9` (linux/amd64). Index digest `sha256:81d74d0083044cbcf70215b58d7a378639401cc55dd9a2997131ee90985a7ba7` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:2fc41ea70083db74aa4343efafca4cd5bfaf2e7b2e714e14bde6b3e97e471fdc` [`TARGET_DIGEST.txt`].
- **Upstream:** Apache Kafka 4.4.0 built from source at `4.4.0-rc4` of https://github.com/apache/kafka — upstream notes: https://github.com/apache/kafka/releases/tag/4.4.0-rc4 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `eclipse-temurin:25-jre-noble`; runtime user `kafka`.
- **Build:** `source-rebuild-java`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `4.4.0-CE-ubuntu24.04-r8`.

## What changed in this release

- Upstream version unchanged (4.4.0); ReadyStack rebuild.
- Apache Kafka 4.4.0 is unchanged from the release this supersedes (4.4.0-CE-ubuntu24.04-r8); this release rebuilds it. Changes: the image is rebuilt on the current eclipse-temurin:25-jre-noble image (sha256:3c39d67240da…), which its maintainers updated after 4.4.0-CE-ubuntu24.04-r8 was built on sha256:f3dd0838e69b…. Settings, ports and data volumes are those of 4.4.0-CE-ubuntu24.04-r8: replace the container with this image on the same volumes.

## Security status at release (measured 2026-11-30)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `kafka` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/kafka:4.4.0-CE-ubuntu24.04-r9` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** The PLAINTEXT listener on port 9092 has no authentication and no encryption (upstream's default): any client that can reach it can create, read, write and delete topics. Keep it on a private network, or configure SASL/SSL listeners with KAFKA_* variables.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:2fc41ea70083db74aa4343efafca4cd5bfaf2e7b2e714e14bde6b3e97e471fdc`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 12 of 12 use cases passed (12 authored) against the running image [`docs/validation/test-results.json`].

## Known issues

- **high** (upstream): Unauthenticated access by default [`RSD-kafka-242f76dd14`]

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/kafka:4.4.0-CE-ubuntu24.04-r9
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

