# agent-lab 全栈技术版本基线与兼容矩阵

本文件作为 `agent-lab` 仓库全部编程语言、框架、核心依赖、中间件与模型接口的**唯一版本权威事实来源**。所有子项目初始化（`pom.xml`、`pyproject.toml`、`package.json`）及后续版本升级均须先在此评审锁定，再同步落地到代码配置。

> 核查基准日期：`2026-12-23`。锁定原则：**主干跟进官方最新稳定代次，跨栈协议强制版本对齐，含 C/Rust 原生扩展或高耦合中间件按实机环境保守锁稳**。

---

## 一、本地开发工具链基线（Windows 11，无 Docker）

| 工具 | 实测基线版本 | 项目锁定要求 | 选型评估说明 |
| :--- | :--- | :--- | :--- |
| **JDK** | Eclipse Temurin `21.0.11 LTS` | **Java 21 LTS** | 完美支持虚拟线程与 Spring Boot 4.2.x，企业主流 LTS 版本 |
| **Maven** | `3.9.6` | `>= 3.9.6` | 满足 Spring Boot 4.2（要求 `>= 3.6.3`）构建要求 |
| **uv** | `0.12.7` | `>= 0.12.x` | 统一托管虚拟环境、Python 解释器与 `uv.lock` |
| **Python** | `3.12.14`（本机另有 3.13/3.14） | **`>=3.12,<3.13`** | 含原生扩展的 AI/数据生态包（`psycopg`、`pgvector`、`pymilvus`）在 Windows 下 3.12 预编译 wheel 最完整，彻底避开本地 3.14 兼容问题 |
| **Node.js / pnpm** | Node `v22.19.0` / pnpm `11.21.0` | **Node 22 LTS + pnpm** | 满足 Vite 8 构建要求，统一使用 `pnpm` 管理透视台依赖 |

---

## 二、Java 企业应用域（`platform/java-core/`）

| 组件 | 锁定版本 | 依赖管理方式 | 选型评估与强制约束 |
| :--- | :--- | :--- | :--- |
| **Spring Boot** | **`4.2.1`** | `spring-boot-starter-parent:4.2.1` | 跳过旧线 4.0/4.1，直接采用与 Spring AI 2.1 原生对齐的最新稳定版（底层 Spring Framework `7.1` + Jackson `3`） |
| **Spring AI** | **`2.1.1`** | `spring-ai-bom:2.1.1` | 原生构建在 Spring Boot `4.2.x` 之上，完整支持 **MCP `2026-07-28` 无状态协议规范**；仅允许引入 `spring-ai-starter-mcp-server-webmvc` 且锁定 `protocol: STATELESS` |
| **Web / 安全 / 鉴权** | Boot `4.2.1` BOM 托管 | `spring-boot-starter-webmvc`<br>`spring-boot-starter-security`<br>`spring-boot-starter-security-oauth2-resource-server` | 统一使用 `RestClient` 发起下游 HTTP 调用，**禁止使用已弃用的 `RestTemplate`** |
| **JSON 序列化** | Jackson `3.x`（Boot `4.2.1` 托管） | 内置 | 优先使用 Jackson 3 的 `JsonMapper` 与 `tools.jackson.*` 包路径，避免混入旧版 Jackson 2 写法 |
| **持久化与迁移** | Boot `4.2.1` BOM 托管 | `spring-boot-starter-flyway`<br>`org.postgresql:postgresql` | 独占管理 PostgreSQL `biz.*` Schema，严禁触碰 `agent.*` / `langgraph.*` |
| **Redis** | Boot `4.2.1` BOM 托管 | `spring-boot-starter-data-redis` | 承载分布式幂等锁、四点 PII 映射表与 SSE Stream 续传；全部 Key 统一带 `agent_lab:` 前缀 |
| **可观测性（OTel）** | Boot `4.2.1` BOM 托管 | `spring-boot-starter-actuator`<br>`spring-boot-starter-opentelemetry` | 采用 Spring Boot 4.2 官方原生 OTel Starter，经 OTLP/HTTP + W3C `traceparent` 对接内网 Langfuse v4 |

---

## 三、Python Agent 智能域（`labs/` 与 `platform/python-agent/`）

所有子项目通过 `pyproject.toml` 声明兼容上限，并由 `uv.lock` 锁定精确构建版本：

| 组件 | 锁定版本范围（核实基准） | 引入阶段 | 选型评估与避坑说明 |
| :--- | :--- | :---: | :--- |
| **httpx** | `>=0.29.0,<0.30` | M0 / M2 | 原生异步 HTTP/SSE 客户端与可插拔故障注入传输层 |
| **pydantic / pydantic-settings** | `pydantic>=2.14.4,<3`<br>`pydantic-settings>=2.16.3,<3` | M0 / M2 | Tool JSON Schema、结构化输出与 `AGENT_LAB_` 前缀强类型配置 |
| **rich** | `>=15.0.0,<16` | M0 / M2 | M2 CLI `--step` 单步透视面板与结构化报文可视化 |
| **fastapi / uvicorn** | `fastapi>=0.168.2,<0.169`<br>`uvicorn>=0.58.0,<0.59` | M3 | 异步 SSE 流式服务端与白盒透视台后端接口 |
| **psycopg / pgvector** | `psycopg[binary,pool]>=3.3.10,<4`<br>`pgvector>=0.5.1,<0.6` | M3 | **Windows 硬约束**：异步入口与测试顶部必须启用 `WindowsSelectorEventLoopPolicy()` |
| **redis** | `>=8.2.1,<9` | M3 / M4 | 异步短期会话缓冲与纯公共规则语义缓存；全部 Key 统一带 `agent_lab:` 前缀 |
| **pymilvus** | **`>=2.6.17,<2.7`** | M3-B | **强对齐云主机 Milvus `v2.6.27`**（官推 SDK 次版本与服务端严格匹配）；同时彻底避开曾发生供应链安全事件的已下架 `3.0.6` 版本 |
| **langgraph / postgres saver** | `langgraph>=1.3.4,<2`<br>`langgraph-checkpoint-postgres>=3.2.0,<4` | M6 | 支持 `interrupt()` / `Command(resume=...)` 与 `AsyncPostgresSaver`；连接池强制 `options="-c search_path=langgraph,public"` |
| **mcp (Python SDK)** | **`>=2.3.0,<3`** | M6 | 原生实现 **MCP `2026-07-28` 无状态 Streamable HTTP**，与 Java 侧 Spring AI `2.1.1` 无缝对齐 |
| **OpenTelemetry (Python)** | `opentelemetry-sdk>=1.46.2,<2`<br>`opentelemetry-exporter-otlp-proto-http>=1.46.2,<2`<br>`opentelemetry-instrumentation-fastapi>=0.67b2` | M2 末 / M7 | 与 Java 统一走标准 OTLP/HTTP（`/api/public/otel`）+ W3C `traceparent`；内网 Langfuse v4 建好后可按需辅配 `langfuse>=5.3,<6` |
| **pytest / pytest-asyncio / ruff** | `pytest>=9.2.0,<10`<br>`pytest-asyncio>=1.5.0,<2`<br>`ruff>=0.17.8,<0.18` | M0 起 | 单元测试、三层自动化 Eval 回归门禁与代码静态检查 |

---

## 四、白盒原理透视台前端（`platform/workbench/`，M3 起解锁）

| 组件 | 锁定版本范围（核实基准） | 选型评估与安全说明 |
| :--- | :--- | :--- |
| **React / React DOM** | `^19.3.1` | 轻量单页应用（不引入 SSR 与重型中后台脚手架） |
| **Vite** | **`^8.4.5`（安全底线 `>=8.3.7`）** | 必须不低于 `8.3.7` 以规避已披露的 dev-server 高危漏洞 |
| **Tailwind CSS** | `^4.3.5` + `@tailwindcss/vite` | CSS-first 零配置文件模式（仅需 `@import "tailwindcss";`） |
| **TypeScript** | M3 脚手架初始化时实测锁定（`~5.9` 或 `^7.1.2`） | TS 7.1 为原生重写版，以与 Vite 8 + React 19 生态插件零报错构建为准 |

---

## 五、云主机中间件与内网可观测平台

| 服务 | 状态与实测/锁定版本 | 关键内核/扩展能力 | 隔离与接入约定 |
| :--- | :--- | :--- | :--- |
| **ParadeDB** | **云主机已运行**：`paradedb/paradedb:0.28.3-pg18` | **PostgreSQL `18.7`**（原生 `uuidv7()`、AIO 异步 I/O）<br>`pg_search` **`0.28.3`**（声明式 `USING bm25` + `pdb.jieba`）<br>`pgvector` **`0.8.7`**（`hnsw.iterative_scan`） | 弃用浮动标签 `latest-pg17`；**PG 18 容器数据卷已调整挂载至 `/var/lib/postgresql`**（非旧版 `/var/lib/postgresql/data`）；`agent_lab` 库内已就绪 `biz` / `agent` / `langgraph` 三 Schema |
| **Redis** | **云主机已运行**：`redis:8.10.2` | Redis 8 GA，原生支持 Streams、分布式锁与高性能键值存储 | 因云主机实例为多项目共用，强制通过 **`AGENT_LAB_REDIS_DB`**（独立 DB 编号，默认 `5`）+ **`agent_lab:` Key 前缀**双重隔离，严禁执行 `FLUSH*` |
| **Milvus（M3-B）** | **云主机已运行**：`milvusdb/milvus:v2.6.27`（Standalone） | Storage V2、原生中文 BM25 Function（`jieba`）、稠密/稀疏 `hybrid_search` + RRF、标量前置 ACL、**原生 FunctionScore（新旧政策时间衰减）** | 已从 2.5.27 干净重建至 v2.6.27；M3-B 新建独立逻辑库 `agent_lab`，不触碰 `default` 库；Python 客户端严格锁定 `pymilvus>=2.6.17,<2.7` |
| **Langfuse** | **待内网自建**：锁定 **Langfuse `v4`**（`LANGFUSE_IMAGE_TAG=4`，`>= v4.103.0`） | Observations-first + ClickHouse 实时架构；支持 OTLP/HTTP（`/api/public/otel`，Header `x-langfuse-ingestion-version: 4`）与 Python SDK `v5` | 建议部署于独立内网主机（最低 4C16G），不与现有云主机争抢内存；双栈统一经 `AGENT_LAB_LANGFUSE_*` 配置接入 |

---

## 六、阿里云百炼模型基线

| 能力维度 | 接入协议与基线配置 | 当前可用（已开通） | 目标平滑升级（待追加开通） |
| :--- | :--- | :--- | :--- |
| **对话与多模态视觉** | `/compatible-mode/v1`；必须显式控制 `enable_thinking` | `qwen3.8-flash`（轻量高速 + 视觉）<br>`qwen4-max`（旗舰裁决 + 高精视觉 + Eval 裁判） | `qwen3.7-plus`（均衡主力档，用于 M9 三级路由对照） |
| **文本向量（Embedding）** | `/compatible-mode/v1/embeddings`；统一锁定 `1024` 维 | `text-embedding-v4` | `qwen3.7-text-embedding`（128K 上下文） |
| **检索重排（Rerank）** | 抽象统一客户端屏蔽协议差异 | `gte-rerank-v2`（百炼原生 REST） | `qwen3.7-text-rerank`（`/compatible-api/v1/reranks` + `instruct`） |

---

## 七、跨栈兼容性硬红线速查

1. **MCP 协议双端对齐**：Java `Spring AI 2.1.1`（`protocol: STATELESS`）↔ Python `mcp>=2.3.0,<3`，统一跑通 `MCP 2026-07-28` 无状态 Streamable HTTP。
2. **Langfuse 版本对齐**：锁定自建 **Langfuse Server v4（`>= v4.103.0`）** 后，才可搭配 `langfuse>=5.3,<6`；双栈底线统一使用标准 OTLP/HTTP 协议 + W3C `traceparent` 串联。
3. **Milvus 客户端对齐**：云主机锁定 `v2.6.27`，Python 侧必须锁定 `pymilvus>=2.6.17,<2.7`，严禁跨大版本盲升。
4. **PostgreSQL 18 挂载与兼容约束**：`paradedb/paradedb:0.28.3-pg18` 数据卷挂载点为 `/var/lib/postgresql`；Java 侧依赖 Spring Boot `4.2.1` 内置 Flyway 11+ 与 PG JDBC 保证 PG 18 原生兼容。
5. **Windows 异步与 Schema 隔离**：Python 入口与 `pytest` 顶部强制 `WindowsSelectorEventLoopPolicy()`；LangGraph 连接池强制 `-c search_path=langgraph,public`。
