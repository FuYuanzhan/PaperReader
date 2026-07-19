# PaperReader

> 面向研究者的 AI 辅助论文阅读工具 —— 纯前端，双击即用。

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## ✨ 功能

- **📄 PDF 阅读** — 导入本地 PDF，浏览器内直接阅读
- **🤖 AI 对话** — 基于论文全文或选中段落与 AI 深度讨论。支持流式响应，实时逐字输出
- **🌐 翻译** — 选中文本即时翻译，支持全文逐段翻译
- **📝 笔记** — Markdown 笔记编辑器，可关联论文
- **🏷️ 标签系统** — 手动标签 + AI 智能标签建议，多维度分类
- **🕸️ 知识图谱** — 论文-标签关联网络可视化
- **🎨 灵活布局** — 单栏 / 双栏 / 三栏自由切换

## 🚀 快速开始

### 1. 下载

```bash
git clone https://github.com/fyuanz/PaperReader.git
```

或者直接 [下载 ZIP](https://github.com/fyuanz/PaperReader/archive/refs/heads/main.zip)。

### 2. 打开

**双击 `index.html`**，在浏览器中打开即可。

> 需要现代浏览器（Chrome / Firefox / Edge / Safari 最新版）。

### 3. 配置 AI

1. 点击右上角 **Settings**
2. 添加模型配置：

| 字段 | 说明 | 示例 |
|------|------|------|
| Display Name | 自定义名称 | `GPT-4o` |
| Base URL | API 地址 | `https://api.openai.com/v1` |
| API Key | 你的 API Key | `sk-...` |
| Model Name | 模型标识 | `gpt-4o` |

3. 点击 **Activate** 激活

支持的 API 包括 OpenAI、DeepSeek、通义千问 等所有兼容 OpenAI Chat Completions 格式的服务。

### 4. 开始使用

1. **Papers** → Import PDF 导入论文
2. 点击论文 → 开始阅读
3. 打开 **AI Chat** → 基于论文提问
4. 选中文本 → **Translate** 翻译

## 🏗️ 技术架构

```
纯前端静态应用，无需服务器
├── React 19 + TypeScript      UI 框架
├── Tailwind CSS v4            样式
├── Zustand                    状态管理
├── IndexedDB                  本地数据存储 (论文/笔记/标签/对话)
├── localStorage               设置存储 (API Key)
└── 浏览器直接调用 OpenAI API   AI 对话/翻译/标签建议
```

详细架构见 [ARCHITECTURE.md](ARCHITECTURE.md)。

## 📦 项目结构

```
PaperReader/
├── index.html          # 自包含单文件应用 (JS/CSS 全部内联)
├── favicon.svg         # 网站图标
├── README.md           # 本文件
├── ARCHITECTURE.md     # 系统架构文档
└── requirment.txt      # 原始需求文档
```

## 🔒 隐私与安全

- **API Key** 存储在浏览器 `localStorage`，不上传任何服务器
- **论文数据** 存储在浏览器 `IndexedDB`，完全本地化
- **AI 调用** 浏览器直接向用户配置的 API 地址发起请求
- **零依赖后端** — 无服务器、无数据库、无数据收集

## ⚠️ 已知限制

- 论文数据存储在浏览器中，清除浏览器数据会丢失（建议定期导出笔记）
- 大 PDF 文件受浏览器 IndexedDB 配额限制
- 部分自部署 API 可能需配置 CORS 头
- 全文文本提取功能待完善（当前 PDF 为图片渲染，文本提取需额外处理）

## 🛠️ 开发

本项目为构建产物。如需修改源码，请查看 [frontend 分支](https://github.com/fyuanz/PaperReader)（如有）。

```bash
# 开发环境
npm install
npm run dev

# 构建
npm run build
# → dist/index.html (自包含单文件)
```

## 📄 License

MIT © [fyuanz](https://github.com/fyuanz)
