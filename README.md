# agent-lab

面向企业级生产实践的 **Python + Java 双栈智能体（Agent）原理体验与工程研发项目**。项目以 **「企业级智能售后与工单执行 Agent 平台」** 作为贯穿全周期的实战主线，循序渐进地拆解从底层原理解析到生产级高可用落地的完整工程体系。

## 核心定位与设计理念

- **覆盖企业级生产全链路**：从零手写无框架 Agent 运行循环与结构化输出，演进至带权限隔离的双引擎混合检索（`ParadeDB` 默认 + 可插拔 `Milvus 2.6`）、上下文治理与前缀缓存、Java 21 无状态 MCP 服务端与写操作幂等补偿、LangGraph 持久化人工审批（HITL）恢复、合规红线优雅转人工、多模态凭证定损、OBO 身份透传与四点闭环双向 PII 脱敏、文本与图文跨模态安全攻防、跨语言 OpenTelemetry / Langfuse 链路追踪、三层自动化评估（Eval）门禁，以及基于 Java 21 虚拟线程的 SSE 断线续传与分级模型降本治理。
- **双栈职责与白盒透视台分工**（完整架构基线、全栈版本锁定与 `AGENT_LAB_` 环境变量规范见 [./docs/roadmap.md](./docs/roadmap.md) 与 [./docs/tech-versions.md](./docs/tech-versions.md)）：
  - **Python 3.12（`uv` 锁定环境）**：承担全部 Agent 核心智能层能力（原生运行循环、混合检索与上下文治理、多模态定损解析、LangGraph 异步编排、自动化评估与分级模型路由）。
  - **Java 21 + Maven + Spring Boot 4.2.1**：承担全部企业应用层职责（售后核心业务状态机、事务幂等与退款失败补偿、无状态标准 MCP 服务端、OBO 鉴权与四点闭环 PII 脱敏、流式断线续传网关）；MCP 协议层仅引入 `spring-ai-starter-mcp-server-webmvc`（Spring AI `2.1.1`），严禁在 Java 侧编写 Agent 编排或 RAG 代码。
  - **白盒原理透视台（`platform/workbench/`，阶段 2 起渐进解锁）**：基于 `React 19 + Vite 8 + TypeScript + Tailwind CSS v4` 构建的轻量单页应用（由 AI 助手全权实现与维护），用于可视化观测结构化 SSE 事件、检索打分对照、Prompt 与前缀缓存命中、LangGraph 状态快照、PII 脱敏前后报文、人工审批与断网续传。
- **不写代码也能吃透原理的协作机制**：采用 **「架构拍板 → 先破后立对照体验 → 增量交付与白盒透视 → 故障破案（Bug Hunt）与里程碑收口」** 闭环，无固定时间周期限制，以每个里程碑的掌握度门禁作为推进标准（详见 [./AGENTS.md](./AGENTS.md)）。
- **统一环境前缀防冲突**：全部外部模型、数据库、缓存、向量库、可观测平台与运行参数均强制使用 **`AGENT_LAB_`** 专属环境变量前缀，仅保存于本地 `.env.local`（已被 `.gitignore` 忽略），避免与本机其他项目或全局系统变量冲突。

## 快速开始

```powershell
# 1. 检查本地开发工具链版本（Windows，无 Docker 依赖）
java -version; mvn -version; uv --version; node -v

# 2. 初始化本地环境变量配置（待 M0 生成 .env.example 后复制并填入实际参数）
Copy-Item .env.example .env.local
```

## 双轨仓库结构

项目采用 **原理参考轨（`labs/`）** 与 **平台演进轨（`platform/`）** 并行布局，既长期保留无框架底层实现便于对照复盘，又支撑企业级双栈平台持续增量演进：

```text
agent-lab/
├── AGENTS.md          # 人机协作宪法、强体验学习机制与硬性工程红线
├── README.md          # 项目简介与快速导航
├── docs/              # 研发路线图、领域契约、架构决策记录（ADR）、架构图与 Bug Hunt 复盘
├── labs/              # 长期保留的无框架原生实现参考（Python 运行循环与极简持久化状态机）
└── platform/          # 持续增量演进的企业级双栈平台（java-core / python-agent / workbench / infra）
```

## 文档导航

- 完整架构蓝图、环境变量规范与掌握度进度表：[./docs/roadmap.md](./docs/roadmap.md)
- 全栈精确版本基线与跨栈兼容矩阵：[./docs/tech-versions.md](./docs/tech-versions.md)
- 人机协作规范、强体验学习机制与工程红线：[./AGENTS.md](./AGENTS.md)
- 售后领域统一契约（M1 阶段产出）：`./docs/domain-contract.md`
