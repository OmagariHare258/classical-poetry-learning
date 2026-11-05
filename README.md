# Hi，Chinese — 古诗文智能学习平台

一个面向古诗文学习的交互式 Web 应用：把诗文拆成填空练习，配合 AI 提示和情境图片，帮助学生从"作者怎么想"的角度理解作品。

项目采用 React + TypeScript 前端、Express + SQLite 后端，AI 部分接 DeepSeek，n8n 负责工作流。代码以个人学习和教学实验为主，不是成熟商业产品，使用前请先看下面的限制。

---

## 适合什么场景

- 想演示"AI + 古诗文"的互动学习流程；
- 想基于现成的前后端骨架继续改；
- 需要离线/本地跑一个轻量的学习工具。

不适合直接当线上产品：缺少用户体系、权限、审计和压力测试。

---

## 主要功能

- **填空式学习**：每步聚焦一个字词，配合候选字和干扰项。
- **情境提示**：DeepSeek 生成引导性提示和解释。
- **配图**：为诗文生成或选择古风背景图，作为视觉锚点。
- **学习路径**：按难度、朝代、标签组织诗词，n8n 负责任务编排。
- **API**：诗词查询、AI 内容生成、n8n 状态与重连。

---

## 技术栈

| 部分 | 技术 |
|---|---|
| 前端 | React、TypeScript、Tailwind CSS |
| 后端 | Node.js、Express |
| 数据库 | SQLite（推荐）或 MySQL |
| AI | DeepSeek API（主），百度/阿里备选 |
| 工作流 | n8n（可选） |

---

## 快速开始

### 环境

- Node.js 18+
- npm 8+
- Windows / macOS / Linux

### 1. 安装依赖

```bash
npm run install:all
```

### 2. 配置环境变量

```bash
cp backend/.env.example backend/.env
```

至少需要填：

```env
DEEPSEEK_API_KEY=your_key_here
# 可选
N8N_BASE_URL=http://localhost:5678
N8N_API_KEY=your_n8n_key
```

> `.env` 只放本机，不要提交到仓库。仓库已经把它加入 `.gitignore`。

### 3. 启动（SQLite，推荐）

```bash
npm run start:sqlite
```

默认地址：

- 前端：<http://localhost:3002>
- 后端：<http://localhost:5000>
- API 健康检查：<http://localhost:5000/api/health>

### 其他启动方式

```bash
# 前端 / 后端 / n8n 分开启动
npm run dev:frontend
npm run dev:backend
npm run n8n

# MySQL 版本（需先看 MYSQL_SETUP.md）
npm run start:with-n8n
```

---

## 目录结构

```
backend/           Express API、数据库与 AI 调用
frontend/          React 前端
data/              SQLite 数据文件（本地生成）
docs / *.md        安装、功能、导入流程说明
scripts/           数据导入与辅助脚本
```

主要文档：

- `SETUP.md`：基础安装
- `MYSQL_SETUP.md`：MySQL 配置
- `ENHANCED_FEATURES.md`：功能说明
- `IMPORT-WORKFLOWS.md`：诗文导入流程

---

## API 摘要

```text
GET  /api/health                健康检查
GET  /api/poems                 诗词列表/搜索
GET  /api/ai/health             AI 服务状态
POST /api/ai/generate-text      生成文本
POST /api/ai/generate-poetry-content  生成学习内容
GET  /api/n8n/status            n8n 状态
POST /api/n8n/reconnect         重连 n8n
```

---

## 已知限制

- 用户/权限体系还没做，空库启动时只有少量示例诗词。
- n8n 相关功能依赖本地 n8n 服务，没装也能用基础学习流程，但工作流会不可用。
- AI 生成内容需要联网和有效 key；失败时会走备选服务或直接报错。
- 前后端端口和路径按本机默认写，部署到其他环境需要改配置。
- 项目以演示为主，没有做并发和性能优化。

---

## 安全提醒

- 不要把 `backend/.env`、API key、数据库密码提交到仓库。
- 以前提交过的 key 即使删除文件，历史里仍可能保留，建议到服务商后台**吊销并重新生成**。
- 生产部署时把 `NODE_ENV` 设为 `production`，并限制 CORS 与上传目录。

---

## 许可

MIT License。
