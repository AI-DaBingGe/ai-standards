# AI 规范与文档库 (AI Specifications & Guidelines)

这是一个专门存放 AI 规范、提示词（Prompt）指南、AI 编码规范以及 Agent 协同约定的文档仓库。

## 📁 目录结构

- [CLAUDE.md](CLAUDE.md) - 本仓库的 AI 协同开发指南与 Markdown 规范。
- `standards/` - AI 辅助开发规范、代码风格指南。
- `prompts/` - 精选的高质量 Prompt 提示词模版。
- `templates/` - 规范文档模版。

## 🛠️ 快速开始

### 1. 克隆/拉取本仓库
```bash
git clone https://github.com/AI-DaBingGe/ai-standards.git
cd ai-standards
```

### 2. 常用操作
根据 [CLAUDE.md](CLAUDE.md) 的指南，您可以使用以下命令对文档进行校验和格式化：
- **格式化文档**：`npx prettier --write "**/*.md"`
- **校验 Markdown 规范**：`npx markdownlint-cli "**/*.md"`

## ✍️ 编写规范
本仓库所有的 `.md` 文档均需遵循 [CLAUDE.md](CLAUDE.md) 中定义的编写标准，包括文件名命名格式（kebab-case）、中英文混排空格规则以及 Front Matter 元数据定义。
