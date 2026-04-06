---
name: literature-processor
description: 处理 literature/pdfs/ 中的 PDF 文献并生成结构化文献笔记。Use when users ask to process papers, read PDF literature, generate or update literature notes in literature/notes/, extract key findings, or add related-paper links.
---

# 文献处理工作流

## 工作流程
### 1. 检查新文献
扫描 `literature/pdfs/` 目录，找出所有 PDF 文件。
对比 `literature/notes/` 目录，定位还没有对应笔记的 PDF。

### 2. 读取 PDF 全文
逐篇读取 PDF 完整内容，不要只读摘要。

### 3. 检查已有笔记骨架
检查 `literature/notes/` 中是否已有该文献的笔记文件（可能由 Obsidian Zotero Integration 生成）。

- 如果已有：在现有文件基础上补全内容，保留 YAML 元数据头不变。
- 如果没有：参考 `_templates/论文笔记模板.md` 的格式新建笔记。

### 4. 填写标签
根据论文内容填写 YAML 头中的标签字段：

- `tags`：文献类型。

### 5. 提取内容
按模板各章节填写：

- 核心问题：这篇论文试图解决什么问题。
- 主要方法：具体用了什么方法、训练流程、关键改进、评测框架等。
- 实验结果：benchmark 上的关键结果，并附 baseline 对比。
- 方法局限性：作者回避的问题、未做的对照、数据不充分之处。
- 与我研究的关联：与 `research_vault` 中已有文献的关系，哪些思路可借鉴。
- 下一步实验建议：基于此文献可尝试的实验。
- 我的想法/问题：留空，供用户补充。

### 6. 添加相关文献链接
扫描 `literature/notes/` 中已有笔记，找出与当前论文在材料体系、方法或结论上有关联的文献。
在“相关文献”章节用 `[会议-中文标题]` 形式添加双向链接，并给出简要关联说明。

### 7. 引用格式规范
在笔记正文中提到其他文献时，使用 `[@citekey]`（Pandoc 引用语法）。

### 8. 保存
将笔记保存到 `literature/notes/[会议名-中文标题].md`。
会议名优先从 PDF 文件名或笔记骨架 YAML 的 `journal` 字段获取，中文标题从 YAML 的 `title` 字段获取。

## 约束
- 不编造数据，论文中没有的数据不要补。
- 如果 PDF 无法正常读取（扫描版/图片版），明确告知用户。
