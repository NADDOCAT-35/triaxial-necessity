# Archive — turning-point versions

**Eight versions, not thirty-two.** This folder keeps the versions in which the argument or its structure
actually changed; the rest are documented in [`LINEAGE-CN.md`](LINEAGE-CN.md) but not shipped as files.

All files here were processed the same way as the current manuscript: **the author's wiki-style metadata block at the top was removed, the title moved to the first line, and heading levels normalised to H1/H2/H3. The body text is unchanged.**

| Version | Bytes | sha256 (first 12) | Why it is here |
| :-- | --: | :-- | :-- |
| [v0.1.1](v0.1.1.md) | 69,242 | `e84abde49fd5` | **The first draft** (Chinese). Baseline for every later cut and reorganisation |
| [v0.3.1](v0.3.1.md) | 46,919 | `ab223f15697b` | **First pass of bibliographic verification**: page spans narrowed to what is actually cited, wrong page numbers corrected against the original PDFs, citation format unified, redundant citations removed, missing translations filled |
| [v0.3.10.9](v0.3.10.9.md) | 50,512 | `5e7baf324b09` | **End of the de-duplication chain** (nine steps). 6-gram overlap with known sources fell from 8 segments to 3 (0.25%). Every later version grows from here |
| [v0.4.1](v0.4.1.md) | 54,140 | `f2fcee7da6d6` | **First large revision round (44 items)**: claims downgraded, "form / test / limit" added per axis, non-substitution tables introduced, **new §5.4 (prediction and refutation)** |
| [v0.4.2](v0.4.2.md) | 56,086 | `015c27905024` | **Argumentative-level revision (6 items)**: §4.3 now admits the claim is analytic, "stipulation not derivation", presupposition ≠ identity, the three laws restricted to description |
| [v0.4.3](v0.4.3.md) | 57,041 | `df0fe014c546` | **Structural reorganisation**: the whole operational layer moved into `Appendix A`; the body keeps only pointer sentences |
| [v0.4.4](v0.4.4.md) | 57,812 | `38ac0d6a61b3` | **analytic / transcendental split** in §4.3; appendix conventions rewritten; defensive qualifications removed from §5.3; §7 rewritten |
| [v0.4.5](v0.4.5.md) | 57,929 | `8808eae5f62a` | **First public version** (tag `v0.4.5`; no separate Release page); identical to the tagged snapshot |

## Criterion: what counts as a turning point

> **A version is archived if it changed the argument or its structure — not if it only cleaned prose, fixed
> citations or shrank the text.** Position in the timeline is irrelevant.

Under that criterion the following are deliberately **not** shipped:

| Not archived | Why |
| :-- | :-- |
| `v0.1.2`, `v0.2.1`–`v0.2.5` | Cut-and-clean rounds: redundancy removed, wording tightened |
| `v0.3.2`–`v0.3.8` | Point fixes: cross-references, terminology, one metaphor, one example |
| `v0.3.9` | **Do not cite** — contains two wrong page numbers (Knowles 115 → 108, Heidegger 329 → 302), fixed in `v0.3.10.0` |
| `v0.3.10.0`–`.8` | De-duplication chain steps; `.9` is its endpoint and is archived instead |
| `v0.4.6` | The current version — it lives in the repository root, not here |
| `v0.2.2 (无文献论证版)`, `v0.3.1 (无文献论证版)` | Reading variants with the citations stripped out; they test the skeleton, not the paper |

## Where the full record is

- **Per-version notes for all 32 versions** (what changed, on what basis): [`LINEAGE-CN.md`](LINEAGE-CN.md) (Chinese)
- **Release-level summary in English**: [`../CHANGELOG.md`](../CHANGELOG.md)
- **Which version you hold**: `git tag` (`v0.4.5` and `v0.4.6` are tagged; **only `v0.4.6` has a GitHub Release**) cross-checked against `PAPER-SHA256.txt`

**Nothing in this folder is a release**: no tags, and none of these files is covered by `PAPER-SHA256.txt`.
