# CLAUDE.md - AI 规范文档库开发指南

本文档包含了本仓库（AI 规范与文档库）的常用命令和 Markdown 编写规范，以便 AI 助手和人类开发者协同工作。

## 常用命令

### 格式化与校验
- **校验 Markdown 格式**：`npx markdownlint-cli "**/*.md"`
- **自动格式化文档**：`npx prettier --write "**/*.md"`
- **检查死链**：`npx markdown-link-check <filename.md>`

### 本地预览 (可选，如使用 VitePress/Docsify 等)
- **安装依赖**：`npm install`
- **运行本地预览**：`npm run dev`

---

## Markdown 规范与写作标准

### 1. 文件命名与结构
- **文件名**：统一使用小写字母和连字符（kebab-case），例如：`prompt-engineering-guide.md`，不要使用空格或中文字符作为文件名。
- **目录结构**：
  - `/prompts/`：存放各类 Prompt 提示词模板。
  - `/standards/`：存放开发、设计、测试等 AI 规范文档。
  - `/templates/`：存放各种 Markdown 模板。
- **标题级别**：每个文档必须且仅能包含一个一级标题（`# Title`），后续子标题按顺序使用 `##`、`###`，不可越级。

### 2. 格式与排版
- **换行与段落**：段落之间空一行。行尾不要留有无意义的空格。
- **中英文混排**：中文与英文单词、数字之间应留有一个空格（例如：使用 Claude 3.5 Sonnet 模型进行测试）。
- **代码块**：所有代码块必须指定语言标识符（如 ````markdown`，````json`，````javascript`），不得使用无类型的代码块。
- **列表**：无序列表使用 `-`，有序列表使用 `1.`。列表项与符号间保留一个空格。

### 3. 元数据 (Front Matter)
每个规范文档的顶部应包含 YAML 格式的元数据，示例如下：
```yaml
---
title: 文档标题
category: 分类 (如 Prompts / Standards)
author: 作者
date: 2026-05-31
status: draft / active / deprecated
---
```

### 4. 链接与引用
- 内部文件引用一律使用相对路径，例如：`[代码规范](standards/coding-standards.md)`。
- 链接文本应具有描述性，禁止使用“点击这里”或“链接”等无意义词汇。
