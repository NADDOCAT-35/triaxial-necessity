---
repo: "triaxial-necessity"
language: "en"
updated: 2026-12-25
note: The Markdown manuscript is the source of truth; LaTeX and PDF are projections. This file records the v0.5.4 build boundary.
---
> **What this is**: the build boundary for the manuscript — which file is canonical and how the PDF projection is made.
>
> **Use it for**: checking which text wins, reproducing the v0.5.4 PDF, or reviewing a change to the build chain.
>
> **In one sentence**: **`02-三轴必要性_稿子-v0.5.4.md` is the manuscript; every PDF is a projection of it.**

# Build

## Source of truth

The canonical text is the Markdown manuscript in the repository root:

- [`02-三轴必要性_稿子-v0.5.4.md`](../manuscript/02-三轴必要性_稿子-v0.5.4.md) — current version, English;
- [`PAPER-SHA256.txt`](../manuscript/PAPER-SHA256.txt) — its fingerprint: `36146d922ffc1f2f24e4b03471fc747848f28237534ac6b2af0ed12c5bb0707a`, 53,677 bytes.

**If the Markdown and a PDF disagree, the Markdown wins.** Do not edit the Markdown from a PDF; fix the projection and rebuild.

## Current projection

The `v0.5.4` English build uses the Springer `sn-jnl` class with **pdfLaTeX** (10.0 pt) and its own compile directory, `02-三轴必要性_6 LaTeX/compile/v0.5.4/`. The build keeps two TeX layers:

- `...-v0.5.4-template.tex` — the customized template, read-only;
- `...-v0.5.4.tex` — a copy of that template with the v0.5.4 Markdown body filled in.

Never edit an old compiled TeX in place. Copy from the template and fill the current body. The English v0.5.4 PDF is an 18-page projection with 42 references (`thebibliography`, not BibTeX) and no separate bibliography run.

The frozen PDF is published as [`manuscript/02-三轴必要性_稿子-v0.5.4.pdf`](../manuscript/02-三轴必要性_稿子-v0.5.4.pdf); its internal build label is `ver6`. The repository copy is a linearized PDF 1.4 with object streams disabled for compatibility. **GitHub's inline PDF preview is unreliable; download the file.** It is a build product, not the canonical text.

## Build commands

From the project's `02-三轴必要性_6 LaTeX/compile/v0.5.4/` directory:

```powershell
pdflatex "The Necessity of the Triaxial Framework-v0.5.4.tex"
pdflatex "The Necessity of the Triaxial Framework-v0.5.4.tex"
```

Run pdfLaTeX until the cross-reference log is stable; do not run BibTeX for this version. The body is converted as fragments with pandoc, not as a standalone `pandoc -s` document; chapter numbers are removed, citations are converted to `\citet`/`\citep`, and the 42 references are inlined as `thebibliography`.

Before release, check:

- the `.md` fingerprint still matches `PAPER-SHA256.txt`;
- the compiled TeX was copied from the v0.5.4 template, not edited in place;
- citations and cross-references resolve, and the PDF opens at 18 pages;
- the Markdown remains the text of record.

The `sn-jnl` + `ctex` failure is a known boundary: Chinese versions use `ctexart` with XeLaTeX instead of `sn-jnl`. This repository's current manuscript is English, so the v0.5.4 projection is the English branch.

## Related

- [`manuscript/MANUSCRIPT.md`](../manuscript/MANUSCRIPT.md) — stable entry to the current manuscript;
- [`manuscript/CHANGELOG.md`](../manuscript/CHANGELOG.md) — what changed between manuscript versions;
- [`archive/LINEAGE-CN.md`](../archive/LINEAGE-CN.md) — full version lineage.
