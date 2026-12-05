# Changelog

All notable changes to **The Triaxial Framework** manuscript are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/); version numbers track the
manuscript, not the repository (packaging changes such as metadata cleanup do not bump the version).

**Versioning facts you can rely on**

| | |
| :-- | :-- |
| Released versions (git tags) | **`v0.4.5`, `v0.4.6`** |
| GitHub Releases | **one — `v0.4.6`** (v0.4.5 is tagged and archived, but has no Release page) |
| Eight turning-point versions | plain files in [`archive/`](archive/) — **not tagged, not released** |
| Full 32-version lineage, per-version notes | [`archive/LINEAGE-CN.md`](archive/LINEAGE-CN.md) (Chinese) |
| Which version you hold | `git tag`, cross-checked against `PAPER-SHA256.txt` |

## [v0.4.6] — 2026-12-06 · tag `v0.4.6` · current

Manuscript file: `02-三轴必要性_稿子-v0.4.6.md` · 57,524 B · sha256 `03208a2b…`

### Changed

- **Appendix naming** — `Appendix A` → `Appendix` throughout (8 occurrences, incl. heading). A single appendix needs no letter.
- **§4.2 Dynamic Coupling** — removed the definition-only sentence; the relation is now introduced directly through the worked example (text → image).
- **§6.3 Boundaries** — removed a repeated disclaimer that pointed back to §4.3, which already argues the analytic status in full.
- **§3 Framework** — consolidated all appendix pointers into a single sentence at the start of §3; removed the three identical sentences that closed §3.1–§3.3.
- **§4.1 Systemic Laws** — removed the closing assertion that the laws do not generate the axes; §1.2 and §4.3 already establish it.

### Chore

- Stripped the internal YAML block from the manuscript header (its wiki-style links are internal and do not resolve on GitHub); the title now opens the file.
- Heading levels normalised to one H1 (the title), H2 for chapters, H3 for sections — so the rendered outline works on GitHub.
- `PAPER-SHA256.txt` recalculated for this version.

## [v0.4.5] — 2026-12-05 · tag `v0.4.5` · first public version (no separate Release)

Manuscript file: [`archive/v0.4.5.md`](archive/v0.4.5.md) · 57,929 B

### Changed

- **Appendix §I** — three copies of the same method remark (19 words each) consolidated into one `On method` paragraph at the head of the appendix; each axis section now speaks only about its own sources.
- **§5.3** — restored the qualification `not as evidence for the axis`. Removing it earlier had left the empirical discussion exposed to a misreading it does not invite.

### Known

The manuscript header of this version still contained the internal YAML block, which GitHub renders as a table.
Fixed in v0.4.6; the historical snapshot was cleaned as well.

## Earlier versions

`v0.1.1` … `v0.4.4` are **not** tagged. Eight versions that changed the argument or its structure are kept as
plain files under [`archive/`](archive/); the remaining ones are documented, version by version, in
[`archive/LINEAGE-CN.md`](archive/LINEAGE-CN.md).

**Why the full lineage is published at all**: the paper argues that the framework is a structure arrived at by
revision. The revision record is therefore part of the evidence, not an appendix of apology. It is kept in
Chinese as the author's working record; the English summary above covers what changes between releases.

