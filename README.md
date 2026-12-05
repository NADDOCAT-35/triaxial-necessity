# The Necessity of the Triaxial Framework · 论文仓库

> **English**: one paper — *The Triaxial Framework: Form, Content, and Narrative as the Structure of Cognition* — plus everything that makes its history checkable: the manuscript, a fingerprint per version, eight turning-point drafts, a CHANGELOG, and the revision workflow.
> **The manuscript is in English.** The file names, the CHANGELOG-adjacent notes and the workflow are in Chinese; each file says so at the top.
> **Its three axes are Form, Content and Narrative** — defined in §1.2 of the manuscript (8,521 words, 57,524 bytes). **On the name**: the repository is named for the topic, not for the conclusion — since v0.4.1 the paper no longer argues that exactly three axes can be proved; it argues that **a failure in any one axis is distinguishable from a failure in the others**, and states in §5.4 what would count as refuting it.
> **To check a version**: `git tag` gives the version number, `PAPER-SHA256.txt` gives the hash of that version — if they agree, you are holding that exact text.

> **这是什么**：一篇论文（《The Triaxial Framework: Form, Content, and Narrative as the Structure of Cognition》）的**正文 ＋ 可核材料**。
> **给谁看**：想读稿子的人、想核材料的人、想指出我哪里错了的人。
> **一句话**：**版本看 `git tag`，指纹看 `PAPER-SHA256.txt`——两者一对，就知道你引的是哪一版。**
>
> **仓库**：`github.com/NADDOCAT-35/triaxial-necessity`（**一仓一篇**：这个仓只装 `02` 这一篇；`02` 是工作库里的项目序号，没有公开含义）
>
> **版本怎么管**：不再维护手工快照，改为 git 管版本（2026-12-05 起）。**每一版改了什么，看 [`CHANGELOG.md`](CHANGELOG.md)（English）；完整版本谱系与逐版依据见 [`archive/LINEAGE-CN.md`](archive/LINEAGE-CN.md)（中文）。**

## 三十秒上手

| 你想…… | 去 |
| :-- | :-- |
| **读现在的稿子** | `02-三轴必要性_稿子-v0.4.6.md` |
| 读某一版旧稿 | 看 [`archive/`](archive/)——八个转折点版本（不是全量）；全谱见 [`archive/LINEAGE-CN.md`](archive/LINEAGE-CN.md) |
| 看某一版改了什么 | [`CHANGELOG.md`](CHANGELOG.md) |
| **确认你引的这版和我这版相同** | `PAPER-SHA256.txt`（sha256 ＋ 字节数） |
| 知道我是怎么改的 | `SOP/论文改稿工艺.md`（九道工序，每道五段） |
| 引用 | `CITATION.cff`（版本、日期、许可、作者） |

## 版本与指纹的关系

**一道版本 ＝ 一个 git tag ＋ 一行指纹**：

```
tag v0.4.6         ← 版本号
PAPER-SHA256.txt   ← 该版正文的 sha256 与字节数
```

**判据**：`git checkout v0.4.6` 之后算 sha256，**必须与 `PAPER-SHA256.txt` 一致**。不一致＝你手上那版不是这一版。

```powershell
# 校验工作区文件（Windows）
(Get-FileHash "02-三轴必要性_稿子-v0.4.6.md" -Algorithm SHA256).Hash.ToLower()
```
```bash
# 校验仓库里的 blob（跨平台，最可靠）
git cat-file blob v0.4.6:02-三轴必要性_稿子-v0.4.6.md | sha256sum
```

**一个坑（2026-12-05 踩过）**：**别用 PowerShell 的 `>` 重定向取 blob 再算哈希**——它会改换行/加 BOM，算出来的哈希与记录不符，看着像"文档坏了"，其实是**校验工具坏了**。要重定向就用 `cmd /c "git cat-file blob ... > 文件"`，或者直接用上面的管道版。

## 里面有什么

```
02-三轴必要性_稿子-v0.4.6.md   正文（当前版，英文）
PAPER-SHA256.txt              当前版的指纹
CITATION.cff                  引用元数据（版本／日期／许可／作者）
LICENSE                       CC BY 4.0（适用范围见文件内说明）
CHANGELOG.md                  两个发布版改了什么（英文）
archive/                      八个转折点版本 ＋ 英文索引 ＋ 中文全谱
SOP/                          改稿工艺（九道工序 ＋ 一个子工序；中文）
```

## 一件"有但不公开"的事

**这篇论文曾经过一次外部审计**（审计针对 v0.3.5，结论为 major revision），作者已逐条回应并改到当前版本。

**审计原文不放进本仓库**，理由三条：①那是**别人写的评审文字**，公开需经对方同意；②它审的是旧版，公开会让读者拿旧判词对当前稿；③它属于"路"不属于"结论"——**路径留在工作夹，仓库只留结论与可核材料**。

**所以本仓库里没有 `audit/` 目录，这是有意的**，不是遗漏。

## 两条硬规矩

1. **引用请带版本号与指纹**——只说"这篇论文"等于没说是哪一版；`CITATION.cff` 与 `PAPER-SHA256.txt` 一起给。
2. **正文只在一处改**——改稿回工作夹，改完**一次提交**并**打新 tag**；不再手工导出快照（`revised/` 那套已于 2026-12-05 停用）。

## 2026-12-05 变更：手工快照 → git 版本

原设计里 `revised/` 是"改过的快照"，每次人工导出、每次要同步改 `CITATION.cff` 与指纹——**结果就是 12-05 当天发现 CITATION 停在 v0.3.10.9 而正文已到 v0.4.5**。

**现在改用 git 本身**：提交历史就是快照，`tag` 就是版本号，指纹由构建时计算。**少一处手工，就少一处漂移。**

## 许可与引用

**CC BY 4.0**（[全文](LICENSE) ｜ [人话版](https://creativecommons.org/licenses/by/4.0/deed.zh)）：可转载、改编、商用，**须署名，并标明你改过什么**。

**适用范围**：本仓库内由作者撰写的全部文本——论文稿各版本、改稿工艺、审计与说明文档。

**不在本许可内**：文内引用的第三方文献原文（权利属各自权利人）；两个「无文献论证版」试读稿不在此仓。

**免责**：本材料是研究文档，不构成任何专业建议；作者不对使用后果承担责任。

引用格式见 `CITATION.cff`（一键引用按钮在仓库右侧）。
