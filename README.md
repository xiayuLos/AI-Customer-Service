# 智能客服（AI Customer Service）

基于大模型的电商智能客服系统，提供用户咨询、AI 自动应答、人工转接、实时消息推送与运营监控能力。

## 架构总览

```
┌─────────────┐    ┌─────────────┐    ┌──────────────────┐
│ user-frontend │    │ admin-frontend│    │  ecommerce-service │
│  用户端 (5173) │    │  客服后台 (5174)│    │  电商业务服务(外部)  │
└──────┬──────┘    └──────┬──────┘    └────────┬─────────┘
       │  HTTP / WebSocket │                    │
       └────────┬──────────┘                    │
                ▼                               ▼
        ┌──────────────────┐          ┌──────────────────┐
        │  customer-service │◄────────│     ai-service    │
        │   对话/转人工/实时  │ 内部调用 │   Agent 推理(LLM) │
        └────────┬─────────┘          └──────────────────┘
                 │ PostgreSQL · Redis
```

- **customer-service**：FastAPI，负责对话消息路由、历史加载、人工转接（handoff）、管理员指标，以及基于 Redis Pub/Sub + WebSocket 的实时消息推送。
- **ai-service**：FastAPI，基于 LangChain / LangGraph 的 Agent 编排（意图识别、工具调用、护栏校验），对接 DeepSeek / Qwen 等大模型。
- **frontend**：Vue 3 + Vite。`user-frontend`（用户聊天端，端口 5173）、`admin-frontend`（客服运营控制中心，端口 5174）。

## 目录结构

```
.
├── customer-service/          # 电商客服服务（对话、转人工、实时消息）
│   └── atguigu/
│       ├── app/               # 路由、服务、模型、Schema
│       ├── common/            # 配置、事件循环
│       ├── infrastructure/    # DB、Redis
│       ├── mock_ai/           # 本地模拟 AI 服务
│       └── test/              # 测试脚本
├── ai-service/                # AI 服务（Agent 推理）
│   └── atguigu/
│       ├── agent/             # LangChain Agent、护栏、工具
│       ├── app/               # 路由、服务、模型
│       └── common/            # 配置
└── frontend/
    ├── user-frontend/         # 用户端
    └── admin-frontend/        # 客服后台
```

## 技术栈

- 后端：Python 3.12、FastAPI、SQLAlchemy(async)、PostgreSQL、Redis、uv
- AI：LangChain、LangGraph、DeepSeek / Qwen
- 前端：Vue 3、Vite、原生 WebSocket

## 本地运行

### 1. 后端

```bash
# customer-service（默认端口 8000）
cd customer-service
uv sync
cp .env.example .env   # 填入真实的数据库 / Redis / 密钥
uv run python -m atguigu.main

# ai-service（默认端口 8002）
cd ai-service
uv sync
cp .env.example .env   # 填入 LLM_API_KEY 等
uv run python -m atguigu.main
```

### 2. 前端

```bash
cd frontend/user-frontend
cp .env.example .env
npm install
npm run dev   # http://localhost:5173

cd frontend/admin-frontend
cp .env.example .env
npm install
npm run dev   # http://localhost:5174
```

## 配置说明

所有真实配置（数据库地址、Redis、JWT 密钥、LLM API Key 等）都通过 `.env` 注入，仓库只提供 `.env.example` 模板，请勿提交真实 `.env` 或密钥。
