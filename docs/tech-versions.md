# agent-lab 全栈技术版本基线与兼容矩阵

本文件作为 `agent-lab` 仓库全部编程语言、框架、核心依赖、中间件与模型接口的**唯一版本权威事实来源**。所有子项目初始化（`pom.xml`、`pyproject.toml`、`package.json`）及后续版本升级均须先在此评审锁定，再同步落地到代码配置；`README.md` 与 `AGENTS.md` 仅引用大版本代次，补丁号由本文件单点维护。

> 核查基准日期：`2026-12-24`。锁定原则：**主干跟进官方最新稳定代次，跨栈协议强制版本对齐，含 C/Rust 原生扩展或高耦合中间件按实机环境保守锁稳**。

---

## 一、本地开发工具链基线（Windows 11，无 Docker）

| 工具 | 实测基线版本 | 项目锁定要求 | 选型评估说明 |
| :--- | :--- | :--- | :--- |
| **JDK** | Eclipse Temurin `21.0.11 LTS` | **Java 21 LTS** | 完美支持虚拟线程与 Spring Boot 4.2.x，企业主流 LTS 版本 |
| **Maven** | `3.9.6` | `>= 3.9.6` | 满足 Spring Boot 4.2（要求 `>= 3.6.3`）构建要求 |
| **uv** | `0.12.7` | `>= 0.12.x` | 统一托管虚拟环境、Python 解释器与 `uv.lock` |
| **Python** | `3.12.14`（本机另有 3.13/3.14） | **`>=3.12,<3.13`** | 含原生扩展的 AI/数据生态包（`psycopg`、`pgvector`、`pymilvus`）在 Windows 下 3.12 预编译 wheel 最完整，彻底避开本地 3.14 兼容问题 |
| **Node.js / pnpm** | Node `v22.19.0` / pnpm `11.21.0` | **Node 22 LTS + pnpm** | 满足 Vite 8 构建要求，统一使用 `pnpm` 管理透视台依赖 |
| **Git Bash** | Windows Git for Windows 自带 | **Bash（LF 换行）** | 面向用户的实验、环境自检与数据重置脚本统一以 `scripts/*.sh` 提供，由 `.gitattributes` 锁定 `eol=lf` |

---

## 二、Java 企业应用域（`platform/java-core/`）

本地采用**单进程多逻辑模块**部署（默认监听 `AGENT_LAB_JAVA_PORT=18080`），同进程承载 `JavaGW`（`/api/**`）、`McpServer`（`/mcp`）与 `OrderSvc`（核心业务与审计）；通过独立 `@Order` 的双 `SecurityFilterChain` 隔离面向前端的用户态鉴权与面向 Python 的 OBO Bearer JWT 鉴权。

| 组件 | 锁定版本 | 依赖管理方式 | 选型评估与强制约束 |
| :--- | :--- | :--- | :--- |
| **Spring Boot** | **`4.2.1`** | `spring-boot-starter-parent:4.2.1` | 与 Spring AI 2.1 原生对齐的最新稳定版（底层 Spring Framework `7.1` + Jackson `3`）；通过 `spring.config.import: optional:file:./.env.local[.properties],optional:file:../../.env.local[.properties]` 双候选路径原生共用根目录 `.env.local`（兼容根目录与模块目录启动） |
| **Spring AI** | **`2.1.1`** | `spring-ai-bom:2.1.1` | 原生构建在 Spring Boot `4.2.x` 之上，完整支持 **MCP `2026-07-28` 无状态协议规范**；仅允许引入 `spring-ai-starter-mcp-server-webmvc`，且同时锁定 **`protocol: STATELESS`** 与 **`type: SYNC`**（搭配虚拟线程保障并发与 `SecurityContextHolder` 零丢失） |
| **Web / 安全 / 鉴权** | Boot `4.2.1` BOM 托管 | `spring-boot-starter-webmvc`<br>`spring-boot-starter-security`<br>`spring-boot-starter-security-oauth2-resource-server` | 统一使用 `RestClient` 发起下游 HTTP 调用，**禁止使用已弃用的 `RestTemplate`**；开启 `spring.threads.virtual.enabled=true`（M9 对照压测中可切换开关） |
| **JSON 序列化** | Jackson `3.x`（Boot `4.2.1` 托管） | 内置 | 优先使用 Jackson 3 的 `JsonMapper` 与 `tools.jackson.*` 包路径，避免混入旧版 Jackson 2 写法 |
| **持久化与迁移** | Boot `4.2.1` BOM 托管 | `spring-boot-starter-flyway`<br>`org.postgresql:postgresql` | 独占管理 PostgreSQL `biz.*` Schema（含订单乐观锁 `version`、证据资产元数据表与 `biz.agent_audit_log` 审计表）；跨公网连云主机须配置 HikariCP 空闲探测与 TCP keepalive |
| **Redis** | Boot `4.2.1` BOM 托管 | `spring-boot-starter-data-redis` | 承载分布式幂等锁、四点 PII 映射表与 SSE Stream 续传；全部 Key 统一带 `agent_lab:` 前缀并隔离至独立 DB |
| **对象存储（S3）** | **`2.61.6`** | `software.amazon.awssdk:bom:2.61.6`<br>`software.amazon.awssdk:s3` | 对接云主机 **RustFS**（S3 兼容），承载多模态凭证上传与短时效预签名预览；强制启用 **`.forcePathStyle(true)`** 与 `s3v4` 签名 |
| **可观测性（OTel）** | Boot `4.2.1` BOM 托管 | `spring-boot-starter-actuator`<br>`spring-boot-starter-opentelemetry` | 采用 Spring Boot 4.2 官方原生 OTel Starter，经 `management.opentelemetry.tracing.export.otlp.endpoint`（须写全 `/api/public/otel/v1/traces`）与 `.headers.*` 对接内网 Langfuse v4（携带 `x-langfuse-ingestion-version: 4` 与 W3C `traceparent`） |

---

## 三、Python Agent 智能域（`labs/` 与 `platform/python-agent/`）

明确双层 LLM 调用边界：**M2 `labs/01-mini-agent/`** 仅用纯 `httpx + Pydantic v2` 拆解原生 HTTP/SSE 底层；**M3～M9 `platform/python-agent/`** 统一采用 **官方 `openai` 异步 SDK（`AsyncOpenAI`） + 原生 `LangGraph`**，**严禁引入重型 `langchain` 业务封装（`create_agent`、Chains、黑盒 RAG/Memory）**。所有子项目通过 `pyproject.toml` 声明兼容上限，并由 `uv.lock` 锁定精确构建版本：

| 组件 | 锁定版本范围（核实基准） | 引入阶段 | 选型评估与避坑说明 |
| :--- | :--- | :---: | :--- |
| **httpx** | `>=0.29.0,<0.30` | M0 / M2 | M0 探针、M2 原生无框架 HTTP/SSE 运行循环、Rerank 客户端与独立异步 HTTP 请求 |
| **openai** | **`>=3.76.1,<4`** | M3 | `platform/python-agent/` 生产级官方异步 SDK（`AsyncOpenAI`）对接百炼 OpenAI 兼容协议（对话、多模态、Embedding、显式 `cache_control`、`extra_body={"enable_thinking": ...}`）；注意 **`openai 3.x` 底层依赖 `httpx2>=2.12.0`**（改用操作系统证书库而非 `certifi`），自定义故障注入或慢流式模拟桩透传 `http_client` 时须使用 `openai.DefaultAsyncHttpx2Client` / `httpx2` |
| **pydantic / pydantic-settings** | `pydantic>=2.14.4,<3`<br>`pydantic-settings>=2.16.3,<3` | M0 / M2 | Tool JSON Schema、结构化输出与 `AGENT_LAB_` 前缀强类型配置（原生加载根目录 `.env.local`） |
| **rich** | `>=15.0.0,<16` | M0 / M2 | M2 CLI `--step` 单步透视面板与结构化报文可视化 |
| **fastapi / uvicorn** | `fastapi>=0.168.2,<0.169`<br>`uvicorn>=0.58.0,<0.59` | M3 | 异步 SSE 流式服务端与白盒透视台后端接口；从 M3 起冻结 `/api/v1/*` 外部契约以便 M6 零返工切入 `JavaGW` |
| **psycopg / pgvector** | `psycopg[binary,pool]>=3.3.10,<4`<br>`pgvector>=0.5.1,<0.6` | M3 | **Windows 硬约束**：统一采用 **`SelectorEventLoop` 工厂模式**（Uvicorn 通过 `--loop` 指定工厂函数，`pytest-asyncio` 通过 `conftest.py` loop factory 锁定），避开 `--reload` 失效及全局 policy 弃用；跨公网连接云主机配置 TCP keepalive |
| **redis** | `>=8.2.1,<9` | M3 / M4 | 异步短期会话缓冲与纯公共规则语义缓存；全部 Key 统一带 `agent_lab:` 前缀 |
| **boto3** | **`>=1.45.7,<2`** | M6 | 按 `asset_id` 临时从云主机 **RustFS** 读取多模态凭证字节供视觉定损单次调用（强制 `addressing_style: 'path'` + `s3v4`），严禁将图片字节写入 LangGraph State 或检查点 |
| **pymilvus** | **`>=2.6.17,<2.7`** | M3.2 | **强对齐云主机 Milvus `v2.6.27`**（官推 SDK 次版本与服务端严格匹配）；同时彻底避开曾发生供应链安全事件的已下架 `3.0.6` 版本 |
| **langgraph / postgres saver** | `langgraph>=1.3.4,<2`<br>`langgraph-checkpoint-postgres>=3.2.0,<4` | M6 | 原生持久化状态图引擎（`StateGraph`、`interrupt()`、`Command(resume=...)`、`stream_mode="custom"` 与 `AsyncPostgresSaver`）；连接池强制 `options="-c search_path=langgraph,public"` |
| **mcp (Python SDK)** | **`>=2.3.0,<3`** | M6 | 原生实现 **MCP `2026-07-28` 无状态 Streamable HTTP**，与 Java 侧 Spring AI `2.1.1` 无缝对齐 |
| **OpenTelemetry (Python)** | `opentelemetry-sdk>=1.46.2,<2`<br>`opentelemetry-exporter-otlp-proto-http>=1.46.2,<2`<br>`opentelemetry-instrumentation-fastapi>=0.67b2` | M2.2 / M7 | 与 Java 统一走纯标准 OTLP/HTTP（代码显式传 `endpoint` 时须写全 `/api/public/otel/v1/traces`，携带 `x-langfuse-ingestion-version: 4`）+ W3C `traceparent`，按 GenAI 语义规范（`gen_ai.*`）精准埋点，不引入 Langfuse 私有 SDK |
| **pytest / pytest-asyncio / ruff** | `pytest>=9.2.0,<10`<br>`pytest-asyncio>=1.5.0,<2`<br>`ruff>=0.17.8,<0.18` | M0 起 | 单元测试、三层自动化 Eval 回归门禁（支持 `--tier smoke|full`）与代码静态检查 |

---

## 四、白盒原理透视台前端（`platform/workbench/`，M3 起解锁）

定位为**极简开发调试控制面**（不引入重型中后台框架与冗余报表图表库）：历史 Trace 瀑布图、Token 趋势与成本报表交由内网 Langfuse v4 承载，透视台专注实时交互控制（对话、传图、HITL 审批、`baseline/hardened` 开关、实时检索/PII 对比、断网续传与攻防重放）。

| 组件 | 锁定版本范围（核实基准） | 选型评估与安全说明 |
| :--- | :--- | :--- |
| **React / React DOM** | `^19.3.1` | 轻量单页应用（不引入 SSR 与重型中后台脚手架） |
| **Vite** | **`^8.4.5`（安全底线 `>=8.3.7`）** | 必须不低于 `8.3.7` 以规避已披露的 dev-server 高危漏洞；M3～M4 代理至 `18000`，M6 仅切换代理端口至 `JavaGW` `18080` |
| **Tailwind CSS** | `^4.3.5` + `@tailwindcss/vite` | CSS-first 零配置文件模式（仅需 `@import "tailwindcss";`） |
| **TypeScript** | `~5.9` | 成熟稳定，与 Vite 8 + React 19 + Tailwind v4 生态插件零兼容折腾（透视台为轻量调试面，不引入 TS 7.1 原生重写版避开插件磨合坑） |

---

## 五、云主机中间件与内网可观测平台

| 服务 | 状态与实测/锁定版本 | 关键内核/扩展能力 | 隔离与接入约定 |
| :--- | :--- | :--- | :--- |
| **ParadeDB** | **云主机已运行**：`paradedb/paradedb:0.28.3-pg18` | **PostgreSQL `18.7`**（原生 `uuidv7()`、AIO 异步 I/O）<br>`pg_search` **`0.28.3`**（声明式 `USING bm25` + `pdb.jieba`）<br>`pgvector` **`0.8.7`**（`hnsw.iterative_scan`） | 弃用浮动标签 `latest-pg17`；**PG 18 容器数据卷已调整挂载至 `/var/lib/postgresql`**（非旧版 `/var/lib/postgresql/data`）；`agent_lab` 库内已就绪 `biz` / `agent` / `langgraph` 三 Schema |
| **Redis** | **云主机已运行**：`redis:8.10.2` | Redis 8 GA，原生支持 Streams、分布式锁与高性能键值存储 | 因云主机实例为多项目共用，强制通过 **`AGENT_LAB_REDIS_DB`**（独立 DB 编号，默认 `5`）+ **`agent_lab:` Key 前缀**双重隔离，严禁执行 `FLUSH*` |
| **Milvus（M3.2）** | **云主机已运行**：`milvusdb/milvus:v2.6.27`（Standalone） | Storage V2、原生中文 BM25 Function（`jieba`）、稠密/稀疏 `hybrid_search` + RRF、标量前置 ACL、**原生 FunctionScore（新旧政策时间衰减）** | 已从 2.5.27 干净重建至 v2.6.27；M3.2 新建独立逻辑库 `agent_lab`，不触碰 `default` 库；Python 客户端严格锁定 `pymilvus>=2.6.17,<2.7` |
| **RustFS（M6）** | **云主机已运行**：RustFS（S3 兼容对象存储） | 高性能 S3 兼容存储、AWS Signature V4、Path-Style 寻址与预签名 URL | 新建独立 Bucket `agent-lab` 存放售后破损商品图与快递面单凭证；Java（AWS SDK v2）与 Python（`boto3`）双端强制开启 Path-Style；通过 `AGENT_LAB_S3_*` 统一配置 |
| **Langfuse** | **内网自建（M2.2 前就绪）**：锁定 **Langfuse `v4`**（`LANGFUSE_IMAGE_TAG=4`，`>= v4.103.0`） | Observations-first + ClickHouse 实时架构；纯标准 OTLP/HTTP 接入（`/api/public/otel/v1/traces`） | 独立内网部署，不与现有云主机争抢内存；OTLP 导出统一携带 `Authorization: Bearer <secret_key>`、`langfuse-project-id` 与 `x-langfuse-ingestion-version: 4`；双栈统一经 `AGENT_LAB_LANGFUSE_*` 映射接入（无需 `PUBLIC_KEY`） |

---

## 六、阿里云百炼模型基线（全线锁定 5 个模型 · 已实测放行）

| 能力维度 | 锁定模型 | 接入协议与实测基线配置 |
| :--- | :--- | :--- |
| **对话与多模态视觉** | `qwen3.8-flash`（轻量高速 + 视觉）<br>`qwen3.7-plus`（均衡主力 + 视觉 + M9 中档）<br>`qwen4-max`（旗舰裁决 + 高精视觉 + Eval 裁判） | `/compatible-mode/v1`（`Chat Completions`）；三款均已实测原生支持视觉，且兼容 `enable_thinking=true/false` 搭配 `tool_choice="required"` 与强 JSON Schema（因 `qwen3.7-plus` 强 Schema 开思考延迟显著放大，强制工具与强 Schema 仍默认 `false`）；多轮历史不回填上轮 `reasoning_content` |
| **文本向量（Embedding）** | `qwen3.7-text-embedding`（128K 上下文） | `/compatible-mode/v1/embeddings`；实测原生默认即 `1024` 维 |
| **检索重排（Rerank）** | `qwen3.7-text-rerank` | `/compatible-api/v1/reranks`；实测支持 `instruct` 指令，通过 `httpx` 单一协议直连 |

---

## 七、跨栈兼容性硬红线速查

1. **MCP 协议双端对齐**：Java `Spring AI 2.1.1`（`protocol: STATELESS` + `type: SYNC`）↔ Python `mcp>=2.3.0,<3`，统一跑通 `MCP 2026-07-28` 无状态 Streamable HTTP，并确保虚拟线程下 `SecurityContextHolder` 零丢失。
2. **Langfuse v4 OTLP 对齐**：锁定内网 **Langfuse Server v4（`>= v4.103.0`）**，Python 与 Java 代码/配置直传端点须写全 `/api/public/otel/v1/traces`（禁用全局 `OTEL_*` 环境变量时不会自动拼接 `/v1/traces`），并显式携带 `x-langfuse-ingestion-version: 4` 与 W3C `traceparent`；Java 侧使用 Spring Boot 4 原生 `management.opentelemetry.tracing.export.otlp.*` 属性前缀。
3. **LLM 调用层分层对齐**：M2 `labs/01-mini-agent/` 用纯 `httpx`；M3～M9 `platform/python-agent/` 用 `openai>=3.76.1,<4`（注意底层为 `httpx2`，自定义传输使用 `DefaultAsyncHttpx2Client`）+ 原生 `langgraph>=1.3.4,<2`，禁用重型 `langchain` 业务封装。
4. **Milvus 客户端与 RustFS S3 对齐**：云主机 Milvus 锁定 `v2.6.27` 搭配 `pymilvus>=2.6.17,<2.7`；云主机 RustFS 双端强制开启 Path-Style 与 `s3v4`。
5. **PostgreSQL 18、Windows 异步与跨公网保活约束**：`paradedb/paradedb:0.28.3-pg18` 数据卷挂载点为 `/var/lib/postgresql`；Windows 下 Python 异步统一采用 **`SelectorEventLoop` 工厂模式**（Uvicorn `--loop` 工厂 + `pytest-asyncio` loop factory）；LangGraph 连接池强制 `-c search_path=langgraph,public`；双栈连接远端云主机数据库与缓存均开启 TCP keepalive / 空闲探测。
6. **`.env.local` 跨栈与 Bash 脚本换行约束**：根目录 `.env.local` 严格遵守纯 `KEY=VALUE`（无 `export`、无行尾注释、不加外层引号、避免反斜杠转义），由 Python `pydantic-settings` 与 Java `spring.config.import: optional:file:./.env.local[.properties],optional:file:../../.env.local[.properties]` 共用；全部 `.sh` 脚本由 `.gitattributes` 锁定 `eol=lf` 供 Git Bash 执行。
