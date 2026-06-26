# Changelog

All notable changes to the Proof of Insight specification are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); the protocol follows semantic-style versioning at the protocol level (see [GOVERNANCE.md](GOVERNANCE.md)).

## [0.7.0] — 2026-06-25 (working draft)

Document and protocol version are intentionally the same. **v0.7.0 is not backward-compatible with v0.6.2.** It is the single pre-1.0 revision that alters identity computation and value encodings; every v0.6.2 proof must be re-issued under v0.7.0 to claim v0.7.0 conformance. No production deployments exist at any version. The rationale for taking these changes as a minor bump (rather than as a major bump or a sequence of patches) is given in the specification's Appendix E and in [GOVERNANCE.md](GOVERNANCE.md); the pre-1.0 versioning rule is stated there. A full, grouped change list is in the specification's Appendix D.

### Changed (breaking)

- **Step identity excludes the timestamp.** Identity is now `digest(to_timestamp(step))` over fields 1–6 (including the signature, excluding the timestamp); the timestamp authority attests to the step identity directly (§2.1, §2.5). Removes timestamp-authority latency from proof construction, stabilizes identity under token nondeterminism, and permits re-timestamping under authority migration.
- **Structured digest objects.** Every digest is a `{alg, value}` object with an explicit algorithm identifier (§1.5). Pulled forward from the v0.6.2 deferral list; this is the hash-agility mechanism.
- **Structured signature objects.** Every signature is a `{alg, key_id?, value}` object carrying explicit scheme metadata (§1.5). Pulled forward from the v0.6.2 deferral list.
- **`output_encoding` REQUIRED.** `compute` and `reason` payloads MUST declare the canonical artifact encoding governing their output digest (§2.2.2, §2.2.3, §2.5.1).
- **Duplicate-edge prohibition.** A step MUST NOT reference the same predecessor through more than one edge (§2.3, §2.6).
- **`redaction_policy` removed.** Replaced by the disclosure-limited carrier and `redactions` record of §2.2.5.

### Added

- **Coverage over prespecified analysis inventories.** Where a prespecification claim body carries an analysis inventory, every entry MUST map to a non-superseded output bound by an `analysis_id`, making selective recording mechanically detectable (§5.6, §5.1 L4A req. 3, §4.6, threat 11). Vacuous where no inventory exists.
- **Disclosure-limited (redacted) artifacts.** Dual-commitment carrier: binding digest over unredacted content, disclosed redacted form, registered policy, authorized-verifier tier, per-step basis accounting (§2.2.5, threat 13).
- **Archival bundles and offline verification.** Self-contained packaging with independently confirmed completeness; offline verification through gate 4 (§2.8).
- **Verification report format.** A normative JSON form for verifier output (§3.5).
- **Manifest-level attestations.** Specified as separately-signed sibling objects, completing the v0.6.2 deferral (§2.9).
- **Tool-call log and visible-rationale carriers.** The artifacts behind the existing hashes gain defined homes in the `reason` payload (§2.2.3).
- **Independence classes I1/I2/I3.** L4A independence requirement strengthened from "distinct identity" to ≥I2 with a profile-declared class per role (§5.0).
- **Skew tolerance δ.** Timestamp ordering checked with a profile-set tolerance (default 300 s), with the ordering guarantee attributed to the hash chain (§2.4, §3.1).
- **Signing-time authorization.** All authority checks evaluate as of `timestamp.value`; profiles must support historical authority resolution (§3.2).
- **Threats 11–13.** Selective recording, input-channel manipulation, redaction abuse (§6).

### Fixed

- **Canonical artifact encoding defined.** `jcs+json` and `octet-stream` registered; the NaN/Infinity hazard for JSON outputs stated, closing a normative gap in v0.6.2 (§2.5.1).
- **Claim-type identifier form.** Compact `family/name` identifiers legitimized alongside absolute URIs, resolving the v0.6.2 schema/prose contradiction (§2.2.4).
- **Regenerated JSON Schema.** Appendix A and `schema/v0.7.0/step.json` regenerated against the v0.7.0 field set (digest/signature objects, artifact carriers, required `output_encoding`, compact claim types).

## [0.6.2] — 2026-05-14 (working draft)

Document and protocol version are intentionally the same. v0.6.2 supersedes v0.6.1 with backward-compatible additions and clarifications. No producer compliant with v0.6.1 is rendered non-compliant by v0.6.2.

### Added

- **L4 split.** L4 (Attested) is split into L4A (Independently Attested) and L4R (Reproducible). L4A admits R2 reasoning throughout under independent attestation; L4R requires R3 for designated high-stakes outputs. v0.6.1 L4 claims map to v0.6.2 L4R.
- **Verification basis on the manifest.** New OPTIONAL `verification_basis` field on the manifest (§2.7), with values `replay-verifiable`, `linkage-verifiable-only`, or `resolution-limited`. Verifiers MUST report the achieved basis alongside the accept/reject decision.
- **Extended `conditioned-on` edge form.** OPTIONAL `context_role` and `declared_relevance_hash` fields pin the producer's assertion about contextual relevance without making the relation replay-verifiable.
- **PoI Core Test Profile (forward reference).** Appendix B now references a planned minimal executable profile (Ed25519 signatures, RFC 3161 or mock timestamps, inline-only invocations, deterministic toy compute functions, fixed claim-type vocabulary) intended to make §3 testable end-to-end without production infrastructure.
- **Threat model addition.** §6 adds threat 10 (verification-basis overclaiming).

### Changed

- **Patent covenant interim language.** §0.3 now states that, until a conformance test suite is published for a given version, the patent non-assertion covenant applies to good-faith implementations of the normative requirements of §§1–5 at that version.
- **Positioning clarification (§1.2).** §1.2 now opens with an explicit statement that PoI is a verification protocol, not an analytical platform or workflow tool, and that the protocol does not depend on or specify the workflow that produced an analysis. Clarification only; no new normative requirement.

### Fixed

- **Schema `$id` path typo.** The JSON Schema's `$id` was `https://proofofinsight.org/schemas/v0.6.2/step.json` (plural `schemas`); corrected to `https://proofofinsight.org/schema/v0.6.2/step.json` (singular `schema`) to match the path the canonical site already serves and the repository's own `schema/` directory. Fixed in both the standalone schema file and the Appendix A inline copy.

### Deferred to v0.7

- Structured digest object (`{alg, value}`) for hash agility.
- Structured signature object (`{alg, key_id, value}`) carrying explicit scheme metadata.
- Manifest-level attestations as a separately-signed sibling object type.
- Companion publication of the PoI Core Test Profile and the first version of the conformance test suite.

## [0.6.1] — earlier

Internal pre-publication draft. Not separately preserved in this repository.
