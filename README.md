# 🔍 MindSeek

> **The Skill-Powered AI Search Engine**  
> Choose Your Skill, Master Your Search

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![GitHub Stars](https://img.shields.io/github/stars/mindseek/mindseek)](https://github.com/mindseek/mindseek/stargazers)
[![Docker](https://img.shields.io/badge/docker-ready-blue.svg)](https://www.docker.com/)

[English](README.md) | [中文](README_CN.md)

> 📦 **快速部署**：GitHub Pages 免费托管静态官网，或 Docker 一键启动完整版 —— 详见 [**DEPLOY.md**](DEPLOY.md)

---

## 🌟 What is MindSeek?

MindSeek is an **open-source AI search engine** that revolutionizes how you search by introducing a **Skill System** and **Intelligent Prompt Engineering**.

Unlike traditional search engines that give you a list of links, or generic AI search that provides text summaries, MindSeek allows you to:

- 🎯 **Choose specialized Skills** for different search scenarios
- 💡 **Use intelligent prompt templates** to get better results
- 🔧 **Extend with custom Skills** via our plugin system
- 🤖 **Deploy locally** for privacy and control

---

## ✨ Core Features

### 🎭 Skill System
Switch between specialized search modes for different needs:

| Skill | Best For | Data Sources |
|-------|----------|--------------|
| 🔍 **General** | Everyday questions | Web, News, Wikipedia |
| 💻 **Code** | Programming help | GitHub, StackOverflow, Docs |
| 📚 **Academic** | Research & papers | arXiv, Google Scholar, PubMed |
| ⚖️ **Legal** | Law & regulations | Legal databases, Case law |
| 🛒 **Shopping** | Product research | E-commerce sites, Reviews |
| 🏥 **Medical** | Health information | Medical journals, WebMD |
| ✈️ **Travel** | Trip planning | Booking sites, Travel guides |
| 💼 **Business** | Market research | Financial data, Reports |

### 🧠 Intelligent Prompt Engine
- **Auto-optimization**: Transform simple queries into powerful prompts
- **Template library**: 100+ pre-built templates for common tasks
- **Smart suggestions**: AI recommends the best way to ask
- **History learning**: Learns from your search patterns

### 🔒 Privacy First
- **Local deployment** with Docker
- **Self-hosted LLM** support (Ollama, LocalAI)
- **No data tracking** or profiling
- **Open source** - audit the code yourself

### 🚀 Multi-Model Support
- OpenAI GPT-4 / GPT-3.5
- Anthropic Claude
- Google Gemini
- Local models (via Ollama)
- Chinese models (文心一言, 通义千问, etc.)

---

## 🚀 Quick Start

> 完整的三种部署方式（GitHub Pages / Docker / 本地）见 [**DEPLOY.md**](DEPLOY.md)，以下是快速上手。

### Option 1: GitHub Pages（免费静态官网）

仓库根目录的 `index.html` 是纯静态官网，上传 GitHub 后：

1. 仓库 **Settings → Pages**
2. Source 选择 `Deploy from a branch` → `main` → `/ (root)`
3. 等待 1-2 分钟，访问 `https://<用户名>.github.io/<仓库名>/`

### Option 2: Docker（完整版：前端 + 后端 + 数据库 + 搜索）

```bash
git clone https://github.com/<your-username>/MindSeek.git
cd MindSeek

cp .env.example .env        # 填入你的 LLM API Key
docker-compose up -d --build

# 访问 http://localhost:3000 （前端）
# 访问 http://localhost:8000/docs （API 文档）
```

### Option 3: Manual Installation

```bash
# 启动后端（FastAPI）
cd apps/api
pip install -r requirements.txt
uvicorn main:app --reload --port 8000

# 前端：打开官网（纯静态单文件）
start index.html            # 或直接在浏览器打开 index.html
```

---

## 📁 Project Structure

```
mindseek/
├── 📁 apps/
│   ├── web/                 # Next.js frontend
│   └── api/                 # FastAPI backend
├── 📁 packages/
│   ├── core/                # Core search logic
│   ├── skills/              # Skill plugins
│   │   ├── general/
│   │   ├── code/
│   │   ├── academic/
│   │   └── ...
│   └── prompts/             # Prompt engine
├── 📁 docker/               # Docker configurations
├── 📁 docs/                 # Documentation
└── 📁 examples/             # Usage examples
```

---

## 🛠️ Development

### Prerequisites
- Node.js 18+
- Python 3.10+
- Docker (optional)

### Setup Development Environment

```bash
# Install dependencies
npm run install:all

# Run in development mode
npm run dev

# Run tests
npm run test

# Build for production
npm run build
```

---

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md) for details.

### Ways to Contribute
- 🐛 Report bugs
- 💡 Suggest features
- 📝 Improve documentation
- 🔧 Submit pull requests
- 🎨 Design new Skills

---

## 📜 Roadmap

### Phase 1: MVP (Current)
- [x] Basic search with web sources
- [x] 3 core Skills (General, Code, Academic)
- [x] Docker deployment
- [x] Multi-model support

### Phase 2: Enhanced (Q2 2025)
- [ ] Skill marketplace
- [ ] User accounts & history
- [ ] Browser extension
- [ ] Mobile app

### Phase 3: Ecosystem (Q3 2025)
- [ ] Third-party Skill SDK
- [ ] Enterprise features
- [ ] API for developers
- [ ] Plugin system

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- Inspired by [Perplexity](https://www.perplexity.ai/), [Devv](https://devv.ai/), and [Perplexica](https://github.com/ItzCrazyKns/Perplexica)
- Built with [Next.js](https://nextjs.org/), [FastAPI](https://fastapi.tiangolo.com/), and [LangChain](https://langchain.com/)
- Powered by open-source LLMs and search technologies

---

## 💬 Community

- 💬 [Discord](https://discord.gg/mindseek)
- 🐦 [Twitter/X](https://twitter.com/mindseek)
- 📧 [Email](mailto:hello@mindseek.ai)

---

<p align="center">
  <strong>Star ⭐ us on GitHub if you find MindSeek helpful!</strong>
</p>

<p align="center">
  Made with ❤️ by the MindSeek team and contributors
</p>
