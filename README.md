# Proof of Insight — Specification

**Status:** Working Draft v0.7.0 — circulated for review by domain experts. Not a published standard. No production deployments exist at any version. v0.7.0 supersedes v0.6.2 with breaking changes to step identity and value encodings; v0.6.2 proofs must be re-issued, not re-labeled.

**Canonical URL:** <https://proofofinsight.org/spec/v0.7.0/>

Proof of Insight (PoI) is an open specification for verifiable evidence in agentic AI analyses operating in regulated contexts. It defines a content-addressed, signed directed acyclic graph of typed derivation steps and a single mechanical algorithm that verifies analyses produced by agentic AI systems.

## Read the specification

- Working draft (markdown): [versions/v0.7.0.md](versions/v0.7.0.md)
- Rendered version: <https://proofofinsight.org/spec/v0.7.0/>
- JSON Schema for the Insight Step: [schema/v0.7.0/step.json](schema/v0.7.0/step.json)
- Changes from v0.6.2: [CHANGELOG.md](CHANGELOG.md)
- Previous version: [versions/v0.6.2.md](versions/v0.6.2.md) — <https://proofofinsight.org/spec/v0.6.2/>

## Scope

PoI establishes that an analysis was produced as recorded. It is silent on whether the recorded analysis was the right analysis. See §1.4 of the specification for the full verification-vs-credibility scope statement.

## Contributing

Open issues for spec comments, ambiguities, conformance questions, and profile proposals. See [CONTRIBUTING.md](CONTRIBUTING.md) for the process and [GOVERNANCE.md](GOVERNANCE.md) for editorial structure. Participation in this project is governed by the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md). Security-relevant defects should be reported per [SECURITY.md](SECURITY.md).

## License

- Specification text: [CC BY 4.0](LICENSE)
- Schemas, code samples, reference artifacts: [Apache 2.0](LICENSE-CODE)
- Patent non-assertion covenant: see §0.3 of the specification

## Editorial status

Editorial control rests with Arclio LLC as interim editor. The intent is to move to an independent editorial body once the project has the adoption and contributor base to warrant it. See [GOVERNANCE.md](GOVERNANCE.md).

## Trademark

"Proof of Insight" and "PoI" are trademarks of Arclio LLC. Use of these marks to describe an implementation as conformant is governed by the PoI Conformance Mark Policy (forthcoming). Use of the marks to accurately reference this specification is permitted.
