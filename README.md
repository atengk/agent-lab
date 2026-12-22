# agent-lab

面向企业级真实生产落地的 **Python + Java 双栈 Agent 深度学习实验室**，全程以 **方案 A：企业级智能售后与工单执行 Agent 平台** 作为贯穿式实战靶场。

## 核心定位

- **拒绝玩具 Demo**：覆盖裸机原语拆解、权限隔离混合 RAG、Harness 上下文治理、Java 标准 MCP Server、写操作幂等与退款失败补偿、LangGraph 持久化 HITL 审批恢复、OBO 身份透传与 PII 脱敏、跨语言 OTel/Langfuse 可观测性、三层自动化 Eval 回归门禁，以及 Java 21 虚拟线程 SSE 断线续传与分级模型成本治理。
- **纯正企业双栈分工**：
  - **Python 3.12（`uv` 锁定）**：专注 Agent 内核（原语运行循环、RAG/Harness、LangGraph 编排、Eval 与分级路由）。
  - **Java 21 (Maven / Spring Boot)**：专注企业应用层（核心售后状态机、事务幂等与退款补偿、标准 MCP Server、安全与流式接入网关）。
- **协作范式**：采用 **「架构掌舵 + 小步交付 + 实验归因」** 闭环——代码由 AI 小步实现并精讲链路，核心契约、状态机、实验归因与架构决策由开发者牢牢掌控（详见 [./AGENTS.md](./AGENTS.md)）。

## 模型与环境基线

- **模型底座（全量直连阿里云百炼 OpenAI 兼容协议）**：
  - 轻量高速档：`qwen3.8-flash`
  - 旗舰决策档：`qwen4-max`
  - 检索与重排：`text-embedding-v4`、`gte-rerank-v2`
- **运行拓扑**：
  - 本机（Windows）：纯开发调试（Java 21 + Maven + `uv` 托管 Python 3.12 + Node 22），无需安装 Docker。
  - 云主机：阶段 2 起承载 PostgreSQL (`pgvector`) 与 Redis，阶段 4 起按内存余量自建或使用云版 Langfuse；所有密钥与连接串仅写入本地 `.env.local`（已被 `.gitignore` 忽略）。

## 规划目录结构（双轨演进）

```text
agent-lab/
├── AGENTS.md          # 仓库专属协作宪章（架构掌舵 · 小步交付 · 实验归因）
├── docs/              # 路线图、领域契约、实证 ADR、架构图与通关归因卡
├── labs/              # 永久留存的独立裸写标本（Python 裸机原语 / 手写状态机）
└── platform/          # 持续增量演进的企业级双栈平台（java-core / python-agent / workbench / infra）
```

## 快速入口

- 全局学习路线与里程碑追踪：[./docs/roadmap.md](./docs/roadmap.md)
- 人机协作协议与硬约定：[./AGENTS.md](./AGENTS.md)
