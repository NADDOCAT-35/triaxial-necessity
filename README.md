---
title: "README · 论文仓库"
type: README
updated: 2026-12-05
note: 仓库说明——版本看 git tag 与 SHA 指纹；本包不再维护手工快照（2026-12-05 改为 git 管版本）
---
# The Triaxial Framework · 论文仓库

> **这是什么**：一篇论文（《The Triaxial Framework: Form, Content, and Narrative as the Structure of Cognition》）的**正文 ＋ 可核材料**。
> **给谁看**：想读稿子的人、想核材料的人、想指出我哪里错了的人。
> **一句话**：**版本看 `git tag`，指纹看 `PAPER-SHA256.txt`——两者一对，就知道你引的是哪一版。**

## 三十秒上手

| 你想…… | 去 |
| :-- | :-- |
| **读现在的稿子** | `02-三轴必要性_稿子-v0.4.5.md` |
| 读某一版旧稿 | `git tag` 列版本 → `git checkout v0.4.5` |
| **确认你引的这版和我这版相同** | `PAPER-SHA256.txt`（sha256 ＋ 字节数） |
| 知道我是怎么改的 | `SOP/论文改稿工艺.md`（九道工序，每道五段） |
| 引用 | `CITATION.cff`（版本、日期、许可、作者） |

## 版本与指纹的关系

**一道版本 ＝ 一个 git tag ＋ 一行指纹**：

```
tag v0.4.5         ← 版本号
PAPER-SHA256.txt   ← 该版正文的 sha256 与字节数
```

**判据**：`git checkout v0.4.5` 之后算 sha256，**必须与 `PAPER-SHA256.txt` 一致**。不一致＝你手上那版不是这一版。

```powershell
# 校验工作区文件（Windows）
(Get-FileHash "02-三轴必要性_稿子-v0.4.5.md" -Algorithm SHA256).Hash.ToLower()
```
```bash
# 校验仓库里的 blob（跨平台，最可靠）
git cat-file blob v0.4.5:02-三轴必要性_稿子-v0.4.5.md | sha256sum
```

**一个坑（2026-12-05 踩过）**：**别用 PowerShell 的 `>` 重定向取 blob 再算哈希**——它会改换行/加 BOM，算出来的哈希与记录不符，看着像"文档坏了"，其实是**校验工具坏了**。要重定向就用 `cmd /c "git cat-file blob ... > 文件"`，或者直接用上面的管道版。

## 里面有什么

```
02-三轴必要性_稿子-v0.4.5.md   正文（当前版）
PAPER-SHA256.txt              当前版的指纹
CITATION.cff                  引用元数据（版本／日期／许可／作者）
LICENSE                       CC BY 4.0（适用范围见文件内说明）
SOP/                          改稿工艺（九道工序）
Cover Letter-草稿.md           投稿信草稿
```

## 两条硬规矩

1. **引用请带版本号与指纹**——只说"这篇论文"等于没说是哪一版；`CITATION.cff` 与 `PAPER-SHA256.txt` 一起给。
2. **正文只在一处改**——改稿回工作夹，改完**一次提交**并**打新 tag**；不再手工导出快照（`revised/` 那套已于 2026-12-05 停用）。

## 2026-12-05 变更：手工快照 → git 版本

原设计里 `revised/` 是"改过的快照"，每次人工导出、每次要同步改 `CITATION.cff` 与指纹——**结果就是 12-05 当天发现 CITATION 停在 v0.3.10.9 而正文已到 v0.4.5**。

**现在改用 git 本身**：提交历史就是快照，`tag` 就是版本号，指纹由构建时计算。**少一处手工，就少一处漂移。**

## 许可与引用

见 `LICENSE` 与 `CITATION.cff`。**CC BY 4.0**：可转载、改编、商用，**须署名**。
