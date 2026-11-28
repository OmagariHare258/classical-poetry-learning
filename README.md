# Hi，Chinese

古诗文学习的 Web 实验项目。把诗词拆成逐字填空练习，尝试用 DeepSeek 生成提示和解释，并通过 n8n 编排学习流程。

前端使用 React、TypeScript 和 Vite，后端为 Express，保留 SQLite 和 MySQL 两种入口。项目主要用于学习和演示，未完成用户权限体系及生产环境验证。

## 本地运行

需要 Node.js 和 npm（旧版安装说明以 Node.js 18 为基准）。

```bash
npm run install:all
cp backend/.env.example backend/.env
```

Windows PowerShell 下用 `Copy-Item backend/.env.example backend/.env` 替代复制命令。编辑 `backend/.env`，填入 DeepSeek 的 API key；使用 n8n 时另外配置它的地址和 key。

SQLite 入口可以分开启动，便于观察两端日志：

```bash
npm run dev:backend:sqlite
```

另开终端：

```bash
npm run dev:frontend
```

Vite 配置的前端端口为 5173，后端默认 5000，`/api` 由 Vite 转发。后端环境模板中的 `FRONTEND_URL` 和 `CORS_ORIGIN` 如需直连，请与实际前端地址保持一致。

- 前端：http://localhost:5173
- 后端检查：http://localhost:5000/api/health
- n8n（另行启动）：http://localhost:5678

需要同时启动三项服务时，使用 `npm run start:sqlite`。MySQL 入口为 `npm run dev:backend`，相关配置参考 [SETUP.md](SETUP.md)。

## 代码位置

| 路径 | 内容 |
| --- | --- |
| `frontend/` | 学习界面和交互 |
| `backend/src/` | API、数据库、AI 服务 |
| `n8n-workflows/` | 工作流定义 |
| `scripts/` | 导入和启动辅助脚本 |

其他资料：[功能笔记](ENHANCED_FEATURES.md)、[工作流导入](IMPORT-WORKFLOWS.md)。

部分安装文档来自早期版本，端口和启动入口以当前代码与 package.json 为准。没有有效 API key 时不能依赖 AI 生成功能。不要提交 .env 或真实凭据。

package.json 声明的许可为 MIT。
