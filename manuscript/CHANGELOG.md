---
repo: "triaxial-necessity"
language: "en"
updated: 2026-12-25
---
# Changelog

All notable changes to **The Triaxial Framework** manuscript are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/); version numbers track the
manuscript, not the repository (packaging changes such as metadata cleanup do not bump the version).

**Versioning facts you can rely on**

| | |
| :-- | :-- |
| Released versions (git tags) | **`v0.4.5`, `v0.4.6`, `v0.5.4`** |
| GitHub Releases | **one — `v0.4.6`** (v0.4.5 is tagged, but is not in the current archive and has no Release page) |
| Nine turning-point versions | plain files in [`archive/`](../archive/) — **eight are not tagged; `v0.4.6` also has a tag and GitHub Release** (current v0.5.4 stays under `manuscript/`) |
| Full 36-version lineage, per-version notes | [`archive/LINEAGE-CN.md`](../archive/LINEAGE-CN.md) (Chinese) |
| Which version you hold | `git tag`, cross-checked against `PAPER-SHA256.txt` |

## [v0.5.4] — 2026-12-25 · current version (tagged)

Manuscript file: `02-三轴必要性_稿子-v0.5.4.md` · 53,677 B in this repository (source 53,874 B) · 8,133 words

### Changed

- Executed `修改建议-v0.5.3` (13 items, including two literature errors): restored the cited proposition, tightened repetition and cross-references, and fixed the remaining literature entries.
- No argumentative turn: this version is a small correction round on top of v0.5.3.

## [v0.5.3] — 2026-12-24 · not archived (no tag)

Manuscript file: `v0.5.3` was removed from `archive/` under the v0.5 first/last retention; 53,675 B · 8,121 words

### Changed

- Executed `修改建议-v0.5.2` (15 items): three posture edits, six light-repetition edits, four editorial items, and two paragraph merges.
- No argumentative turn; this is the last version before the current v0.5.4; it was removed from the archive.

## [v0.5.2] — 2026-12-24 · working version (not archived, no tag)

Manuscript file: not shipped in this repository; see `archive/LINEAGE-CN.md`.

### Changed

- Executed `修改建议-v0.5.1` (8 items): tightened §5, §4.1 and §2; added the §1.2 and §6.3 bridges; reduced the manuscript to roughly 8,300 words.
- No argumentative turn.

## [v0.5.1] — 2026-12-23 · archived (no tag)

Manuscript file: [`archive/v0.5.1.md`](../archive/v0.5.1.md) · 57,935 B · 8,816 words

### Changed

- Executed the first v0.5 round from `修改建议-v0.4.6`: Abstract and §1.1 opening, §1.2 C2, §4.2 B1, §6.3 item 6 and C3 A4.
- B5 was deferred; the D3 bridge was left for v0.5.2. §2, §3 and §5 were not changed.

## [v0.4.6] — 2026-12-06 · tag `v0.4.6` · archived

Manuscript file: [`archive/v0.4.6.md`](../archive/v0.4.6.md) · 57,524 B · sha256 `03208a2b…`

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

Manuscript file: [`v0.4.5` tag](https://github.com/NADDOCAT-35/triaxial-necessity/tree/v0.4.5) · 57,929 B (not in the current archive)

### Changed

- **Appendix §I** — three copies of the same method remark (19 words each) consolidated into one `On method` paragraph at the head of the appendix; each axis section now speaks only about its own sources.
- **§5.3** — restored the qualification `not as evidence for the axis`. Removing it earlier had left the empirical discussion exposed to a misreading it does not invite.

### Known

The manuscript header of this version still contained the internal YAML block, which GitHub renders as a table.
Fixed in v0.4.6; the historical snapshot was cleaned as well.

## Earlier versions

`v0.1.1` … `v0.4.4` and `v0.5.1` … `v0.5.3` are **not** tagged; `v0.4.5`, `v0.4.6`, and `v0.5.4` are tagged. Nine versions — the first and last of each closed minor series; for the still-open v0.5, only the opening v0.5.1 is in `archive/`, while v0.5.4 is current under `manuscript/` and v0.5.3 was removed — are kept as
plain files under [`archive/`](../archive/); the remaining ones are documented, version by version, in
[`archive/LINEAGE-CN.md`](../archive/LINEAGE-CN.md).

**Why the full lineage is published at all**: the paper argues that the framework is a structure arrived at by
revision. The revision record is therefore part of the evidence, not an appendix of apology. It is kept in
Chinese as the author's working record; the English summary above covers what changes between releases.
