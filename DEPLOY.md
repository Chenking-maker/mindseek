# MindSeek 部署指南

本指南覆盖三种部署方式：**GitHub Pages（免费静态网站）**、**Docker 本地一键部署（完整版）**、**本地开发模式**。

---

## 一、GitHub Pages 部署（推荐，免费直接访问）

MindSeek 的官网是一个纯静态网站（仓库根目录的 `index.html`），可以直接用 GitHub Pages 托管，无需任何服务器费用。

### 1. 上传到 GitHub

```bash
# 在本地初始化并推送到 GitHub
cd MindSeek
git init
git add .
git commit -m "feat: MindSeek AI search engine"
git branch -M main
git remote add origin https://github.com/<你的用户名>/MindSeek.git
git push -u origin main
```

### 2. 启用 GitHub Pages

1. 打开仓库页面 → **Settings**（设置）
2. 左侧找到 **Pages**（页面）
3. **Build and deployment**（构建和部署）→ **Source** 选择 `Deploy from a branch`
4. **Branch** 选择 `main`，目录选择 `/ (root)`，点击 **Save**
5. 等待 1-2 分钟部署完成，页面会显示你的访问地址

### 3. 访问地址

```
https://<你的用户名>.github.io/<仓库名>/
```

例如用户名为 `chenking`、仓库名为 `MindSeek`，则地址为：

```
https://chenking.github.io/MindSeek/
```

> 提示：如果不想地址带仓库名后缀，可以新建一个名为 `<用户名>.github.io` 的仓库放这些文件，地址就会变成 `https://<用户名>.github.io`。

---

## 二、Docker 一键部署（完整版：前端 + 后端 + 数据库 + 搜索）

GitHub Pages 是纯静态托管，无法调用后端 AI 能力。需要完整功能（真实搜索 + LLM 深度总结 + 数据持久化）时，用 Docker 在本地或自己的服务器上部署。

### 1. 准备

安装 [Docker](https://www.docker.com/products/docker-desktop/) 与 [Docker Compose](https://docs.docker.com/compose/install/)（Docker Desktop 自带）。

### 2. 配置环境变量

```bash
cp .env.example .env
```

编辑 `.env`，填入你的 LLM API Key（如 `OPENAI_API_KEY=sk-xxx`）。没有 Key 也可以启动，只是 AI 深度总结功能会降级为纯搜索。

### 3. 一键启动

```bash
cd MindSeek
docker-compose up -d --build
```

### 4. 访问

| 服务 | 地址 |
|------|------|
| 前端网站 | http://localhost:3000 |
| API 文档 | http://localhost:8000/docs |
| SearXNG 搜索 | http://localhost:8080 |

### 5. 停止

```bash
docker-compose down
```

---

## 三、本地开发模式（无 Docker）

### 后端（FastAPI）

```bash
cd apps/api
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

### 前端

`index.html` 是纯静态单文件，直接用浏览器打开即可：

```bash
start index.html        # Windows
open index.html         # macOS
```

---

## 四、项目结构

```
MindSeek/
├── index.html              # GitHub Pages 静态网站（官网入口）
├── apps/
│   ├── api/                # FastAPI 后端（含 Dockerfile）
│   └── web/                # 前端静态站（含 Dockerfile，Nginx 托管）
├── docker/
│   ├── docker-compose.yml  # 一键编排
│   └── searxng/            # 搜索后端配置
├── packages/
│   ├── prompts/            # 智能提示词引擎
│   ├── skills/             # 技能系统
│   └── core/               # 核心逻辑
├── tests/                  # 单元测试（pytest）
└── .env.example            # 环境变量示例
```

## 五、常见问题

- **GitHub Pages 打开是空白？** 确认 Settings → Pages 的 Source 选择了 `Deploy from a branch` + `main` + `/ (root)`，然后强制刷新浏览器。
- **页面搜索无结果？** GitHub Pages 版通过浏览器直接调用 Wikipedia 开放 API；若网络无法访问该 API 会显示提示，改用 Docker 完整版可接入 SearXNG 聚合搜索。
- **Docker 构建很慢？** 首次构建需拉取镜像与安装依赖，属正常现象，之后有缓存会快很多。
