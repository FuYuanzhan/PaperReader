# PaperReader 系统架构

> 纯前端静态应用，双击 `index.html` 即可运行。数据存储在浏览器本地 (IndexedDB)，AI 调用直接从浏览器发起，无需后端服务器。

---

## 一、技术栈

| 层面 | 技术 | 说明 |
|------|------|------|
| **UI 框架** | React 19 + TypeScript | 函数组件 + Hooks |
| **构建** | Vite (一次性构建，产物为单 HTML 文件) | vite-plugin-singlefile 内联所有 JS/CSS |
| **样式** | Tailwind CSS v4 | 原子化 CSS |
| **状态管理** | Zustand | 轻量响应式状态 |
| **数据存储** | IndexedDB (原生 API) | 论文、笔记、标签、对话、消息 |
| **设置存储** | localStorage | API Key、模型配置 |
| **AI 调用** | 浏览器直接 fetch OpenAI 兼容 API | 流式 SSE 聊天 + 非流式翻译/标签建议 |
| **PDF 渲染** | 浏览器原生 iframe (blob URL) | PDF 以 Blob 存 IndexedDB |

---

## 二、系统架构

```
┌──────────────────────────────────────────────────────────────┐
│                    index.html (单文件)                        │
│                                                              │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐   │
│  │ PDF      │ │ Note     │ │ AI Chat  │ │ Translation  │   │
│  │ Reader   │ │ Editor   │ │ Panel    │ │ Panel        │   │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └──────┬───────┘   │
│       │             │             │               │          │
│  ┌────┴─────────────┴─────────────┴───────────────┴──────┐  │
│  │              State Layer (Zustand)                     │  │
│  │  paperStore / noteStore / chatStore / tagStore /       │  │
│  │  settingsStore / layoutStore / selectionStore          │  │
│  └────────┬──────────────────────────────────┬───────────┘  │
│           │                                  │               │
│  ┌────────┴──────────┐              ┌────────┴───────────┐  │
│  │  Storage Service   │              │   AI Service        │  │
│  │  (IndexedDB)       │              │   (Direct fetch)    │  │
│  │                    │              │                     │  │
│  │  papers / notes    │              │  OpenAI-compatible  │  │
│  │  tags / messages   │              │  chat/completions   │  │
│  │  conversations     │              │  (SSE streaming)    │  │
│  └────────────────────┘              └─────────────────────┘  │
│                                                              │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │  浏览器本地存储                                           │ │
│  │  IndexedDB: paperreader DB (7 object stores)              │ │
│  │  localStorage: model_configs (含 API Key)                 │ │
│  └──────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────┘

外部服务（用户自行配置）:
┌─────────────────────────┐
│  OpenAI 兼容 API        │
│  (api.openai.com 等)    │
│  - chat/completions     │
│  - 用户自填 Key/URL     │
└─────────────────────────┘
```

---

## 三、模块划分

```
index.html                         # 自包含单文件，内联所有 JS/CSS
favicon.svg                        # 网站图标
```

**源码模块（构建前）**:

```
src/
├── main.tsx                       # React 入口
├── App.tsx                        # 根组件
├── index.css                      # Tailwind 基础样式
├── components/
│   ├── layout/
│   │   ├── AppShell.tsx           # 整体布局容器（单栏/双栏/三栏切换）
│   │   ├── TabBar.tsx             # 页签切换 (PDF/Notes/Graph)
│   │   └── Sidebar.tsx            # 侧边栏容器
│   ├── pdf/
│   │   ├── PDFReader.tsx          # PDF 阅读器（iframe + blob URL）
│   │   └── PaperList.tsx          # 论文列表 & 导入
│   ├── note/
│   │   └── NoteEditor.tsx         # 笔记编辑器
│   ├── chat/
│   │   └── ChatPanel.tsx          # AI 对话面板（流式 SSE）
│   ├── translation/
│   │   └── TranslationPanel.tsx   # 翻译面板（选中翻译 + 全文翻译）
│   ├── settings/
│   │   └── SettingsDialog.tsx     # 模型配置管理
│   └── graph/
│       └── KnowledgeGraph.tsx      # 知识图谱（节点/边列表展示）
├── stores/
│   ├── paperStore.ts              # 论文状态 & 操作
│   ├── noteStore.ts               # 笔记状态 & 操作
│   ├── chatStore.ts               # 对话 & 消息状态
│   ├── tagStore.ts                # 标签 & 图谱状态
│   ├── settingsStore.ts           # 模型配置状态
│   ├── layoutStore.ts             # 布局模式 & 面板显隐
│   └── selectionStore.ts          # 文本选择状态
├── services/
│   ├── storage.ts                 # IndexedDB 封装（所有 CRUD）
│   └── api.ts                     # 直接 AI API 调用（聊天/翻译/标签建议）
└── types/
    ├── paper.ts                   # Paper, Annotation 类型
    ├── note.ts                    # Note 类型
    ├── chat.ts                    # Conversation, Message 类型
    └── settings.ts                # ModelConfig 类型
```

---

## 四、数据模型 (IndexedDB)

数据库名: `paperreader`，版本: 1

### papers
```
{
  id: string (UUID),
  title: string,
  authors: string | null,
  abstract: string | null,
  file_name: string,
  file_size: number | null,
  page_count: number | null,
  full_text: string | null,
  info_card: string | null,       // JSON: { core_contribution, method_overview, advantages, limitations }
  pdf_data: Blob | null,          // PDF 原始数据
  created_at: string (ISO),
  updated_at: string (ISO)
}
```

### notes
```
{
  id: string (UUID),
  title: string,
  content: string,                // Markdown
  paper_id: string | null,
  created_at: string (ISO),
  updated_at: string (ISO)
}
```

### tags
```
{
  id: string (UUID),
  name: string,
  color: string | null,
  source: string,                 // 'manual' | 'ai_suggested'
  dimension: string | null,       // 'innovation' | 'method' | 'task' | 'dataset'
  description: string | null,
  created_at: string (ISO)
}
```

### paper_tags
```
{
  paper_id: string,
  tag_id: string
}
```

### conversations
```
{
  id: string (UUID),
  title: string | null,
  paper_id: string | null,
  model_name: string,
  created_at: string (ISO),
  updated_at: string (ISO)
}
```

### messages
```
{
  id: string (UUID),
  conversation_id: string,
  role: 'user' | 'assistant' | 'system',
  content: string,
  context_type: 'full_paper' | 'selected_text' | 'none' | null,
  context_ref: string | null,
  token_count: number | null,
  created_at: string (ISO)
}
```

### settings (localStorage)
```
// key: 'paperreader_model_configs'
// value: ModelConfig[]
{
  id: string (UUID),
  name: string,                   // 显示名称，如 "GPT-4o"
  base_url: string,               // 如 "https://api.openai.com/v1"
  api_key: string,                // 明文存储
  model_name: string,             // 如 "gpt-4o"
  is_active: 0 | 1,
  created_at: string (ISO)
}
```

---

## 五、功能流程

### 5.1 PDF 导入与阅读

```
用户点击 "Import PDF" → 文件选择器
  → FileReader 读取为 ArrayBuffer
  → 转为 Blob 存入 IndexedDB papers 表（pdf_data 字段）
  → paperStore 更新列表
  → 用户点击论文 → PDFReader 组件挂载
    → 从 IndexedDB 读取 Blob
    → URL.createObjectURL(blob) 生成 blob: URL
    → iframe src 加载 blob URL
```

### 5.2 AI 对话 (流式)

```
用户在 ChatPanel 输入消息
  → chatStore.sendMessage()
    → 从 localStorage 读取 active model config (base_url, api_key, model_name)
    → 保存用户消息到 IndexedDB
    → 构建 messages 数组 [system prompt, ...history, user message]
    → 直接 fetch {base_url}/chat/completions (stream: true)
    → 通过 ReadableStream 逐 token 读取 SSE 响应
    → 实时更新 UI（追加到 assistant message）
    → stream 结束后保存完整 assistant message 到 IndexedDB
```

### 5.3 翻译

```
选中文本翻译:
  用户选中 PDF 文本 → 点击 Translate
    → api.translateText(text, 'zh')
    → fetch OpenAI API (非流式)
    → 显示翻译结果

全文翻译:
  用户点击 "Full Translate"
    → 从 IndexedDB 读取论文 full_text
    → 按 3000 字符分段
    → 逐段调用 api.translateText()
    → 拼接结果（支持进度回调）
```

### 5.4 AI 标签建议

```
用户在标签管理中触发 "Suggest Tags"
  → tagStore.suggestTags(paperId)
    → 从 IndexedDB 读取论文 title + abstract
    → fetch OpenAI API (response_format: json_object)
    → 解析返回的 JSON 标签数组
    → 展示建议列表，用户可选择采纳或忽略
```

### 5.5 知识图谱

```
KnowledgeGraph 组件挂载
  → tagStore.fetchGraph()
    → 从 IndexedDB 读取所有 papers + tags + paper_tags
    → 客户端计算节点和边
    → 展示节点列表和边列表
    → 支持按维度筛选
```

---

## 六、布局系统

```
1. 单栏模式 (Single)
   ┌─────────────────────────────────┐
   │  [PDF] [Notes] [Graph]          │  ← TabBar
   ├─────────────────────────────────┤
   │       当前活动面板               │
   ├─────────────────────────────────┤
   │  AI Chat / Translation (底部)    │  ← 可折叠
   └─────────────────────────────────┘

2. 双栏模式 (Split)
   ┌────────────────┬────────────────┐
   │    PDF 阅读    │   笔记编辑     │
   ├────────────────┴────────────────┤
   │  AI Chat / Translation (底部)    │
   └─────────────────────────────────┘

3. 三栏模式 (Triple)
   ┌──────────┬──────────┬──────────┐
   │ PDF 阅读 │ 笔记编辑  │ AI 对话  │
   └──────────┴──────────┴──────────┘
```

**状态** (`layoutStore`):
```typescript
{
  mode: 'single' | 'double' | 'triple',
  activeTab: 'pdf' | 'note' | 'graph',
  chatVisible: boolean,
  translationVisible: boolean
}
```

---

## 七、用户使用流程

1. **下载** → 从 GitHub 下载项目文件
2. **打开** → 双击 `index.html`（浏览器打开）
3. **配置** → Settings → 填入 API Base URL + API Key + Model Name → Activate
4. **导入** → Papers → Import PDF → 选择本地 PDF 文件
5. **阅读** → 点击论文 → iframe 渲染 PDF
6. **对话** → 打开 AI Chat → 基于当前论文提问 → 流式回复
7. **翻译** → 选中文本 → Translate → 显示翻译结果
8. **笔记** → Notes Tab → 新建/编辑笔记 → 自动保存到 IndexedDB
9. **标签** → 管理标签 → AI 建议标签 → 知识图谱可视化

---

## 八、安全与隐私

- **API Key**: 存储在浏览器 localStorage，明文保存，不上传任何服务器
- **论文数据**: 存储在浏览器 IndexedDB，完全本地化
- **AI 调用**: 浏览器直接向用户配置的 API 地址发起 HTTPS 请求
- **无服务器依赖**: 项目不含任何后端服务、数据库或云存储

---

## 九、构建与部署

### 构建
```bash
npm install
npm run build
# 产物: dist/index.html (自包含单文件, JS/CSS 全部内联)
```

### 部署
将以下文件放到任意静态托管（GitHub Pages / Vercel / Netlify / 本地双击）:
- `index.html`
- `favicon.svg`
```

---

## 十、已知限制

1. **大 PDF 文件**: IndexedDB 存储 Blob 受浏览器配额限制（通常几百 MB），大文件建议限制大小
2. **全文翻译**: 长论文分段翻译耗时较长，依赖网络和 API 速率
3. **跨域**: 部分自部署的 OpenAI 兼容 API 可能缺少 CORS 头，需要服务端配置
4. **浏览器兼容**: 需要支持 IndexedDB 和 ES Module 的现代浏览器（Chrome/Firefox/Edge/Safari 最新版）
5. **信息卡片生成**: 当前版本未实现本地 AI 信息卡片生成（需额外开发提示词调用）
6. **PDF 批注**: 批注存储在本页面的内存中（Zustand state），刷新后丢失（可扩展至 IndexedDB）
7. **无全文搜索**: 论文全文文本提取需要 PDF.js 支持，当前版本未集成
