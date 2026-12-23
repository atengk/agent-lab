# agent-lab

面向企业级生产实践的 **Python + Java 双栈智能体（Agent）原理体验与工程研发项目**。项目以 **「企业级智能售后与工单执行 Agent 平台」** 作为贯穿全周期的实战主线，循序渐进地拆解从底层原理解析到生产级高可用落地的完整工程体系。

## 核心定位与设计理念

- **覆盖企业级生产全链路**：从零手写无框架 Agent 运行循环与结构化输出，演进至带权限隔离的双引擎混合检索（`ParadeDB` 默认 + 可插拔 `Milvus 2.6`）、上下文治理与前缀缓存、Java 21 无状态同步 MCP 服务端与写操作幂等补偿审计、LangGraph 持久化人工审批（HITL）与状态漂移校验、合规红线优雅转人工、基于 `RustFS` 的多模态凭证定损、OBO 身份透传与四点闭环流式 PII 脱敏、文本与图文跨模态安全攻防、跨语言 OpenTelemetry / Langfuse v4 链路追踪、三层自动化评估（Eval）门禁，以及基于 Java 21 虚拟线程的 SSE 断线续传与分级模型降本治理。
- **双栈职责与极简白盒控制面分工**（完整架构基线与 `AGENT_LAB_` 环境变量规范见 [./docs/roadmap.md](./docs/roadmap.md)，全栈精确依赖与补丁版本统一锁定于 [./docs/tech-versions.md](./docs/tech-versions.md)）：
  - **Python 3.12（`uv` 锁定环境）**：承担全部 Agent 核心智能层能力；M2 原理实验（`labs/`）仅用纯 `httpx + Pydantic v2` 拆解底层 HTTP/SSE，M3 ~ M9 生产平台（`platform/`）统一采用**官方 `openai` 异步 SDK + 原生 `LangGraph`**，严禁引入重型 `langchain` 业务封装。
  - **Java 21 + Maven + Spring Boot 4.2.x**：本地单进程承载网关、无状态 MCP 服务端与售后核心域（状态机、订单乐观锁、决策审计留痕、事务幂等与补偿、RustFS 对象存储接入、OBO 鉴权与四点闭环流式 PII 脱敏、虚拟线程 SSE 续传）；MCP 协议层仅引入 `spring-ai-starter-mcp-server-webmvc`（Spring AI `2.1.x`，锁定 `STATELESS` + `SYNC`），严禁在 Java 侧编写 Agent 编排或 RAG 代码。
  - **白盒原理透视台（`platform/workbench/`，阶段 2 起渐进解锁）**：基于 `React 19 + Vite 8 + TypeScript + Tailwind CSS v4` 构建的极简实时交互控制面（AI 助手全权维护，历史 Trace 与成本报表直达内网 `Langfuse v4`），用于实时观测结构化 SSE、检索打分对照、审批恢复、PII 四点对照与断网续传。
- **不写代码也能吃透原理的强体验闭环**：采用 **「Java 类比原理地图 → 无剧透盲评拍板 → AI 禁代跑的亲身先破后立与外置资产操盘 → 线上故障破案（Bug Hunt）与 3 分钟费曼反讲」** 机制，重型里程碑拆分为微实验环，无固定周期限制，以掌握度门禁推进（详见 [./AGENTS.md](./AGENTS.md)）。
- **统一环境前缀与跨栈共用**：全部配置强制使用 **`AGENT_LAB_`** 前缀并保存于根目录 `.env.local`（纯 `KEY=VALUE` 格式，Python 与 Java 原生共用，已被 `.gitignore` 忽略），全部面向用户的实验与重置脚本以 Bash 脚本维护于 `scripts/*.sh`（LF 换行，使用 Git Bash 执行）。

## 快速开始（Git Bash）

```bash
# 1. 检查本地开发工具链版本（Windows + Git Bash，无 Docker 依赖）
java -version && mvn -version && uv --version && node -v && pnpm -v

# 2. 初始化本地环境变量配置（待 M0 生成 .env.example 后复制并填入实际参数）
cp .env.example .env.local
```

## 双轨仓库结构

项目采用 **原理参考轨（`labs/`）** 与 **平台演进轨（`platform/`）** 并行布局，既长期保留无框架底层实现便于对照复盘，又支撑企业级双栈平台持续增量演进：

```text
agent-lab/
├── AGENTS.md          # 人机协作宪法、强体验学习机制与硬性工程红线
├── README.md          # 项目简介与快速导航
├── .gitattributes     # 锁定 Bash 脚本等文本文件 LF 换行
├── scripts/           # Git Bash 辅助脚本（环境/RTT 自检、一键 Seed/Reset 等）
├── docs/              # 研发路线图、版本基线、领域契约、ADR、架构图与复盘记录
├── labs/              # 长期保留的无框架原生实现参考（纯 httpx 运行循环与极简持久化状态机）
└── platform/          # 持续增量演进的企业级双栈平台（java-core / python-agent / workbench / infra）
```

## 文档导航

- 完整架构蓝图、微实验环、环境变量规范与掌握度进度表：[./docs/roadmap.md](./docs/roadmap.md)
- 全栈精确版本基线与跨栈兼容矩阵（唯一版本事实源）：[./docs/tech-versions.md](./docs/tech-versions.md)
- 人机协作规范、强体验学习机制与工程红线：[./AGENTS.md](./AGENTS.md)
- 售后领域统一契约（M1 阶段产出）：`./docs/domain-contract.md`
