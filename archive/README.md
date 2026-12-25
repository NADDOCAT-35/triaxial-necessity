---
repo: "triaxial-necessity"
language: "en"
updated: 2026-12-25
---
# Archive — turning-point versions

**Nine versions, not thirty-six.** This folder keeps the first and last version of each closed minor
series (`v0.1`–`v0.4`), plus the opening `v0.5.1`; the current `v0.5.4` (tagged) lives under `manuscript/`.
The rest are documented in [`LINEAGE-CN.md`](LINEAGE-CN.md) but not shipped as files.

All files here were processed the same way as the current manuscript: **the author's wiki-style metadata block at the top was removed, the title moved to the first line, and heading levels normalised to H1/H2/H3. The body text is unchanged.**

| Version | Bytes | sha256 (first 12) | Why it is here |
| :-- | --: | :-- | :-- |
| [v0.1.1](v0.1.1.md) | 69,242 | `e84abde49fd5` | **The first draft** (Chinese). Baseline for every later cut and reorganisation |
| [v0.1.2](v0.1.2.md) | 66,734 | `140f63790367` | **End of 0.1**: defines "connectivity event", unifies existence/phenomenon, starts terminology cleanup |
| [v0.2.1](v0.2.1.md) | 42,544 | `e9c7f8e79e3e` | **Start of 0.2**: first large contraction; removes repeated reviews and template openings |
| [v0.2.5](v0.2.5.md) | 38,537 | `04ad730f560f` | **End of 0.2**: last contraction before the bibliographic and translation round |
| [v0.3.1](v0.3.1.md) | 46,919 | `ab223f15697b` | **First pass of bibliographic verification**: page spans narrowed to what is actually cited, wrong page numbers corrected against the original PDFs, citation format unified, redundant citations removed, missing translations filled |
| [v0.3.10.9](v0.3.10.9.md) | 50,512 | `5e7baf324b09` | **End of the de-duplication chain** (nine steps). 6-gram overlap with known sources fell from 8 segments to 3 (0.25%). Every later version grows from here |
| [v0.4.1](v0.4.1.md) | 54,140 | `f2fcee7da6d6` | **First large revision round (44 items)**: claims downgraded, "form / test / limit" added per axis, non-substitution tables introduced, **new §5.4 (prediction and refutation)** |
| [v0.4.6](v0.4.6.md) | 57,524 | `03208a2b35cf` | **End of 0.4** (tag `v0.4.6`, GitHub Release); five edit-layer changes plus metadata cleanup |
| [v0.5.1](v0.5.1.md) | 57,935 | `2587d9e92e30` | **Start of 0.5**: first round from `修改建议-v0.4.6`; Abstract, §1.1, §1.2, §4.2 and §6.3 |

## Criterion: what counts as a turning point

> **A version is archived if it is the first or last version of a closed minor series.** For the still-open
> v0.5, only the opening `v0.5.1` is here; `v0.5.4` is current at the repository root and will be the 0.5 endpoint when v0.6 opens. `v0.5.3` was removed under this first/last retention.

Under that criterion the following are deliberately **not** shipped:

| Not archived | Why |
| :-- | :-- |
| `v0.2.2`–`v0.2.4` | Interior rounds of 0.2: continuous contraction; only the first and last are kept |
| `v0.3.2`–`v0.3.8` | Point fixes: cross-references, terminology, one metaphor, one example |
| `v0.3.9` | **Do not cite** — contains two wrong page numbers (Knowles 115 → 108, Heidegger 329 → 302), fixed in `v0.3.10.0` |
| `v0.3.10.0`–`.8` | De-duplication chain steps; `.9` is its endpoint and is archived instead |
| `v0.4.2`–`v0.4.4` | Interior rounds of 0.4: argument and structure changes, but not the first or last of the series; history remains in `LINEAGE-CN.md` |
| `v0.4.5` | First public version, but not the first or last archived version of 0.4; its tag `v0.4.5` remains |
| `v0.5.2` | Interior round of 0.5 |
| `v0.5.3` | Removed under the v0.5 first/last retention; history remains in `LINEAGE-CN.md` |
| `v0.5.4` | The current tagged version — it lives in the repository root, not here |
| `v0.2.2 (无文献论证版)`, `v0.3.1 (无文献论证版)` | Reading variants with the citations stripped out; they test the skeleton, not the paper |

## Where the full record is

- **Per-version notes for all 36 versions** (what changed, on what basis): [`LINEAGE-CN.md`](LINEAGE-CN.md) (Chinese)
- **Release-level summary in English**: [`../manuscript/CHANGELOG.md`](../manuscript/CHANGELOG.md)
- **Which version you hold**: for released versions, `git tag` (`v0.4.5`, `v0.4.6`, and `v0.5.4` are tagged; **only `v0.4.6` has a GitHub Release**); for the current version, the filename; cross-check against `PAPER-SHA256.txt`

**Nothing in this folder is an independently tagged release**: archive files are not separate tag objects; `v0.4.6` corresponds to the existing tag and GitHub Release, while the others are untagged. None of these files is covered by `PAPER-SHA256.txt`.
