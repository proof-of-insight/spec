# Releasing

How a new version of the Proof of Insight specification is cut and published. This
runbook owns the **release mechanics** and the **cross-repo (spec + site) steps**. It
deliberately does not repeat:

- **Commit and changelog discipline** → [CONTRIBUTING.md](CONTRIBUTING.md).
- **Version-number rules** (including the pre-1.0 "breaking changes bump the minor"
  rule) → [GOVERNANCE.md](GOVERNANCE.md).

> **Status of this runbook.** Steps marked **⚠️ first run** have not been executed even
> once. The v0.6.2 freeze (Phase 0) and the v0.7.0 release are their first validation —
> correct this file in the same session if reality differs from what is written here.

## Repositories

| Repo | Role |
| :--- | :--- |
| `proof-of-insight/spec` (this repo) | The versioned document, schema, changelog. The signed **tag** is the source of truth. |
| `proof-of-insight/website` | Renders each **tagged** spec version to `proofofinsight.org/spec/vX.Y.Z/` (HTML + PDF) and serves the landing page. |

## What a version is made of

- `versions/vX.Y.Z.md` — the document.
- `schema/vX.Y.Z/step.json` — the one published (illustrative) schema. The manifest,
  manifest-level attestation, bundle, and verification-report schemas ship with the
  conformance suite, not here (see the spec's Appendix A scope note).
- signed git tag `vX.Y.Z` — the immutable source the site renders from.
- GitHub Release `vX.Y.Z` with `poi-vX.Y.Z.pdf` attached.
- canonical URLs: `proofofinsight.org/spec/vX.Y.Z/`, `.../schema/vX.Y.Z/step.json`.

## The one ordering rule that matters

The site renders `/spec/vN/` from whatever `SPEC_REF_OVERRIDE` points at (a bootstrap
override, currently `main`) until vN is tagged and the override removed. **Therefore:
tag version N (Phase 0) before the first commit of version N+1 lands on `main`.**
Otherwise the live `/spec/vN/` page silently mutates into N+1-in-progress. This is the
single most important step in the whole runbook.

## Prerequisites (one-time, per editor machine)

- [ ] **⚠️ first run — Commit signing.** Branch protection on `spec` requires signed
  commits and tags. Configure one of:
  - GPG — `git config --global commit.gpgsign true` plus a published GPG key; or
  - SSH — `git config --global gpg.format ssh && git config --global user.signingkey <key> && git config --global commit.gpgsign true`.
  - Verify a `git commit -S` and `git tag -s` succeed and show a good signature.

---

## Phase 0 — Freeze the current version (vN)

Run this once vN is ready to become immutable. It is the prerequisite for opening N+1.

1. [ ] Clean working tree — nothing stray gets into the tag (the per-developer
   `scratch-plan.md` is gitignored).
2. [ ] **⚠️ first run** Tag and push (signed):
   ```sh
   git tag -s vN -m "Working Draft vN"
   git push origin vN
   ```
3. [ ] **⚠️ first run** Build the PDF and attach it as a release asset. Run from the
   **website** repo — it carries the fonts and the xelatex preamble:
   ```sh
   ./build/render-spec.sh vN --ref vN          # → spec/vN/poi-vN.pdf
   gh release create vN spec/vN/poi-vN.pdf \
     --repo proof-of-insight/spec \
     --title "Proof of Insight vN (working draft)" \
     --notes "Working draft. See CHANGELOG.md."
   ```
4. [ ] **Website — pin vN to its tag.** In
   `website/.github/workflows/build-and-deploy.yml`, remove the bootstrap line
   `SPEC_REF_OVERRIDE: "main"` so every version in `SPEC_VERSIONS` renders from its
   immutable tag. Commit (`ci: pin vN render to immutable tag`), push, and confirm the
   Pages deploy still renders `/spec/vN/`.

> After Phase 0, `/spec/vN/` is frozen to the tag and you have a clean baseline to open
> N+1 against.

## Phase 1 — Open the next working draft (vM) — *spec repo*

Mechanical, no semantics yet. Each numbered step is its own commit (CONTRIBUTING).

1. [ ] `cp versions/vN.md versions/vM.md` → `spec: open vM working draft from vN`.
2. [ ] Bump every version string (see **Version-string checklist**) in one commit →
   `spec: set vM version strings and canonical URLs`.
3. [ ] `cp -r schema/vN schema/vM`, bump `$id` + `version` const →
   `spec: add vM schema skeleton`.
4. [ ] Add `## [vM] — UNRELEASED (working draft)` to CHANGELOG.md →
   `docs: open vM changelog section`.

## Phase 2 — Land substantive changes — *spec repo*

- One logical change per commit, ≤1 CHANGELOG bullet (CONTRIBUTING). The spec text, its
  Appendix D entry, the CHANGELOG bullet, and any schema change move together in the
  **same** commit.
- Substantive changes (new or modified semantics) need an RFC issue with a 14-day
  comment window (GOVERNANCE), referenced in the commit.
- Keep `schema/vM/step.json` in sync with the prose; re-run the schema test harness
  before tagging.

## Phase 3 — Cut vM — *spec repo*

1. [ ] Finalize CHANGELOG: `UNRELEASED` → the release date.
2. [ ] Confirm the version-string checklist is fully green and the schema validates.
3. [ ] Tag + PDF release asset — same as Phase 0 steps 2–3, for vM.

## Phase 4 — Publish vM on the site — *website repo*

1. [ ] `build-and-deploy.yml`: `SPEC_VERSIONS: "vN vM"` — **append**, don't replace.
   Versioned URLs are permanent; old versions stay rendered.
2. [ ] **PDF glyph check.** If vM introduced new math/Greek symbols, add them to the
   `newunicodechar` block in `build/render-spec.sh` (maps the glyph to DejaVu Sans), or
   they render as empty boxes in the PDF. Audit with:
   `python3 -c "import sys;[print(hex(ord(c)),c) for c in set(open('versions/vM.md').read()) if ord(c)>0x2000]"`
   and compare against the glyphs already mapped in the preamble.
3. [ ] Update `index.html` (see **Landing-page checklist**). There is **no
   `/spec/latest/` indirection**, so this is required for vM to be discoverable.
4. [ ] Commit `feat(site): publish vM spec render`, push, confirm the deploy renders
   `/spec/vM/` and the landing page points at vM.

---

## Version-string checklist (spec doc — Phase 1, re-verify at Phase 3)

Every place the version is written, in `versions/vX.Y.Z.md` unless noted:

- [ ] Title line — `**Version X.Y.Z — Working Draft**`
- [ ] **Status** ¶ — companion-document forward references
- [ ] **Versioning** ¶ — the `"X.Y.Z"` literal(s)
- [ ] §0.1 — canonical URL `/spec/vX.Y.Z/`
- [ ] §2.1 — "This document specifies `"X.Y.Z"`"
- [ ] §2.7 — `manifest_version: "X.Y.Z"`
- [ ] Appendix A — inline schema `$id` + `version` const
- [ ] Appendix D — heading "Changes from vN"
- [ ] End line — `*End of vX.Y.Z working draft.*`
- [ ] `schema/vX.Y.Z/step.json` — `$id` + `version` const (standalone copy)
- [ ] CHANGELOG.md — `## [X.Y.Z] — DATE (working draft)` (date it at the release, Phase 3)
- [ ] `README.md` — Status line, Canonical URL, the "Read the specification" links (working draft, rendered, schema), and "Changes from vN"; keep a "Previous version" pointer to vN
- [ ] `website/index.html` — the landing-page swap (see the Landing-page checklist below), done at Phase 4 when the version is tagged and rendered

Audit: `grep -n "vN" versions/vX.Y.Z.md README.md` should return only intentional
"changes-from-vN" / "previous version" prose, never a live URL, `$id`, or `manifest_version`.

## Landing-page checklist (`website/index.html` — Phase 4)

Today every `v0.6.2` reference is a "current version" reference (there is no
version-history list), so vM is a wholesale swap **plus** one prose rewrite:

- [ ] `<meta name="description">` and `og:description` — "Working draft vX.Y.Z"
- [ ] Status bar; hero `<dl class="meta">` Version and Canonical URL
- [ ] CTA buttons — `/spec/vX.Y.Z/` and `/spec/vX.Y.Z/poi-vX.Y.Z.pdf`
- [ ] Footer — spec / PDF / schema links and the "Changes from vN" link
- [ ] **Versioning ¶ (prose).** Rewrite the "supersedes … backward-compatible … no
  producer rendered non-compliant" sentence. For a **breaking** release this is false —
  state the actual compatibility impact and point at GOVERNANCE's pre-1.0 rule.

## Known website limitation

`SPEC_REF_OVERRIDE` is **global** — it applies to every version in `SPEC_VERSIONS` at
once. You therefore cannot render an untagged draft of vM from `main` while keeping vN
pinned to its tag; the site publishes **tagged versions only**. A live preview of an
in-progress draft would need a per-version override (e.g. `SPEC_REF_OVERRIDE_vM`), which
is a future website enhancement, not required by this runbook.
