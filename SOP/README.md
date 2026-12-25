---
repo: "triaxial-necessity"
language: "zh"
updated: 2026-12-25
---
# SOP/ · 工艺文件（发布副本）

> **English**: three files — `论文改稿工艺.md` (the workflow itself), `README.md` (this file: what is here, and why
> it is a copy), `SHA256.txt` (hash of the workflow file).
> **The workflow is not the paper**: it records how the text was revised, not what the text argues.
> **In short**: this folder holds the revision workflow that produced the manuscript — in Chinese, because it is the
> author's working language. Referenced internals (`台账`, `建议档`, team-private records) live in the author's private
> vault and are not included here. For what changed between manuscript versions, read [`../manuscript/CHANGELOG.md`](../manuscript/CHANGELOG.md).

> **这是什么**：一篇长论文从草稿到可放行，中间必过的九道工序 ＋ 一个子工序。
>
> **给谁看**：想给长稿改稿的人；以及想知道"他凭什么这么改"的人。
>
> **一句话**：**本目录是发布副本——指纹在 `SHA256.txt`，用它确认你读的是哪一版。**

## 正本与副本

| | 位置 |
| :-- | :-- |
| **正本** | 作者的私有知识库（不随本仓发布） |
| **本目录** | 发布副本；改动不会进入正本 |

**读者只需要知道两件事**：眼前这份是**副本**（不是唯一正本）；它的**指纹**在同目录 `SHA256.txt`，用它确认你读的是哪一版。

## 这份副本对应哪一版

见同目录 `SHA256.txt`：`sha256` 前 12 位 + 字节数。

**引用时请带上这个指纹**——否则半年后没人知道你看的是哪一版。

## 里面有什么（九道工序 ＋ 一个子工序，每道五段）

**为什么是“九道 ＋ 一个子工序”**：工序 5.6（标题与附录体例）是后来补进去的，插在 5 与 6 之间，**没有重编号**——重编号会让历次记录里的“工序 6”指两件事。所以**总数是十个小节，编号仍是九个**。

```
工序 1 建基准稿        触发 → 动作 → 产出 → 验收 → 返工条件
工序 2 收建议          四件套：位置、原句、为什么错、替换文本
工序 3 落改            先点名已落的条目，再做整段替换
工序 4 改后自检        归零词条 0 命中、锚点各 1（中文要改口径，见下）
工序 5 术语与自定义词   一处定义、全篇一致
工序 5.6 标题与附录体例  层级不超过三级、副题用冒号、单附录不编号（后插入的子工序）
工序 6 引用与页码      逐处核；六条降低"审稿人怀疑"的纪律
工序 7 降重            降重会降断论证——怎么发现
工序 8 台账            改稿与记账同一轮
工序 9 放行            清单写成带数值的期望；什么算让步接收
```

## 两处已知的适用边界（别照抄）

**① 工序 3、4 的"唯一命中"口径绑在英文上。**
中文没有词边界，同一句合法地出现多次（引用块＋后文复述），"命中必须为 1"会稳定误伤。**中文长稿要把口径改成"改动点 1，全文命中＝预先登记的 N"。**

**② 工序 7（降重）不适用于以"与原文逐字重合"为证据的文体。**
比如一篇以引用块为证据的对话实录——**降重等于毁证据**。

## 引用

```
论文改稿工艺（v2026-12-01），知识库 SOP，sha256 7bac5d8a4665c6374c33ada49b590ff11c8b0eabd26efa85877f49bee28a7f1b…
```
