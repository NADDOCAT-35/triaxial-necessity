---
repo: "triaxial-necessity"
remote: "https://github.com/NADDOCAT-35/triaxial-necessity"
license: "CC BY 4.0"
language: "en"
updated: 2026-12-25
note: 论文仓库的对外入口；已发布版看 git tag，当前工作版看文件名与指纹
---
> **基本背景**
> - **一句话**：**已发布版看 `git tag`，当前工作版看文件名与指纹；指纹看 `manuscript/PAPER-SHA256.txt`——两者一对，才知道引的是哪一版。**
> - **这是什么**：论文仓库的对外入口——正文、可核材料、版本指纹与改稿工艺。
> - **给谁看**：想读稿、核材料、指出错误，或引用这篇论文的人。
> - **材料口径**：README 入口，不是证据；事实源在正文或子夹。
>
> **附件（META）**：
> - —
>
> **各节**：
> - §仓库说明（A2）—— 这一节回答：仓库说明
> - §三十秒上手（A2）—— 这一节回答：三十秒上手
> - §版本与指纹的关系（A1）—— 这一节回答：版本与指纹的关系
> - §里面有什么（B2）—— 这一节回答：里面有什么
> - §一件"有但不公开"的事（C3）—— 这一节回答：一件"有但不公开"的事
> - §一条硬规矩（B1）—— 这一节回答：一条硬规矩
> - §许可与引用（C3）—— 这一节回答：许可与引用

# The Necessity of the Triaxial Framework · 论文仓库

## 仓库说明

> **English**: one paper — *The Triaxial Framework: Form, Content, and Narrative as the Structure of Cognition* — plus everything that makes its history checkable: the manuscript, a fingerprint per version, nine turning-point drafts, a CHANGELOG, and the revision workflow.
>
> **这是什么**：一篇论文（《The Triaxial Framework: Form, Content, and Narrative as the Structure of Cognition》）的**正文 ＋ 可核材料**。
>
> **The manuscript is in English.** The file names, the CHANGELOG-adjacent notes and the workflow are in Chinese; each file says so at the top.
>
> **给谁看**：想读稿子的人、想核材料的人、想指出我哪里错了的人。
>
> **Its three axes are Form, Content and Narrative** — defined in §1.2 of the manuscript (8,133 words, 53,677 bytes in this repository's sanitised copy). **On the name**: the repository is named for the topic, not for the conclusion — since v0.4.1 the paper no longer argues that exactly three axes can be proved; it argues that **a failure in any one axis is distinguishable from a failure in the others**, and states in Appendix §III what would count as refuting it.
>
> **一句话**：**已发布版看 `git tag`，当前工作版看文件名与指纹；指纹看 `manuscript/PAPER-SHA256.txt`——两者一对，就知道你引的是哪一版。**
>
> **To check a version**: for a released version, `git tag` gives the version number; for the current working version, the filename does. `manuscript/PAPER-SHA256.txt` gives the hash — if they agree, you are holding that exact text.
>
> **版本怎么管**：用 git 管版本。**每一版改了什么，看 [`manuscript/CHANGELOG.md`](manuscript/CHANGELOG.md)（English）；完整版本谱系与逐版依据见 [`archive/LINEAGE-CN.md`](archive/LINEAGE-CN.md)（中文）。**
>
> **Repository**: `github.com/NADDOCAT-35/triaxial-necessity` — one paper per repository; this repository holds only paper 02 (the 02 is the author's working-library index, with no public meaning).
>
> **仓库**：`github.com/NADDOCAT-35/triaxial-necessity`（**一仓一篇**：这个仓只装 `02` 这一篇；`02` 是工作库里的项目序号，没有公开含义）
>
> **Project start**: **2026-12-05** — the first public version, `v0.4.5`; earlier drafts are part of the lineage only, not the start of this public project.
>
> **项目起点**：**2026-12-05**——首个公开版本 `v0.4.5`；此前的稿子只作为版本谱系中的早期草稿，不作为这个公开项目的起点。

## 三十秒上手

| 你想…… | 去 |
| :-- | :-- |
| **读现在的稿子** | `manuscript/02-三轴必要性_稿子-v0.5.4.md` |
| 下载当前稿的 PDF 投影 | [`manuscript/02-三轴必要性_稿子-v0.5.4.pdf`](manuscript/02-三轴必要性_稿子-v0.5.4.pdf)（GitHub 内嵌预览不稳，先下载） |
| **稳定入口（不复制正文）** | [`manuscript/MANUSCRIPT.md`](manuscript/MANUSCRIPT.md) |
| 读某一版旧稿 | 看 [`archive/`](archive/)——九个转折点版本（首版＋已闭合系列的末版；v0.5.3 已撤档）；全谱见 [`archive/LINEAGE-CN.md`](archive/LINEAGE-CN.md) |
| 看某一版改了什么 | [`manuscript/CHANGELOG.md`](manuscript/CHANGELOG.md) |
| **确认你引的这版和我这版相同** | `manuscript/PAPER-SHA256.txt`（sha256 ＋ 字节数） |
| 看 `.md` 与 PDF 的关系 | [`docs/BUILD.md`](docs/BUILD.md) |
| **挑战“什么会推翻它”** | [`docs/FEEDBACK.md`](docs/FEEDBACK.md) |
| 知道我是怎么改的 | `SOP/论文改稿工艺.md`（九道工序，每道五段） |
| 引用 | [`citation.bib`](citation.bib)（BibTeX）或 `CITATION.cff`（版本、日期、许可、作者） |

## 版本与指纹的关系

**已发布版本 ＝ 一个 git tag ＋ 一行指纹；当前工作版 ＝ 文件名 ＋ 一行指纹**：

```
tag v0.4.6         ← 已发布版本号（历史）
v0.5.4             ← 当前版（已打 tag，尚未 push）
manuscript/PAPER-SHA256.txt   ← 该版正文的 sha256 与字节数
```

**判据**：对已发布版，`git checkout v0.5.4` 之后算 sha256，**必须与 `manuscript/PAPER-SHA256.txt` 一致**；对当前工作版，用 `manuscript/02-三轴必要性_稿子-v0.5.4.md` 与 `manuscript/PAPER-SHA256.txt` 对。不一致＝你手上那版不是这一版。

```powershell
# 校验工作区文件（Windows）
(Get-FileHash "manuscript/02-三轴必要性_稿子-v0.5.4.md" -Algorithm SHA256).Hash.ToLower()
```
```bash
# 校验仓库里的 blob（跨平台，最可靠）
git cat-file blob HEAD:manuscript/02-三轴必要性_稿子-v0.5.4.md | sha256sum
```

**一个坑（2026-12-05 踩过）**：**别用 PowerShell 的 `>` 重定向取 blob 再算哈希**——它会改换行/加 BOM，算出来的哈希与记录不符，看着像"文档坏了"，其实是**校验工具坏了**。要重定向就用 `cmd /c "git cat-file blob ... > 文件"`，或者直接用上面的管道版。

## 里面有什么

```
manuscript/
  02-三轴必要性_稿子-v0.5.4.md   正文（当前版，英文）
  02-三轴必要性_稿子-v0.5.4.pdf  当前版的 PDF 投影
  PAPER-SHA256.txt              当前版的指纹
  MANUSCRIPT.md                当前稿稳定入口（指针，不复制正文）
  CHANGELOG.md                 发布版与工作版改了什么（英文）
docs/                         BUILD.md（构建边界）／FEEDBACK.md（可挑战清单）
CITATION.cff                  引用元数据（版本／日期／许可／作者）
citation.bib                  BibTeX 引用；DOI 先空，等 Zenodo
LICENSE                       CC BY 4.0（适用范围见文件内说明）
archive/                      九个转折点版本（首版＋已闭合系列末版）＋ 英文索引 ＋ 中文全谱
SOP/                          改稿工艺（九道工序 ＋ 一个子工序；中文）
```

## 一件"有但不公开"的事

**这篇论文曾经过一次外部审计**（审计针对 v0.3.5，结论为 major revision），作者已逐条回应并改到当前版本。

**审计原文不放进本仓库**，理由两条：①那是**别人写的评审文字**，公开需经对方同意；②它审的是旧版，公开会让读者拿旧判词对当前稿。

**所以本仓库里没有 `audit/` 目录，这是有意的**，不是遗漏。

## 一条硬规矩

**引用请带版本号与指纹**——只说"这篇论文"等于没说是哪一版；`CITATION.cff` 与 `manuscript/PAPER-SHA256.txt` 一起给。

## 许可与引用

**CC BY 4.0**（[全文](LICENSE) ｜ [人话版](https://creativecommons.org/licenses/by/4.0/deed.zh)）：可转载、改编、商用，**须署名，并标明你改过什么**。

**适用范围**：本仓库内由作者撰写的全部文本——论文稿各版本、改稿工艺与说明文档。

**不在本许可内**：文内引用的第三方文献原文（权利属各自权利人）；两个「无文献论证版」试读稿不在此仓。

**免责**：本材料是研究文档，不构成任何专业建议；作者不对使用后果承担责任。

引用格式见 `CITATION.cff`（一键引用按钮在仓库右侧）。
