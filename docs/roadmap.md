# 企业级智能售后与工单执行 Agent 平台：Python + Java 双栈原理体验与研发路线图

## 项目基线总览（架构与环境参数事实源）

| 维度 | 基线方案 |
| :--- | :--- |
| **实战业务场景** | **企业级智能售后与工单执行 Agent 平台**（只读查单与难缠买家多轮歧义澄清 → 权限隔离双引擎混合 RAG 与上下文治理 → Java 无状态 MCP 服务端、乐观锁与退款幂等补偿审计 → LangGraph 持久化人工审批恢复、状态漂移校验、合规红线优雅转人工与 RustFS 多模态凭证定损 → OBO 鉴权 / 四点闭环流式 PII 脱敏 / 视觉 PII 边界 / 文本与图文跨模态攻防 / 跨语言 W3C Trace / 三层 Eval 门禁 → Java 21 虚拟线程 SSE 断线续传、高保真慢流式压测与分级模型降本治理） |
| **学习节奏与门禁** | **不限学习周期，以真正吃透核心原理为准**。全线划分为 **10 个可运行里程碑（M0～M9）**，重型里程碑按 2～3 个**微实验环（Sub-beats）**渐进推进；以**无剧透拍板 + 亲跑先破后立 + 线上故障破案（Bug Hunt） + 3 分钟费曼反讲（Teach-Back）**作为通关门禁 |
| **双栈技术分工** | **Python 3.12（`uv` 强制锁定 `>=3.12,<3.13`）**：承担全部 Agent 核心智能域；**M2 `labs/` 纯 `httpx + Pydantic v2`** 拆解底层 HTTP/SSE，**M3～M9 `platform/` 统一采用官方 `openai` 异步 SDK（`AsyncOpenAI`） + 原生 `LangGraph`**（严禁引入重型 `langchain` 业务封装）<br>**Java 21 + Maven + Spring Boot `4.2.1`**：本地单进程承载 `JavaGW + McpServer + OrderSvc`（双 `SecurityFilterChain` 隔离），承担售后核心状态机、乐观锁与决策审计留痕、事务幂等与退款失败补偿、无状态同步 MCP 服务端（仅引入 Spring AI `2.1.1` `spring-ai-starter-mcp-server-webmvc`，锁定 `protocol: STATELESS` 与 `type: SYNC`）、RustFS 对象存储接入、OBO 鉴权 / 四点闭环流式 PII 脱敏 / 原生 OTel 网关、虚拟线程 SSE 续传；完整精确版本表见 [./tech-versions.md](./tech-versions.md) |
| **阿里云百炼模型矩阵** | 全线直接锁定 **5 个模型**（零过渡、零降级）：<br>- 对话与多模态（`/compatible-mode/v1` 统一走 `Chat Completions`）：`qwen3.8-flash`（高速路由、摘要、轻量视觉与低成本档）、`qwen3.7-plus`（常规多步售后主力与 M9 三级路由中档）、`qwen4-max`（复杂裁决、高精视觉、深度推理与 Eval 裁判）；显式传入 `enable_thinking`（强制 `tool_choice` / 强 JSON Schema 默认 `false`，多轮历史不回填 `reasoning_content`）<br>- 文本向量（`/compatible-mode/v1/embeddings`）：直接锁定 `qwen3.7-text-embedding`（128K 上下文，原生 `1024` 维）<br>- 检索重排（Rerank）：直接锁定 `qwen3.7-text-rerank`（`/compatible-api/v1/reranks` + `instruct`） |
| **双检索引擎基线** | 通过统一 `HybridRetriever` 协议实现可插拔切换（`AGENT_LAB_RETRIEVER_BACKEND=paradedb\|milvus`）：<br>- **主线默认 `ParadeDB`（`0.28.3-pg18` / PG 18）**：Postgres 单实例集成 `pgvector 0.8.7` HNSW（含 `hnsw.iterative_scan`）+ `pg_search 0.28.3` 声明式 `USING bm25`（`pdb.jieba` 中文分词），零双写、ACL 强一致<br>- **进阶内置对照 `Milvus v2.6.27`（M3.2）**：云原生分布式向量库（锁定 `pymilvus>=2.6.17,<2.7`），启用原生中文 BM25 Function（`jieba`）+ 稠密/稀疏双路 `hybrid_search` + RRF + 标量前置 ACL + 原生 FunctionScore（新旧政策时间衰减）+ PG 父文档回填，实测对比亿级独立向量库与一体化关系库的真实权衡（ADR 中同步横向定位 Qdrant 与 Elasticsearch） |
| **基础设施与可观测** | 本地（Windows，无 Docker）仅需基础工具链（JDK `21` + Maven + `uv` 托管 Python `3.12` + Node `22` / `pnpm` + **Git Bash** 执行 `scripts/*.sh`）；M0～M2.1 核心运行零外部中间件依赖；**内网自建 `Langfuse v4` 于 M2.2 前就绪**，双栈直连原生 OTLP/HTTP（`/api/public/otel/v1/traces`，`x-langfuse-ingestion-version: 4`）；M3 起接入云主机 `ParadeDB PG18`、`Redis 8` 与 `Milvus v2.6.27`；M6 接入云主机 **RustFS**（S3 兼容对象存储，Path-Style）承载多模态凭证；M7 贯通 Java ↔ Python 跨语言 W3C `traceparent` |
| **白盒原理透视台** | 阶段 1 采用 CLI `--step` 单步放行 + `rich` 报文面板；**阶段 2（M3）起启动轻量化 `platform/workbench/`**（`React 19 + Vite 8 + TypeScript + Tailwind CSS v4`，AI 全权维护），明确定位为**极简实时控制面**（历史 Trace 瀑布图与成本趋势直达内网 Langfuse v4，不重复造报表）；从 M3 冻结 `/api/v1/*` 契约，M6.2 切代理端口（`18000 → 18080`）统一切入 `Workbench → JavaGW → Python Agent` 零返工路径 |
| **环境变量与实验底座** | 全部外部服务、中间件、对象存储、端口与预算熔断统一采用 **`AGENT_LAB_`** 前缀，根目录 `.env.local` 严守纯 `KEY=VALUE` 供 Python 与 Java 共用；配套 Bash 运维/Seed-Reset 脚本、云主机 RTT 基线探针与 `.eval-runs/` 实验台账自动落盘 |
| **协作模式** | **架构主导 · 先破后立 · 亲身体验 · 故障破案**（详见 [../AGENTS.md](../AGENTS.md)） |

---

## 一、强体验学习机制：不写代码也能吃透核心原理

本路线围绕 **“先懂原理、盲评拍板、亲手搞崩、外置调优、亲自破案、费曼反讲”** 构建高体感闭环，杜绝“AI 全程替你跑完、你只看绿灯总结”的走马观花模式：

```mermaid
flowchart LR
    A["1. 原理地图与无剧透拍板<br/>Java 类比拆原理 + 盲评定案 + 短板反拷问"] --> B["2. 微实验环交付与先破后立<br/>baseline vs hardened + AI 禁代跑红线"]
    B --> C["3. 亲身实验与外置操盘<br/>Git Bash 亲跑 / 改外置 Prompt 与语料 / 红队攻防"]
    C --> D["4. 破案、反讲与归档<br/>Bug Hunt / 3 分钟费曼反讲 / 五维评审 / 沉淀"]
    D -.->|"补齐认知盲区后进入下一微环"| A
```

- **六大核心体感抓手**：
  1. **3 分钟 Java 类比原理地图**：切入每个新机制前先用 Java 后端/数据库概念讲透第一性原理（如把 `hnsw.iterative_scan` 类比为 MySQL 选错索引后回表过筛不够 `LIMIT`，把 Prefix Cache 类比为推理引擎的 KV 显存页表缓存）。
  2. **无剧透架构师拍板 + 短板反拷问**：每微环动工前抛出真实分歧与代价（不标推荐项）；你定案后 AI 专门拿所选方案最痛短板追问 1 句。
  3. **AI 禁代跑对照实验红线**：AI 仅负责编码与单测验证；所有 `baseline` vs `hardened` 对照、`--step` 预判、透视台交互与 Bug Hunt 复现，一律交出 Git Bash 命令由你亲自运行并反馈观察后再共析。
  4. **非编码操盘手外置资产**：System Prompt、Tool Description、政策 Markdown 语料、Eval 用例与评分 Rubric 全部外置为易读文件；不写代码也能亲手做提示词/规则控制变量实验、亲自充当红队写攻击与给面单图 P 注入字、亲自做人工盲评校准裁判。
  5. **全周期白盒透视 + 实验台账**：M2.1 用 `--step` 单步预判；M2.2 起全程有内网 `Langfuse v4` 照亮底层调用链；M3 起解锁极简 `workbench` 实时控制面，实验数据自动落盘 `.eval-runs/`。
  6. **Bug Hunt 故障破案 + 3 分钟费曼反讲**：每个核心里程碑通关前，先作为值班架构师指挥排查 1～2 个生产级隐蔽故障，再用大白话完成 2～3 个直击本质的口述反讲，确认彻底内化再勾选通关。
- **每阶段固定沉淀三类文档**（统一归档于 `./adr/`、`./diagrams/`、`./reviews/`）：
  1. **架构决策记录（ADR）**：沉淀选型取舍与 `.eval-runs/` 量化实测对比；
  2. **核心架构图与状态机图**：轻量流程与状态机用 Mermaid；正式双栈架构、四点流式 PII 脱敏与跨语言鉴权时序采用 `.drawio` 制作并导出高清图；
  3. **阶段验收与 Bug Hunt 破案记录**：沉淀五维评审结论、典型失败 Trace 根因清单、费曼反讲要点与故障破案复盘。

---

## 二、目标架构蓝图与双轨仓库规划

### 1. 企业级双栈目标架构

```mermaid
flowchart TB
    User["买家 / 客服 / 审批主管"] --> Workbench["极简白盒控制面 (platform/workbench)<br/>React 19 + Vite 8 + TS + Tailwind v4<br/>(M3 冻结 /api/v1/*，M6.2 切端口走 JavaGW)"]
    Workbench <-->|"结构化 SSE / Last-Event-ID / 审批与凭证上传"| JavaGW["JavaGW (/api/**)<br/>登录鉴权 / OBO 签发 / 限流预算 / 虚拟线程 SSE 续传"]

    subgraph JavaDomain["Java 21 + Spring Boot 4.2.1 企业应用域 (单进程 18080 · 双 SecurityFilterChain)"]
        JavaGW -->|"① 文本入口 PII 脱敏 / ④ 流式滑动缓冲分级还原"| OrderSvc["OrderSvc 售后核心域 (biz.*)<br/>状态机 / 乐观锁 version / 金额复算 / 幂等补偿 / agent_audit_log"]
        PiiSvc["Java 四点闭环 PII 可逆脱敏服务<br/>(共享 Redis 映射 + 出口流式边界缓冲)"]
        JavaGW --- PiiSvc
        McpServer["McpServer (/mcp)<br/>Spring AI 2.1.1 webmvc (STATELESS + SYNC)"]
        McpServer --- PiiSvc
        McpServer -->|"② 入口按需反脱敏查库 / ③ 出口再脱敏<br/>OBO SecurityContext 强校验 / 幂等防重"| OrderSvc
    end

    subgraph PythonBrain["Python 3.12 (uv) Agent 核心智能域 (文本零明文 PII · 视觉按 asset_id 瞬时受控解析)"]
        AgentRT["Agent 运行时<br/>FastAPI + 官方 openai SDK + 原生 LangGraph 编排 + 视觉定损 + 分级路由"]
        RagEngine["企业级 RAG 与上下文治理<br/>HybridRetriever + ACL + Rerank + Compaction + Prefix Cache"]
        EvalSuite["三层自动化评估与跨模态攻防套件 (pytest + .eval-runs)"]
    end

    subgraph CloudInfra["百炼模型、云主机中间件与内网可观测平台 (统一 AGENT_LAB_ 前缀)"]
        Qwen["阿里云百炼 (全线锁定 5 模型)<br/>qwen3.8-flash / qwen3.7-plus / qwen4-max (含视觉)<br/>qwen3.7-text-embedding & qwen3.7-text-rerank"]
        PG["云主机 ParadeDB 0.28.3-pg18 (同库分 Schema)<br/>biz.* (Java) | agent.* (RAG/记忆) | langgraph.* (检查点)<br/>pgvector 0.8.7 (iterative_scan) + pg_search 0.28.3 (BM25/jieba)"]
        Milvus["云主机 Milvus v2.6.27 (M3.2 双引擎可切换对照)<br/>原生中文 BM25 Function + 稠密向量 + 标量 ACL + FunctionScore"]
        RustFS["云主机 RustFS (M6 S3 兼容对象存储, Path-Style)<br/>独立 Bucket 存商品破损图与快递面单 (不入检查点)"]
        Redis["云主机 Redis 8.10.2 (独立 DB + agent_lab: 前缀)<br/>会话缓冲 / 幂等锁 / PII 映射 / SSE Stream / 公共语义缓存"]
        Obs["内网自建 Langfuse v4 + OpenTelemetry<br/>(M2.2 Python OTLP 接入 → M7 跨语言 W3C traceparent 贯通)"]
    end

    JavaGW <-->|"流式任务 / HITL 审批恢复回调 + OBO JWT"| AgentRT
    JavaGW -->|"AWS SDK v2 上传凭证 / 短时预签名预览"| RustFS
    AgentRT <-->|"Stateless HTTP MCP + OBO Bearer JWT"| McpServer
    AgentRT -->|"boto3 按 asset_id 瞬时拉取图片单次定损"| RustFS
    AgentRT --> RagEngine
    AgentRT --> Qwen
    RagEngine --> Qwen
    RagEngine -->|"默认: paradedb"| PG
    RagEngine -.->|"可选对照: milvus"| Milvus
    AgentRT -->|"langgraph.* 检查点 (仅存 asset_id)"| PG
    AgentRT --> Redis
    JavaGW --> Redis
    PiiSvc --> Redis
    OrderSvc -->|"biz.* 独占"| PG
    JavaGW -.->|"W3C traceparent / OTLP (M7)"| Obs
    AgentRT -.->|"OTel Span / OTLP (M2.2 起)"| Obs
```

### 2. 双轨目录规划

```text
agent-lab/
├── AGENTS.md                        # 人机协作宪法、强体验学习机制与工程红线
├── README.md                        # 项目简介与快速导航
├── .gitattributes                   # 锁定 *.sh 等文本文件 LF 换行，保障 Git Bash 零报错
├── .env.example                     # 统一 AGENT_LAB_ 前缀环境变量模板（真实值仅放本地 .env.local）
├── scripts/                         # Git Bash 辅助脚本（环境/RTT 自检、Seed/Reset、一键启动检查）
├── docs/                            # 研发文档与阶段产物沉淀区
│   ├── roadmap.md                   # 本文档（架构蓝图、微实验环、环境变量规范与掌握度总账）
│   ├── tech-versions.md             # 全栈精确版本基线与跨栈兼容矩阵（唯一版本事实源）
│   ├── domain-contract.md           # [M1] 统一售后领域契约（状态机、乐观锁、审计表、错误码、PII/视觉边界）
│   ├── adr/                         # 各阶段架构决策记录与量化实测对比
│   ├── diagrams/                    # .drawio 源文件与导出的高清架构图、状态机与时序图
│   └── reviews/                     # 各阶段验收结论、Error Analysis、费曼反讲与 Bug Hunt 复盘
├── labs/                            # 长期保留的独立可运行原生实现参考（不被框架代码覆盖）
│   ├── 00-env-probe/                # [M0] 极简独立 uv 工程（httpx + Pydantic v2），百炼五模型基线复验与 RTT 探针
│   ├── 01-mini-agent/               # [M2] 纯 Python (httpx + Pydantic) 原生运行时与 --step 单步透视
│   └── 02-mini-checkpoint/          # [M6] 纯 Python + PG JSONB 极简挂起/恢复状态机
└── platform/                        # 从 M3 起持续增量演进的企业级双栈平台
    ├── infra/                       # 云主机 docker-compose 参考模板、初始化 SQL 与 OTel 配置
    ├── python-agent/                # Python 3.12 (uv) 官方 openai SDK + 原生 LangGraph + 外置 prompts/corpus/evals
    ├── java-core/                   # Java 21 (Maven) 单进程售后核心域、无状态 MCP 与 OBO/PII/SSE 网关
    └── workbench/                   # [M3 起渐进解锁] 极简白盒实时控制面（历史报表直达 Langfuse v4）
```

---

## 三、全阶段通用的七项工程规范

### 1. 统一 `AGENT_LAB_` 环境变量规范（强制防冲突 + 双栈原生共用）

为避免与本机其他项目的全局环境变量（如 `DATABASE_URL`、`REDIS_URL`、`DASHSCOPE_API_KEY`、`OTEL_*`）冲突，本项目**全部配置强制以 `AGENT_LAB_` 为前缀**，仅在根目录 `.env.local` 保存真实值。`.env.local` 严格采用纯 `KEY=VALUE` 格式（不加 `export`、不写行尾注释、不加外层引号、避免反斜杠转义），Python 通过 `pydantic-settings` 读取，Java 通过 Spring Boot 原生 `spring.config.import: optional:file:./.env.local[.properties],optional:file:../../.env.local[.properties]` 双候选路径共用同一份文件（兼容根目录与子模块目录启动）。仓库中 `.env.example` 仅保留大写占位符：

```dotenv
# === 1. 阿里云百炼模型服务 ===
AGENT_LAB_DASHSCOPE_API_KEY=YOUR_DASHSCOPE_API_KEY
AGENT_LAB_DASHSCOPE_BASE_URL=https://dashscope.aliyuncs.com/compatible-mode/v1
AGENT_LAB_DASHSCOPE_RERANK_URL=https://dashscope.aliyuncs.com/compatible-api/v1/reranks
AGENT_LAB_MODEL_FLASH=qwen3.8-flash
AGENT_LAB_MODEL_PLUS=qwen3.7-plus
AGENT_LAB_MODEL_MAX=qwen4-max
AGENT_LAB_MODEL_EMBEDDING=qwen3.7-text-embedding
AGENT_LAB_EMBEDDING_DIM=1024
AGENT_LAB_MODEL_RERANK=qwen3.7-text-rerank

# === 2. 云主机 ParadeDB / PostgreSQL（Python 与 Java 共用原子字段） ===
AGENT_LAB_PG_HOST=YOUR_CLOUD_PG_HOST
AGENT_LAB_PG_PORT=5432
AGENT_LAB_PG_DB=agent_lab
AGENT_LAB_PG_USER=YOUR_PG_USER
AGENT_LAB_PG_PASSWORD=YOUR_PG_PASSWORD

# === 3. 云主机 Redis（独立 DB + 命名空间前缀双重隔离） ===
AGENT_LAB_REDIS_HOST=YOUR_CLOUD_REDIS_HOST
AGENT_LAB_REDIS_PORT=6379
AGENT_LAB_REDIS_PASSWORD=YOUR_REDIS_PASSWORD
AGENT_LAB_REDIS_DB=5
AGENT_LAB_REDIS_KEY_PREFIX=agent_lab:

# === 4. 双检索引擎切换与云主机 Milvus v2.6.27（M3.2） ===
AGENT_LAB_RETRIEVER_BACKEND=paradedb
AGENT_LAB_MILVUS_URI=http://YOUR_CLOUD_MILVUS_HOST:19530
AGENT_LAB_MILVUS_TOKEN=YOUR_MILVUS_TOKEN
AGENT_LAB_MILVUS_DB=agent_lab

# === 5. 云主机 RustFS 对象存储（M6 S3 兼容，强制 Path-Style） ===
AGENT_LAB_S3_ENDPOINT=http://YOUR_CLOUD_RUSTFS_HOST:9000
AGENT_LAB_S3_ACCESS_KEY=YOUR_RUSTFS_ACCESS_KEY
AGENT_LAB_S3_SECRET_KEY=YOUR_RUSTFS_SECRET_KEY
AGENT_LAB_S3_BUCKET=agent-lab
AGENT_LAB_S3_REGION=us-east-1
AGENT_LAB_S3_FORCE_PATH_STYLE=true

# === 6. 内网自建 Langfuse v4 与 OpenTelemetry（纯标准 OTLP/HTTP，代码内映射，避免污染全局 OTEL_*） ===
AGENT_LAB_LANGFUSE_HOST=http://YOUR_INTERNAL_LANGFUSE_HOST:3000
AGENT_LAB_LANGFUSE_SECRET_KEY=YOUR_LANGFUSE_SECRET_KEY
AGENT_LAB_LANGFUSE_PROJECT_ID=YOUR_LANGFUSE_PROJECT_ID
# M0～M2.1 默认关闭，待 M2.2 内网 Langfuse v4 就绪后改为 true
AGENT_LAB_OTEL_ENABLED=false

# === 7. 本地双栈服务端口、安全密钥与熔断预算 ===
AGENT_LAB_JAVA_PORT=18080
AGENT_LAB_PYTHON_PORT=18000
AGENT_LAB_WORKBENCH_PORT=15173
AGENT_LAB_JWT_SECRET=YOUR_LOCAL_DEV_JWT_SECRET_MIN_32_CHARS
AGENT_LAB_MAX_STEPS=8
AGENT_LAB_MAX_TOKENS_PER_SESSION=32000
AGENT_LAB_MAX_COST_CNY_PER_RUN=20.0
```

### 2. 百炼双层调用架构、思考模式红线与可控压测桩

- **调用层双轨分工**：M2 `labs/01-mini-agent/` 用纯 `httpx` 拆解原生 HTTP/SSE；M3～M9 `platform/python-agent/` 统一使用官方 **`openai` 异步 SDK（`AsyncOpenAI`） + 原生 `LangGraph`**，不自造流式重试轮子，也不引入重型 `langchain` 业务封装。
- **`enable_thinking` 兼容红线**：对话与视觉调用显式传 `extra_body={"enable_thinking": True/False}`；强制 `tool_choice` 或强 JSON Schema 场景默认 `enable_thinking=False`（兼容基线已于 [./tech-versions.md](./tech-versions.md) 实测放行，M0 探针做自动化复验）；多轮历史中**不回填上轮 `reasoning_content`**（仅推前端与上报 Trace，避免爆窗和击穿前缀缓存）。Rerank 直接锁定 `qwen3.7-text-rerank`（`/compatible-api/v1/reranks` + `instruct`）。
- **真实调用与模拟桩边界**：常规联调、RAG、多模态定损、安全攻防、Eval 与分级路由均直连百炼真实接口并受 `AGENT_LAB_MAX_STEPS` / `AGENT_LAB_MAX_TOKENS_PER_SESSION` / `AGENT_LAB_MAX_COST_CNY_PER_RUN` 熔断保护；极端网络异常模拟（截断 SSE、429、15s 超时）与 M9 **50 并发基础设施压测**通过注入 `httpx` / `openai.DefaultAsyncHttpx2Client`（`httpx2`）本地故障注入与**高保真慢流式模拟桩**执行，避免撞上限流或产生无效账单。

### 3. 统一结构化 SSE 流式事件协议与冻结路由契约（贯穿 M2～M9）

- 自 M2 起统一输出结构化事件流并为每条事件分配单调递增 `id`（无缝承接 M9 基于 `Last-Event-ID` 的断线续传）：`tool_status`、`citation`、`text_delta`（按开关分离 `reasoning_delta`）、`hitl_approval_required`、`handoff_ticket`、`error` / `done`（含 Token/缓存统计、模型档位与 `trace_id`）。
- 自 M3 启动 `platform/python-agent/` 起即按最终对外契约冻结 `/api/v1/*` 路由（对话流、凭证、审批、对照切换开关），M6.2 切入 `JavaGW` 时前端切换 Vite 代理端口（`18000 → 18080`），实现零返工。

### 4. Python 3.12 锁定、Windows 异步工厂模式与跨公网保活

- 全部 Python 工程声明 `requires-python = ">=3.12,<3.13"` 并锁定 `uv.lock`。
- **Windows 异步硬约束**：统一使用 **`SelectorEventLoop` 工厂模式**（Uvicorn 通过 `--loop` 指定工厂函数，`pytest-asyncio` 通过 `conftest.py` loop factory 返回 `asyncio.SelectorEventLoop`），规避 `psycopg` 3 与 `ProactorEventLoop` 冲突、`uvicorn --reload` 子进程失效及全局 policy 弃用。
- LangGraph `AsyncPostgresSaver` 连接池强制携带 `options="-c search_path=langgraph,public"`（开启 `autocommit=True` 与 `dict_row`）；跨公网连云主机 PG/Redis 均配置 TCP keepalive 与空闲探测。

### 5. PostgreSQL 分 Schema 隔离、双检索引擎与 RustFS 视觉凭证边界

- `ParadeDB` 划分 `biz.*`（Java Flyway 独占）、`agent.*`（Python RAG 文档、父子块、向量/BM25 索引与长期记忆）、`langgraph.*`（Python 检查点），严禁跨语言 DDL 或直写对方表。
- RAG 检索层仅依赖 `HybridRetriever` 协议接口，无缝切换 `ParadeDBRetriever` 与 `MilvusRetriever`（子块与中文 BM25 存 Milvus，父文档回查 PG `agent.*`）。
- **RustFS 多模态凭证与 PII 合规边界**：买家上传商品破损图与快递面单 → `JavaGW` 经 AWS SDK v2 存入 RustFS 独立 Bucket 并在 `biz.evidence_assets` 登记，返回 `asset_id` → **LangGraph State 与检查点仅存 `asset_id`，严禁写入图片字节/base64** → Python 视觉节点按 `asset_id` 经 `boto3` 瞬时读取压缩图片，仅在当次请求体中以 `data:image/...;base64,...` 发给百炼且不落历史（不依赖百炼公网回源访问云主机）。明确区分**文本四点闭环零明文 PII**与**视觉面单像素级 PII 的受控合规通道边界**。

### 6. Java 单进程多模块边界与协议锁定

- `platform/java-core/`（端口 `18080`）本地单进程承载 `JavaGW`、无状态 `McpServer` 与 `OrderSvc`，通过独立 `@Order` 的双 `SecurityFilterChain` 隔离 `/api/**` 与 `/mcp`。
- `spring-ai-starter-mcp-server-webmvc`（Spring AI `2.1.1`）同时锁定 **`spring.ai.mcp.server.protocol=STATELESS`** 与 **`spring.ai.mcp.server.type=SYNC`**（搭配 Java 21 虚拟线程兼顾高并发与 `SecurityContextHolder` 零丢失）。
- 遵循 Spring Boot 4.2 现代栈：`RestClient`（禁用 `RestTemplate`）、Jackson 3（`JsonMapper`）、原生 `spring-boot-starter-opentelemetry`（属性前缀 `management.opentelemetry.tracing.export.otlp.*`，直连内网 Langfuse v4）；出口流式 PII 还原必须使用**流式边界滑动缓冲器**防 `<PHONE_1>` 分片漏还原。

### 7. 实验工程底座：Git Bash 脚本、RTT 基线、一键重置与台账

- 全部面向用户的环境探针、服务健康检查、数据重置与对照体验脚本以 Bash 脚本维护于 `scripts/*.sh`（`.gitattributes` 锁定 LF），用户在 Git Bash 中直接运行；`scripts/env-check.sh` 默认仅检验本地工具链与百炼模型，支持可选 `--with-cloud` 参数随时探测云主机 PG/Redis/Milvus/RustFS 与内网 Langfuse v4 连通性及 RTT。
- M0/M3 探针自动测量并输出本地到云主机 PG/Redis/Milvus/RustFS 与百炼的网络 **RTT 基线**，杜绝把公网往返误判为引擎慢。
- M3/M5 起维护按 Schema（`biz.*` / `agent.*` / `langgraph.*`）、`agent_lab:*` Redis 键与 RustFS 测试前缀精准清理重灌的 `scripts/seed-reset.sh`（严禁 `FLUSH*`），保证每次破坏性实验从干净基线启动。
- 所有对照实验与 Eval 运行器自动向 `.eval-runs/` 输出含 git commit、模型名、`enable_thinking`、模式、网络 RTT 基线与核心指标的 JSON + Markdown 实验台账，直接支撑 ADR 沉淀。

---

## 四、分阶段实战与微实验环路线（M0～M9，无周次绑定）

### 阶段 0 · M0（入门）：现代 Python Agent 工程评审入门与模型连通验证

- **阶段目标**：从 Java 后端工程师视角建立**阅读、运行、观测与评审现代 Python Agent 工程**的核心认知，落地规范化 `.env.example`、`labs/00-env-probe/`（独立 `uv` 工程）与 Git Bash 检查脚本 `scripts/env-check.sh`，自动化复验本地直连百炼全部 5 个锁定模型的连通性、特性兼容基线与网络 RTT 基线（零业务中间件依赖）。
- **Java ↔ Python 工程概念对照**：
  - `Maven / pom.xml` → `uv` + `pyproject.toml` + `uv.lock`
  - `Spring Boot Web` → `FastAPI` + `uvicorn`（含 Windows `SelectorEventLoop` 工厂）
  - `Java record + Jackson + Validation` → `Pydantic v2 BaseModel` + `pydantic-settings`（`env_prefix="AGENT_LAB_"`）
  - `CompletableFuture / 虚拟线程` → `asyncio` + `httpx.AsyncClient` / `AsyncOpenAI`
  - `JUnit 5 + Mockito` → `pytest` + `pytest-asyncio`
- **可运行验收与掌握度门禁**：
  - Git Bash 运行 `scripts/env-check.sh` 验证工具链及 `labs/00-env-probe/`（`uv` 锁定 Python 3.12）环境（可选加 `--with-cloud` 提前探测云主机与内网服务 RTT）；
  - 一键探针自动化复验百炼全部 5 个锁定模型基线：`qwen3.8-flash`（含轻量视觉）、`qwen3.7-plus`、`qwen4-max`（含 `enable_thinking=true/false` 延迟/输出及 `tool_choice` / `response_format` 兼容基线回归校验）、`qwen3.7-text-embedding`（1024 维）、`qwen3.7-text-rerank`（`/compatible-api/v1/reranks`），并记录百炼 RTT 基线；
  - 你能看懂探针中的 Pydantic 配置映射与 `asyncio` 并发逻辑。

---

### 阶段 0.5 · M1（轻量）：售后领域契约与核心业务规则定稿

- **阶段目标**：编写业务代码前定稿全周期单一业务事实来源（归档至 `docs/domain-contract.md`），彻底避免前后脱节返工。
- **需共同拍板的核心契约**：
  1. **核心状态机与并发防漂移**：订单（含**乐观锁 `version`**）、物流、售后单、退款流水、**外部退款失败补偿对账状态（`REFUND_PENDING_RECONCILE` → 重试队列 → 人工兜底队列）**，以及 **`biz.agent_audit_log` 不可篡改决策审计表**字段定义。
  2. **确定性业务规则**：7 天无理由时效、生鲜/易碎品多模态凭证定损规则（破损等级、理赔比例、运单号核验）、阶梯扣费与运费承担、**高风险退款 HITL 人工审批阈值**（如 ≥ 500 元或高风险标签强制挂起）及挂起恢复后的前置不变量复检规则。
  3. **多轮歧义澄清、合规红线转人工与“难缠买家黄金剧本”**：同名多笔同类订单反问澄清；疑似假货/12315 投诉/高情绪冲突克制不承诺并输出 `handoff_ticket`；定稿 1 条贯穿 M2 → M6 → M8 的**“碎片化带情绪 + 多笔歧义 + 上传面单 + 中途反悔改诉求”难缠买家标准剧本**。
  4. **三角色 RBAC 权限、文本 PII 四点分级与视觉凭证合规边界**：买家（本人订单 + 公开政策，出口看本人明文）、客服（工单池 + 内部手册，出口看掩码 `138****8000`）、主管（全量审批 + 风控红线）；订单号/SKU 不脱敏；明确文本四点脱敏与 RustFS 快递面单像素级 PII 的合规处理策略。
  5. **统一结构化 SSE 事件协议 Schema**、冻结 `/api/v1/*` 外部接口路由、**身份透传演进约定**（M3～M6 本地开发态角色头 `X-Dev-User-Id` / `X-Dev-Role`，其中 M5～M6 在 dev profile 下经 `JavaGW` 透传至 Python 与 `/mcp` → M7 切换标准用户态 JWT + OBO JWT 并由 `JavaGW` 强清洗外部伪造的 `X-Dev-*` 头），以及**面向 Agent 的结构化工具错误返回契约**（`code` / `retryable` / `hint`，禁止直接向模型裸抛堆栈）。
- **掌握度门禁**：领域状态机 Mermaid 图与 `docs/domain-contract.md` 经你逐条拍板定稿。

---

### 阶段 1 · M2（核心攻坚）：无框架原生 Agent 运行时与单步透视（`labs/01-mini-agent/`，拆 2 个微实验环）

- **阶段目标**：不引入任何 AI SDK 或编排框架，仅用 `httpx + Pydantic v2 + rich` 从零实现原生 Agent 运行循环；外置 Prompt 与工具描述（YAML/Markdown），基于严格对齐 `domain-contract.md` 的同构内存模拟数据跑通只读闭环，并在 `M2.2` 直连内网 `Langfuse v4`（OTLP/HTTP）。
- **微实验环 M2.1：纯 `httpx` 原生运行循环、SSE 分片解析与 `--step` 单步透视（零外部中间件依赖）**
  - 直观看清 `system / user / assistant / tool` 无状态消息数组演进，落地多轮历史不回填上轮 `reasoning_content`；
  - 手写流式 `tool_calls` 分片中 `arguments` JSON 增量拼接，分离 `text_delta`、`reasoning_delta` 与 `tool_status`；
  - 外置 Prompt 与工具描述，落地 ReAct 运行熔断的 `baseline`（关步数上限/防重复/校验）vs `hardened`（全防护）开关；
  - CLI `--step` 单步透视模式：每次请求百炼前暂停展示原始 `messages[]`、`tools` Schema 与 Token 估算，由你先预判下一步动作再回车放行；亲跑 10 条只读售后用例（含难缠买家多笔耳机订单歧义澄清）并修改外置工具描述观察行为变化。
- **微实验环 M2.2：结构化输出对照、Pydantic 自愈、故障注入与接入内网 `Langfuse v4`**
  - 结合 M0 实测兼容矩阵对比自由文本、Tool Calling（`auto`/`required`/指定工具）与强 JSON Schema 的稳定性差异；对照 `qwen3.8-flash` vs `qwen4-max`（含 `enable_thinking`）并落盘 `.eval-runs/`；
  - 实现 Pydantic 参数校验失败包装为 `tool` 角色消息回喂模型观察自愈重试；实测故障注入（截断 SSE JSON、HTTP 429 指数退避、模型虚构字段、单轮并行 2 个 `tool_calls`）；
  - 直连内网 `Langfuse v4`（OTLP/HTTP `/api/public/otel/v1/traces`，`x-langfuse-ingestion-version: 4`）上报 GenAI 语义 Span，完成 **Bug Hunt 破案** + **3 分钟费曼反讲**。
- **阶段交付文档**：模型对比 ADR + 含异常自愈路径的消息流转时序图 + 验收与破案复盘记录。

---

### 阶段 2 · M3 & M4（核心攻坚）：权限隔离双引擎 RAG、上下文治理与极简控制面启动

本阶段正式启动持续演进主干 `platform/python-agent/`（**切换至官方 `openai` 异步 SDK `AsyncOpenAI`**）与极简实时控制面 `platform/workbench/`，接入云主机 `ParadeDB PG18`、`Redis 8` 与 `Milvus v2.6.27`，同步落地 `scripts/seed-reset.sh` 与跨公网 RTT 基线探针。

#### M3：企业级混合检索、前置 ACL、百炼 Rerank 与双引擎实战对照（拆 3 个微实验环）

- **微实验环 M3.1：仿真语料、Markdown 父子切分与 ParadeDB 主线检索（`ParadeDBRetriever`）**
  - 外置构建 30～50 篇真实风格 Markdown 售后制度语料（阶梯扣费表格、新旧冲突条款、生鲜特例、三级密级文档）；
  - 实现 Markdown 结构保留解析 + Parent-Child 父子切分（对比定长切分拆散表格导致的误读）；
  - 落地统一 `HybridRetriever` 协议与 `ParadeDBRetriever`：`pgvector` HNSW + **`hnsw.iterative_scan` 过筛修复对照**、`pg_search` 声明式 `USING bm25 (id, (content::pdb.jieba))`、**SQL 前置 ACL 过滤 vs `baseline` 后置代码过滤**、RRF 融合 + `qwen3.7-text-rerank` 重排。
- **微实验环 M3.2：云主机 `Milvus v2.6.27` 双引擎对照（`MilvusRetriever`）**
  - 通过 `AGENT_LAB_RETRIEVER_BACKEND=milvus` 一键切换，启用原生中文 BM25 Function（`jieba`）+ 稠密/稀疏双路 `hybrid_search` + RRF + 标量前置 ACL + 原生 FunctionScore（新旧条款时间衰减）+ PG `agent.*` 父文档回填；
  - 同集量化对比 `ParadeDB` vs `Milvus` 的 Recall@5、MRR、P95 延迟（标出云主机 RTT 基线），并**专门亲跑“文档权限降密后双写同步延迟”的经典生产一致性坑**；ADR 横向定位 Qdrant 与 Elasticsearch。
- **微实验环 M3.3：Agentic RAG 与极简控制面启动（解锁 Tab 1：RAG & SSE 实时透视）**
  - Agent 自主改写查询、多跳检索、证据充分性判断与强制输出 `citation` 溯源；
  - 启动 `platform/workbench/`（冻结 `/api/v1/*` 契约）：实时对话 + SSE 时间轴 + 检索打分实时对比（一键切纯向量/混合/Rerank、ParadeDB/Milvus、前置/后置 ACL）+ 直达内网 Langfuse Trace 链接；
  - 25～30 条高难度评测题实测 + 亲手改一条外置政策文档看得分变化 + 买家越权套取风控红线测试 + **Bug Hunt & 费曼反讲**。

#### M4：上下文治理（Harness）、百炼前缀缓存与四层记忆边界（拆 2 个微实验环）

- **微实验环 M4.1：上下文退化防御、工具卸载与动态渐进加载**
  - 长对话滑动摘要压缩（Compaction）对比直接截断丢失前置约束；
  - 大体积工具输出卸载（模拟 200 条历史订单：`baseline` 爆窗高费 vs `hardened` 外置暂存 + 精简摘要/分页句柄）；
  - 构造 30+ 外置模拟工具，实测全量注入 vs 按意图渐进加载（Progressive Disclosure）在工具误选率与输入 Token 上的差异。
- **微实验环 M4.2：百炼前缀缓存实测、四层记忆边界与透视台 Tab 2**
  - 静态规则与工具定义置顶（确保 `>= 1024 Token` 触发门槛），实测对比**隐式缓存 vs 显式缓存（`cache_control: {"type": "ephemeral"}`）**的 Cached Token 命中率、费用降幅与 TTFT；**亲跑“系统提示词首行误入动态时间戳导致前缀缓存归零”的先破后立实验**；
  - 清晰落地四层状态与记忆边界（检查点 / Redis 短期缓冲 / PG `agent.*` 长期偏好记忆 / 静态 RAG），含冲突覆盖、TTL 淘汰与**“错误记忆污染与纠偏”实验**；
  - 透视台解锁 Tab 2（实时单轮 Prompt 结构/缓存命中状态/记忆读写控制面，历史费用趋势直达 Langfuse）+ **Bug Hunt & 费曼反讲**。
- **阶段交付文档**：双引擎 RAG 与上下文治理实测 ADR + RAG 权限隔离与输出卸载数据流图 + 验收与破案复盘记录。

---

### 阶段 3 · M5 & M6（核心攻坚）：双栈集成 —— Java 无状态 MCP、持久化审批、RustFS 多模态定损与转人工

本阶段正式启动单进程 `platform/java-core/`，接入云主机 **RustFS** 对象存储，并将 `platform/workbench/` 代理无痛切换至 **`Workbench → JavaGW → Python Agent`** 单一路径。

#### M5：Java 售后核心业务域、无状态同步 MCP 服务端与写操作幂等补偿

- **核心任务（Java 21 + Spring Boot `4.2.1`）**：
  1. 在 `ParadeDB` `biz.*` Schema 由 Flyway 初始化真实售后业务表（订单含**乐观锁 `version`**、物流、售后单、退款流水、审批工单、补偿对账任务表、`evidence_assets` 凭证元数据表与 **`agent_audit_log` 决策审计表**），扩展 `scripts/seed-reset.sh` 覆盖 `biz.*`。
  2. 仅引入 **`spring-ai-starter-mcp-server-webmvc`**，同时锁定 **`protocol: STATELESS`** 与 **`type: SYNC`**（并做 `STREAMABLE` 有状态 vs `STATELESS` 无状态对照体验）；配置双 `SecurityFilterChain` 骨架（dev profile 暂承接 `X-Dev-*` 角色头，预留 `/mcp` 的 `Authorization` Header OBO JWT 解析钩子）。
  3. **MCP 协议原语、粒度与面向模型的错误契约**：体验 `@McpTool` 与 `@McpResource`（领域枚举/费率元数据）边界；对比 15 个细粒度 CRUD vs 粗粒度业务语义工具；全面落地**面向模型的结构化错误码（`code`/`retryable`/`hint`）**替代裸 500 堆栈。
  4. **写操作服务端硬防线（永不信任模型算术与单次调用）**：退款金额服务端二次复算；Redis 分布式锁 + DB 唯一幂等键双重防重（内置 `baseline` 关闭幂等锁对照并发重复打款）；订单乐观锁防并发改写；模拟支付超时触发 **`REFUND_PENDING_RECONCILE` → 异步重试 → 人工兜底队列**补偿闭环。
  5. **Bug Hunt 破案与费曼反讲**：演练典型 Java 并发幂等生产故障（如 `@Transactional` 与 Redis 锁边界写反导致“锁先释放、事务未提交”引发并发穿透），完成 **Bug Hunt 破案** + **3 分钟费曼反讲**。

#### M6：原生持久化、LangGraph 异步 HITL、RustFS 多模态定损与转人工（拆 3 个微实验环）

- **微实验环 M6.1：原生持久化参考 + LangGraph 异步 HITL 与挂起状态漂移校验**
  - 先交付约 150 行纯 Python + PG JSONB 原生参考实现 `labs/02-mini-checkpoint/`，看清挂起、强杀重启、无损恢复本质；
  - 在 `platform/python-agent/` 基于 **`AsyncPostgresSaver`** + `interrupt()` / `Command(resume=...)` 构建「确定性图骨架 + 受控概率节点」混合编排并对接 Java 无状态 MCP；
  - 亲手实测两个硬核生产机制：① **`interrupt()` 恢复从当前节点起点重放**与 Java 幂等锁协同防重；② **HITL 挂起 2 小时期间订单状态发生漂移（已被取消/已部分退），恢复执行时由 Java 乐观锁 `version` 与前置不变量校验精准拦截脏退款**。
- **微实验环 M6.2：统一网关切流、RustFS 多模态凭证定损闭环与合规红线优雅转人工**
  - 先落通 `JavaGW (18080)` 最小流式代理与凭证上传入口，将 `platform/workbench/` Vite 代理端口由 `18000` 切换至 `18080`，确立 **`Workbench → JavaGW → Python Agent`** 单一请求路径；
  - `JavaGW` 接入云主机 **RustFS**（AWS SDK v2，Path-Style）接收商品破损图与快递面单上传并返回 `asset_id`；Python 视觉节点经 `boto3` 按 `asset_id` 瞬时拉取压缩图单次调用百炼视觉模型（`qwen3.8-flash` / `qwen4-max`），强 Schema 提取货损等级、运单号与置信度，与 Java 订单实况交叉比对识别伪造/非本单面单，**验证检查点 JSONB 内零图片字节膨胀**；同时展开**视觉面单像素级 PII 合规边界**架构拍板；
  - 落地合规红线（假货/12315 投诉/低置信度争议）优雅止损转人工并生成 `handoff_ticket`，完整跑通 M1 定稿的**“难缠买家全剧本”**（碎片情绪 + 多笔歧义 + 传图定损 + 中途改口）。
- **微实验环 M6.3：物流子 Agent 边界、透视台 Tab 3 联调与双选型 ADR**
  - 审慎拆分 1 个专职「物流异常排查子 Agent」隔离冗长轨迹噪音并收窄工具权限；
  - 透视台解锁 Tab 3（工作流节点快照、HITL 审批卡片、RustFS 凭证上传预览）；你亲手演练 **“上传破损图发起 1200 元退款 → 强杀重启 Python 进程 → 主管改额批准并连推两次回调 → 验证仅退款一次且落盘 `biz.agent_audit_log`”**；
  - 沉淀两项重磅选型 ADR：① **「Python LangGraph + Java 无状态 MCP 双栈 vs 纯 Java Spring AI」**；② **「原生 `LangGraph` + 官方 `openai` SDK vs `LangChain 1.x create_agent` + Middleware」**；
  - **Bug Hunt 破案**（如 `interrupt()` 前放置非幂等发券导致重放双倍发券）+ **3 分钟费曼反讲**。
- **阶段交付文档**：双选型 ADR + 含审批挂起/乐观锁漂移/RustFS 定损/补偿对账的完整状态机与跨服务 `.drawio` 图 + 验收与破案复盘记录。

---

### 阶段 4 · M7 & M8（核心攻坚）：安全纵深防护、跨语言追踪与三层自动化评估门禁

#### M7：OBO 透传、四点流式 PII 脱敏、跨模态攻防与全链路 W3C Trace（拆 2 个微实验环）

- **微实验环 M7.1：OBO 身份透传、Java 四点流式 PII 脱敏与跨语言 W3C Trace**
  - 启用 Java 双 `SecurityFilterChain`：`JavaGW` 校验用户并签发 OBO JWT → Python 调无状态 `McpServer` 逐请求携带 `Authorization: Bearer <OBO_JWT>` → `@McpTool` 在 `type: SYNC` 虚拟线程下直接从 `SecurityContextHolder` 提取真实身份强制校验订单归属，彻底堵死模型伪造 `user_id`；
  - 落地 **Java 域文本四点闭环双向 PII 可逆脱敏**（共用 Redis 映射表 + HITL 跨小时 TTL 自动续期）：① 入口脱敏 → ② MCP 入口按需反脱敏查库 → ③ MCP 出口再脱敏 → ④ 网关出口按角色分级还原，并在点 4 实现**流式边界滑动缓冲器**（先破后立体验 `<PHONE_1>` 被 SSE 拆成 `"<PHO"` + `"NE_1>"` 时的漏还原与修复）；关联验证 `biz.agent_audit_log` 脱敏留痕与 RustFS 视觉凭证合规留存周期；
  - Java 启用原生 `spring-boot-starter-opentelemetry`（`management.opentelemetry.tracing.export.otlp.*`），以 W3C `traceparent` 将 `JavaGW → Python LangGraph → 百炼 → Java MCP → ParadeDB` 完整串联为一棵分布式 Span 树直报内网 `Langfuse v4`。
- **微实验环 M7.2：25 条文本 + 图文跨模态安全对抗演练与透视台 Tab 4**
  - 覆盖收货备注/评价中的文本间接提示词注入、跨账号套单、套取风控红线，以及**快递面单/破损图边角隐写提示词注入**（鼓励你亲自扮演红队新增 2～3 条自创文本或改图攻击用例），对比 `baseline` vs `hardened` 拦截效果；
  - 透视台解锁 Tab 4（PII 四点脱敏实时对照镜 + 一键重放攻防台 + 直达 Langfuse Trace 链接）；
  - **Bug Hunt 破案**（如流式边界分片漏还原 / MCP 入口漏反脱敏 / `traceparent` 断链）+ **3 分钟费曼反讲**。

#### M8：三层自动化评估流水线（Eval）与系统化错误归因（Error Analysis）

- **核心任务**：
  1. 在 `platform/python-agent/evals/` 下外置 **65～85 条售后黄金测试集（YAML）**，覆盖常规理赔、难缠买家多轮改口、状态漂移、新旧政策冲突、高额 HITL、合规红线转人工、多模态假面单、25 条文本+图文对抗及并发补偿；支持 **`--tier smoke`（10～15 条冒烟）与 `--tier full`（全量回归）**分级执行及费用熔断，结果自动落盘 `.eval-runs/` 台账。
  2. **三层自动化评估体系**：
     - **L1 确定性代码断言**：SSE/JSON Schema、零越权、零明文文本 PII 外泄、必选工具、高额必挂起、红线必转人工、审计表落盘、延迟与 Token 上限；
     - **L2 执行轨迹评估（Trajectory Eval）**：核验工具调用序列合理性，捕获绕路与无效循环；
     - **L3 语义质量评估（LLM-as-a-Judge）**：外置 Rubric 评分细则 YAML，由 `qwen4-max` 强结构化输出评分；**由你亲自完成 10～15 条样本的人工盲评并与裁判模型对账**，亲身校准位置/啰嗦偏差并微调外置 Rubric。
  3. **系统化错误归因（Error Analysis）**：针对 20～30 条失败 Trace 逐条分类根因，定向修复后重跑回归输出量化对比报告（安全与零越权门禁零容忍回退），完成 **Bug Hunt & 费曼反讲**。
- **阶段交付文档**：安全防线与 Eval 门禁对比 ADR + 跨语言 OBO / 四点流式 PII / OTel 时序 `.drawio` 图 + Error Analysis 根因统计与破案复盘记录。

---

### 阶段 5 · M9（核心攻坚）：Java 21 虚拟线程高并发续传、百炼降本治理与数据飞轮（拆 2 个微实验环）

- **微实验环 M9.1：Java 21 虚拟线程高并发压测与 Redis Stream SSE 断线续传**
  - 启用 Java 21 虚拟线程对比传统小规模平台线程池，**亲手复现单进程 `JavaGW → Python → /mcp` 回环调用下的线程池自锁饥饿**及开启虚拟线程后的彻底化解；
  - 在 `JavaGW` 基于云主机 **Redis Stream 与 SSE `Last-Event-ID`** 升级完整断线续传：透视台发起长耗时售后诊断，中途点模拟断网或刷新页面，验证后台推理不中断、重连无损补齐全部事件；
  - 落地租户/店铺级 RPM & TPM 限流、单会话预算熔断与上游持续故障降级人工兜底；
  - 挂载**高保真慢流式本地压测桩**（精准模拟 TTFT、逐字 SSE 吐流及随机 15s 超时 / HTTP 429），执行 **50 并发混合混沌压测**（不撞百炼限流、零无效账单），验证双栈不雪崩且 HITL 状态零丢失。
- **微实验环 M9.2：真实百炼分级模型路由、纯公共语义缓存、数据飞轮与终极破案**
  - 实现三级**分级模型路由**：意图/摘要/简单查询 → `qwen3.8-flash`，常规多步工单 → `qwen3.7-plus`，复杂纠纷裁决/高精定损/多跳冲突政策 → `qwen4-max`；
  - 基于 Redis 实现**纯公共政策语义缓存**（硬红线：仅缓存无个体态的纯公共规则问答，含订单号、登录态或 PII 的请求严禁入缓存）；
  - 直连真实百炼跑基准对比集，结合内网 Langfuse 成本报表量化「全量 `qwen4-max`」vs「三级路由 + 前缀缓存 + 公共语义缓存」的单次平均成本降幅与 Eval 质量保留率；
  - 搭建最小**线上数据飞轮**：透视台人工接管记录 / 主管审批驳回理由 / 负反馈 → PII 脱敏归档 → 一键生成新黄金 Eval 用例反哺回归套件；
  - 透视台终版解锁 Tab 5（断网续传模拟器 + 路由实时控制面 + Langfuse 降本报表直达链接）+ **终极跨服务综合 Bug Hunt & 全栈费曼总答辩**。
- **阶段交付文档**：降本与高并发压测实证 ADR + 生产部署拓扑 `.drawio` 图 + 全流程总复盘与核心架构问答集。

---

## 五、高阶选修扩展模块（按需拓展）

完成 M0～M9 全主线后，可按企业落地兴趣继续深入以下扩展方向：

- **选修模块 A：企业级跨系统协议深化（MCP OAuth 2.1 + A2A 协同边界）**
  - 对接企业身份提供商（IdP）演练标准 OAuth 2.1 / RFC 8693 Token Exchange 生产鉴权流程；梳理 MCP（Agent ↔ 工具/资源）与 A2A（跨组织/跨团队 Agent ↔ Agent）协议边界并输出架构选型 ADR。
- **选修模块 B：云原生生产部署与优雅停机演练**
  - 完善多容器编排（Docker Compose / Kubernetes 清单）、健康探针、零停机发布时 Java 虚拟线程 SSE 长连接优雅排空与 LangGraph 未完成任务接管机制。

---

## 六、里程碑掌握度门禁与进度追踪表

| 里程碑 | 所属阶段 | 微实验环 | 核心可运行验收标准 | 掌握度门禁（亲跑体验 · Bug Hunt · 费曼反讲） | 阶段交付文档 | 状态 |
| :--- | :--- | :---: | :--- | :--- | :--- | :---: |
| **M0** | 阶段 0 | — | `labs/00-env-probe/`（`uv` 锁定 Python 3.12）、`.env.example` 与 `scripts/env-check.sh`（支持 `--with-cloud`）落地，百炼 5 模型全量探针自动复验与 RTT 基线记录通过 | 读懂 Python 异步与 Pydantic 配置映射，掌握 `enable_thinking` 兼容边界 | — | [ ] |
| **M1** | 阶段 0.5 | — | `docs/domain-contract.md` 定稿（状态机/乐观锁/审计表/错误码、定损/HITL、难缠买家剧本、RBAC/PII/视觉边界、冻结 `/api/v1/*`、开发头→JWT 演进与 SSE） | 逐条无剧透拍板业务不变量、工具契约与脱敏边界，形成全周期唯一事实来源 | 领域契约 + 状态机图 | [ ] |
| **M2** | 阶段 1 | M2.1～M2.2 | `labs/01-mini-agent/`（纯 `httpx` + 外置 Prompt/Tool）跑通只读闭环、结构化输出对比、故障注入并直连内网 Langfuse v4 | 亲跑 `--step` 预判、修改外置工具描述对照、`baseline` 失控、Bug Hunt 与费曼反讲 | ADR + 时序图 + 复盘 | [ ] |
| **M3** | 阶段 2 | M3.1～M3.3 | 切入官方 `openai` SDK；ParadeDB（`USING bm25` + `iterative_scan` + SQL ACL）+ `qwen3.7-text-rerank` + M3.2 Milvus 对照 + `seed-reset.sh` + 控制面 Tab 1 | 亲测双引擎召回/延迟/双写一致性差异、改政策语料观察打分、越权零召回、Bug Hunt 与反讲 | 双引擎选型 ADR + 数据流图 | [ ] |
| **M4** | 阶段 2 | M4.1～M4.2 | 工具卸载 + 30 工具渐进加载 + Prefix Cache 隐/显式对比 + 四层记忆边界 + 控制面 Tab 2 | 亲测时间戳击穿缓存、爆窗对照、记忆污染纠偏、Bug Hunt 与费曼反讲 | 上下文治理 ADR + 复盘 | [ ] |
| **M5** | 阶段 3 | — | Java 单进程 `biz.*`（乐观锁 + 审计表）+ 无状态同步 MCP（`STATELESS` + `SYNC` + `@McpResource`）+ 结构化错误码 + 复算幂等与补偿 | 亲测关闭幂等锁并发重放、状态机补偿兜底、有/无状态对比、Bug Hunt 与费曼反讲 | 状态机图 + 复盘 | [ ] |
| **M6** | 阶段 3 | M6.1～M6.3 | 原生 Checkpoint + LangGraph 异步 HITL（含挂起状态漂移校验）+ M6.2 切流 `JavaGW` 与 RustFS 视觉定损 + 难缠买家全剧本 + 红线转人工 + Tab 3 | 亲测强杀重启恢复、状态漂移拦截、重放仅退一次、假面单识别、Bug Hunt 与反讲 | 双选型 ADR + `.drawio` + 复盘 | [ ] |
| **M7** | 阶段 4 | M7.1～M7.2 | 双 `SecurityFilterChain` + OBO 透传 + 四点流式 PII（含滑动缓冲防分片漏还原）+ 跨语言 W3C Trace 进 Langfuse + 25 条文本/图文攻防（Tab 4） | 亲测流式拆片漏还原对照、手机号反脱敏查单、自创红队文本/改图攻击、Bug Hunt 与反讲 | OBO/PII/OTel 时序 `.drawio` | [ ] |
| **M8** | 阶段 4 | — | 65～85 条外置黄金集（`--tier smoke\|full`）L1/L2/L3 评估门禁 + 20～30 条失败 Trace Error Analysis 归因修复 + `.eval-runs/` 台账 | 亲自完成 10～15 条人工盲评校准外置 Rubric、定向修复回归验证、Bug Hunt 与反讲 | Eval 门禁 ADR + 归因复盘 | [ ] |
| **M9** | 阶段 5 | M9.1～M9.2 | 虚拟线程（含同进程回环压测）+ Redis Stream 续传 + 慢流式桩 50 并发混沌压测 + 真实百炼三级路由/语义缓存降本 + 数据飞轮（Tab 5） | 亲测同进程线程饥饿复现、断网续传、真实降本报表与终极 Bug Hunt / 全栈反讲 | 成本压测 ADR + 拓扑 `.drawio` + 总复盘 | [ ] |
