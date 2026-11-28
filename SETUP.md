# 本地开发环境

项目有 SQLite 和 MySQL 两个后端入口。首次运行建议先使用 SQLite，避免额外配置数据库服务。

## 安装

旧版项目以 Node.js 18 为基准。使用兼容的 Node.js 和 npm 版本，进入仓库根目录：

```bash
npm run install:all
cp backend/.env.example backend/.env
```

Windows PowerShell 下使用 `Copy-Item backend/.env.example backend/.env`。已有配置不要覆盖。

环境变量以 [backend/.env.example](backend/.env.example) 为准。默认 PORT=5000、FRONTEND_URL=http://localhost:5173。需要 AI 生成时填入 DeepSeek key；不要提交真实凭据。

## SQLite

分别在两个终端执行：

```bash
npm run dev:backend:sqlite
npm run dev:frontend
```

前端 http://localhost:5173，后端 http://localhost:5000/api/health。Vite 通过 /api 代理访问后端；修改后端端口时应同步调整 frontend/vite.config.ts。

## MySQL

安装并启动 MySQL 后，在 backend/.env 中配置 DB_HOST、DB_PORT、DB_USER、DB_PASSWORD 和 DB_NAME。数据库初始化脚本见 backend/src/database/init.sql，项目还提供：

```bash
npm --prefix backend run init-db
npm run dev:backend
```

另开终端启动前端。连接失败时先检查 MySQL 服务、用户权限和数据库配置。

## n8n

需要工作流时执行 `npm run n8n`，打开 http://localhost:5678，按提示配置账户。将地址和 API key 写入 backend/.env，工作流导入参考 [IMPORT-WORKFLOWS.md](IMPORT-WORKFLOWS.md)。

`npm run start:sqlite` 和 `npm run start:with-n8n` 分别同时启动 SQLite / MySQL 入口、前端和 n8n。

## 检查

```bash
curl http://localhost:5000/api/health
curl http://localhost:5000/api/ai/health
npm run test:ai
npm run build
```

AI 检查依赖网络和有效凭据。前端构建产物与后端生产入口需单独验证，当前没有可直接照搬的生产部署流程。
