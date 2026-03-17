# 🔬 Awesome Research Skills

> A curated collection of AI-powered academic research tools, skills, and workflows — for Claude Code, OpenClaw, and other AI agents.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

## 📖 Overview

This repo aggregates the best open-source AI tools for academic research workflows: literature discovery, paper reading, citation management, thesis formatting, automated experiments, and more.

All tools are compatible with **Claude Code**, **OpenClaw**, or both. Skills with a `SKILL.md` can be dropped directly into your agent's skills directory.

---

## 🗂 Categories

- [📚 Literature Discovery & Search](#-literature-discovery--search)
- [📄 Paper Reading & Analysis](#-paper-reading--analysis)
- [🗃 Reference Management](#-reference-management)
- [✍️ Writing & Formatting](#️-writing--formatting)
- [🤖 Automated Research Agents](#-automated-research-agents)
- [🧰 Skill Collections](#-skill-collections)
- [🔭 Research Radar & Tracking](#-research-radar--tracking)

---

## 📚 Literature Discovery & Search

| Repo | Description | Platform |
|------|-------------|----------|
| [hxcm-cre/scholar-agent](https://github.com/hxcm-cre/scholar-agent) | 全自动文献调研：同步搜索 arXiv、Google Scholar、本地 Zotero，自动过滤、抠取论文数据生成对比表格 | Claude Code / OpenClaw |
| [takashiishida/arxiv-to-prompt](https://github.com/takashiishida/arxiv-to-prompt) | 将 arXiv 论文转换为单一 LaTeX 源，作为 LLM prompt 直接使用。破万下载。 | CLI / Any LLM |
| [kenchikuliu/autoresearch](https://github.com/kenchikuliu/autoresearch) | AI agents 在单 GPU 上自动跑 nanochat 训练实验的全自动科研 agent | Python Agent |

## 📄 Paper Reading & Analysis

| Repo | Description | Platform |
|------|-------------|----------|
| [Ayanami0730/paper-read-skill](https://github.com/Ayanami0730/paper-read-skill) | 深度论文阅读：自动路由到基准/方法论/综述分析框架，告别浅层阅读 | Claude Code / OpenClaw |
| [PleasePrompto/notebooklm-skill](https://github.com/PleasePrompto/notebooklm-skill) | 让 Claude Code 直接调用 Google NotebookLM，实现文档溯源问答 | Claude Code |

## 🗃 Reference Management

| Repo | Description | Platform |
|------|-------------|----------|
| [Hilo-Hilo/zotero-openclaw-skill](https://github.com/Hilo-Hilo/zotero-openclaw-skill) | OpenClaw 接入 Zotero，读写本地文献库 | OpenClaw |
| [K-Dense-AI/claude-scientific-writer](https://github.com/K-Dense-AI/claude-scientific-writer) | 科学写作工具，配合 Zotero MCP 管理文献引用 | Claude Code |

## ✍️ Writing & Formatting

| Repo | Description | Platform |
|------|-------------|----------|
| [quzhiii/thesis-skills](https://github.com/quzhiii/thesis-skills) | 论文格式检查与自动修复：参考文献、语言格式、图表、结构。支持 Word→LaTeX 迁移，内置清华模板 | Claude Code / OpenClaw |

## 🤖 Automated Research Agents

| Repo | Description | Platform |
|------|-------------|----------|
| [ymx10086/ResearchClaw](https://github.com/ymx10086/ResearchClaw) | 博士生 AI 研究助手：文献综述/笔记/实验追踪/论文写作全流程，本地或云端运行 | OpenClaw |
| [kenchikuliu/autoresearch](https://github.com/kenchikuliu/autoresearch) | Karpathy 出品：AI agent 全自动在单 GPU 上运行 LLM 训练实验。修改 `train.py` → 跑 5 分钟 → 检查 `val_bpb` → 保留/丢弃，循环过夜。人工只需编写 `program.md` 研究指令。 | Claude ​Code / Python |

## 🧰 Skill Collections

| Repo | Description | Stars |
|------|-------------|-------|
| [Orchestra-Research/AI-Research-SKILLs](https://github.com/Orchestra-Research/AI-Research-SKILLs) | 综合 AI 科研技能库，82+ skills，支持 Claude Code / Codex / Gemini | ⭐ 5k+ |
| [wentorai/research-plugins](https://github.com/wentorai/research-plugins) | 350+ 学术研究 skills、MCP configs 和插件，支持自动更新 | ⭐ 140+ |

## 🔭 Research Radar & Tracking

| Repo | Description | Platform |
|------|-------------|----------|
| [shenhao-stu/openclaw-academic-radar](https://github.com/shenhao-stu/openclaw-academic-radar) | 每日自动追踪 AI 论文，深度阅读 + OCR + 多模型，部署到 GitHub Pages | OpenClaw |

---

## 🚀 Quick Start

### Install a Claude Code skill
```bash
cd ~/.claude/skills
git clone https://github.com/OWNER/REPO.git
```

### Install a OpenClaw skill
```bash
cd ~/.openclaw/workspace/skills   # or your project skills dir
git clone https://github.com/OWNER/REPO.git
```

### Install arxiv-to-prompt (CLI)
```bash
pip install arxiv-to-prompt[tokens]
arxiv-to-prompt 2310.06825   # arXiv ID
```

---

## 🤝 Contributing

Found a great research tool/skill? Open a PR! Format:

```markdown
| [owner/repo](https://github.com/owner/repo) | One-line description | Platform |
```

---

## 📌 Related

- [awesome-claude-prompts](https://github.com/langgptai/awesome-claude-prompts)
- [Orchestra-Research/AI-Research-SKILLs](https://github.com/Orchestra-Research/AI-Research-SKILLs)

---

*Maintained by [@kenchikuliu](https://github.com/kenchikuliu) · Last updated: 2026-03-17*
