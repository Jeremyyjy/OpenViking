# OpenViking Code Wiki

> **OpenViking** — 面向 AI Agent 的开源上下文数据库（Context Database），由字节跳动火山引擎团队开发。
> 本文档基于源码深度分析，覆盖项目架构、模块职责、关键类与函数、依赖关系及运行方式。

---

## 目录

1. [项目概述](#1-项目概述)
2. [整体架构](#2-整体架构)
3. [技术栈与依赖关系](#3-技术栈与依赖关系)
4. [目录结构](#4-目录结构)
5. [核心模块详解](#5-核心模块详解)
   - 5.1 [Server 层 (openviking/server)](#51-server-层)
   - 5.2 [Service 层 (openviking/service)](#52-service-层)
   - 5.3 [Session 会话管理 (openviking/session)](#53-session-会话管理)
   - 5.4 [Storage 存储层 (openviking/storage)](#54-storage-存储层)
   - 5.5 [Retrieve 检索层 (openviking/retrieve)](#55-retrieve-检索层)
   - 5.6 [Parse 解析层 (openviking/parse)](#56-parse-解析层)
   - 5.7 [Core 核心抽象 (openviking/core)](#57-core-核心抽象)
   - 5.8 [CLI 命令行 (openviking_cli)](#58-cli-命令行)
   - 5.9 [Client SDK (openviking/client)](#59-client-sdk)
   - 5.10 [VikingBot (bot/vikingbot)](#510-vikingbot)
   - 5.11 [Rust 组件 (crates)](#511-rust-组件)
   - 5.12 [C++ 原生扩展 (src)](#512-c-原生扩展)
6. [辅助模块](#6-辅助模块)
7. [关键数据流](#7-关键数据流)
8. [项目构建与运行](#8-项目构建与运行)
9. [测试体系](#9-测试体系)
10. [部署方案](#10-部署方案)

---

## 1. 项目概述

OpenViking 是一个专为 AI Agent 设计的开源上下文数据库，解决 Agent 开发中面临的上下文碎片化、Token 消耗大、检索效果差、不可观测、记忆无法迭代等核心痛点。

### 五大核心概念

| 概念 | 解决的问题 | 实现方式 |
|------|-----------|---------|
| 文件系统管理范式 | 上下文碎片化 | 基于 `viking://` 协议的虚拟文件系统统一管理记忆、资源和技能 |
| 分层上下文加载 | Token 消耗大 | L0(摘要)/L1(概览)/L2(详情) 三级结构，按需加载 |
| 目录递归检索 | 检索效果差 | 意图分析 → 向量定位 → 目录递归 → 结果聚合 |
| 可视化检索轨迹 | 不可观测 | 层级目录结构 + 检索轨迹完整保留 |
| 自动会话管理 | 记忆无法迭代 | 会话压缩 → 记忆提取 → 长期记忆更新 |

### 许可证

- 主项目: AGPLv3
- `crates/ov_cli`: Apache 2.0
- `examples`: Apache 2.0
- 第三方库: 各自原始许可证

---

## 2. 整体架构

```
┌─────────────────────────────────────────────────────────────────┐
│                        Client Layer                              │
│  ┌──────────┐  ┌──────────────┐  ┌───────────────────────────┐ │
│  │ Rust CLI │  │ Python SDK   │  │ MCP / OpenClaw / Claude   │ │
│  │   (ov)   │  │ (Sync/Async) │  │ Plugin Integrations       │ │
│  └────┬─────┘  └──────┬───────┘  └────────────┬──────────────┘ │
│       │               │                        │                │
└───────┼───────────────┼────────────────────────┼────────────────┘
        │  HTTP API     │                        │
┌───────▼───────────────▼────────────────────────▼────────────────┐
│                     HTTP Server (FastAPI)                        │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────────┐  │
│  │   Auth   │ │  Routers │ │  OAuth   │ │  MCP Endpoint    │  │
│  │ Middleware│ │ (17个)   │ │  2.1     │ │  (5 tools)       │  │
│  └──────────┘ └──────────┘ └──────────┘ └──────────────────┘  │
└────────────────────────┬───────────────────────────────────────┘
                         │
┌────────────────────────▼───────────────────────────────────────┐
│                    Service Layer                                 │
│  ┌────────────┐ ┌──────────┐ ┌──────────┐ ┌────────────────┐  │
│  │OpenViking  │ │ Session  │ │ Search   │ │ Resource       │  │
│  │ Service    │ │ Service  │ │ Service  │ │ Service        │  │
│  │ (核心编排) │ │          │ │          │ │                │  │
│  └─────┬──────┘ └────┬─────┘ └────┬─────┘ └───────┬────────┘  │
│        │             │            │                │            │
│  ┌─────▼──────┐ ┌────▼─────┐ ┌───▼──────┐ ┌──────▼────────┐  │
│  │ FS Service │ │ Relation │ │ Pack     │ │ Debug Service │  │
│  │            │ │ Service  │ │ Service  │ │               │  │
│  └────────────┘ └──────────┘ └──────────┘ └───────────────┘  │
└────────────────────────┬───────────────────────────────────────┘
                         │
┌────────────────────────▼───────────────────────────────────────┐
│                  Core & Session Layer                            │
│  ┌────────────┐ ┌──────────────┐ ┌──────────────────────────┐ │
│  │  VikingFS  │ │   Session    │ │  SessionCompressor       │ │
│  │ (虚拟FS)   │ │  Manager     │ │  + MemoryExtractor       │ │
│  └─────┬──────┘ └──────┬───────┘ └──────────────────────────┘ │
│        │               │                                        │
│  ┌─────▼──────┐ ┌──────▼───────┐ ┌──────────────────────────┐ │
│  │ Namespace  │ │  Message     │ │  Working Memory (WM v2)  │ │
│  │  & URI     │ │  (role+parts)│ │  7-Section Document      │ │
│  └────────────┘ └──────────────┘ └──────────────────────────┘ │
└────────────────────────┬───────────────────────────────────────┘
                         │
┌────────────────────────▼───────────────────────────────────────┐
│                   Storage & Retrieval Layer                      │
│  ┌──────────────┐ ┌──────────────┐ ┌────────────────────────┐ │
│  │ VikingDB     │ │ Hierarchical │ │  RAGFS (Rust)          │ │
│  │ Manager      │ │ Retriever    │ │  文件系统后端           │ │
│  │ (向量+队列)  │ │ (递归检索)   │ │                        │ │
│  └──────┬───────┘ └──────────────┘ └────────────────────────┘ │
│         │                                                       │
│  ┌──────▼───────┐ ┌──────────────┐ ┌────────────────────────┐ │
│  │ Vector Index │ │ QueueManager │ │  LockManager           │ │
│  │ Backend      │ │ (嵌入/语义)  │ │  (分布式锁)            │ │
│  └──────────────┘ └──────────────┘ └────────────────────────┘ │
└────────────────────────┬───────────────────────────────────────┘
                         │
┌────────────────────────▼───────────────────────────────────────┐
│               Infrastructure Layer                               │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────────┐ │
│  │ Embedder │ │   VLM    │ │ Telemetry│ │  Crypto/Privacy  │ │
│  │ (多供应商)│ │ (多供应商)│ │ (OTel)   │ │  (AES-GCM)       │ │
│  └──────────┘ └──────────┘ └──────────┘ └──────────────────┘ │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────────┐ │
│  │ Parse    │ │ Metrics  │ │ Console  │ │  C++ Engine      │ │
│  │ (多格式) │ │ (Prom)   │ │ (Web UI) │ │  (向量索引/KV)   │ │
│  └──────────┘ └──────────┘ └──────────┘ └──────────────────┘ │
└───────────────────────────────────────────────────────────────┘
```

---

## 3. 技术栈与依赖关系

### 核心技术栈

| 层次 | 技术 | 说明 |
|------|------|------|
| 主语言 | Python 3.10+ | 核心业务逻辑 |
| CLI | Rust | 高性能命令行工具 |
| 文件系统后端 | Rust (RAGFS) | RAG 专用文件系统 |
| 向量引擎 | C++ (CMake) | 高性能向量索引与 KV 存储 |
| Web 框架 | FastAPI + Uvicorn | HTTP 服务器 |
| 数据验证 | Pydantic v2 | 请求/响应模型 |
| 异步运行时 | asyncio | 全异步 I/O |
| 构建 | setuptools + CMake + maturin + Cargo | 多语言混合构建 |

### 关键 Python 依赖

| 依赖 | 用途 |
|------|------|
| `fastapi` / `uvicorn` | HTTP 服务器 |
| `pydantic` | 数据模型与验证 |
| `httpx` | 异步 HTTP 客户端 |
| `openai` / `litellm` | LLM/VLM 调用 |
| `volcengine-python-sdk` | 火山引擎模型服务 |
| `tree-sitter` (+ 多语言绑定) | 代码 AST 解析 |
| `pdfplumber` / `python-docx` / `python-pptx` | 文档解析 |
| `opentelemetry-*` | 可观测性 |
| `cryptography` / `argon2-cffi` | 加密与密钥哈希 |
| `mcp` | Model Context Protocol |
| `apscheduler` | 定时任务调度 |
| `jinja2` | Prompt 模板渲染 |

### 第三方 C/C++ 库

| 库 | 用途 |
|------|------|
| `leveldb-1.23` | KV 持久化存储 |
| `rapidjson` | 高性能 JSON 解析 |
| `croaring` | 位图索引 (CRoaring) |
| `spdlog-1.14.1` | 高性能日志 |
| `krl` | 排序算法 |

---

## 4. 目录结构

```
openviking/                    # 核心 Python 包
├── server/                    # HTTP 服务器 (FastAPI)
├── service/                   # 业务逻辑服务层
├── session/                   # 会话管理与记忆提取
├── storage/                   # 存储层 (VikingFS, VikingDB, 向量索引)
├── retrieve/                  # 层级检索引擎
├── parse/                     # 文档解析器
├── core/                      # 核心抽象 (URI, 命名空间, 上下文)
├── models/                    # 模型定义 (Embedder, VLM, Rerank)
├── message/                   # 消息类型 (Message, Part)
├── crypto/                    # 加密模块 (AES-GCM)
├── privacy/                   # 隐私保护
├── prompts/                   # Prompt 模板管理
├── telemetry/                 # 遥测与追踪
├── metrics/                   # Prometheus 指标
├── observability/             # 可观测性中间件
├── resource/                  # 资源监控 (Watch)
├── pyagfs/                    # Python AGFS 客户端
├── console/                   # Web 控制台
├── integrations/              # 外部集成
├── eval/                      # 评估框架
├── utils/                     # 工具函数
├── client.py / async_client.py / sync_client.py  # 客户端 SDK
└── client/                    # 客户端子模块 (local, session)

openviking_cli/                # CLI 工具包
├── client/                    # HTTP 客户端
├── retrieve/                  # 检索类型定义
├── session/                   # 用户标识
├── utils/                     # 配置、日志、LLM 工具
├── doctor.py                  # 环境诊断
├── setup_wizard.py            # 交互式配置向导
├── server_bootstrap.py        # 服务器启动入口
└── rust_cli.py                # Rust CLI 包装器

bot/vikingbot/                 # VikingBot AI Agent 框架
├── __main__.py                # 入口点
└── ...                        # Agent、Provider、Skills 等

crates/                        # Rust 组件
├── ov_cli/                    # Rust CLI (ov 命令)
├── ragfs/                     # RAG 文件系统核心
└── ragfs-python/              # RAGFS Python 绑定 (maturin)

src/                           # C++ 原生扩展
├── index/                     # 向量索引引擎
├── store/                     # KV 存储 (持久化 + 易失)
├── common/                    # 通用工具 (日志、JSON、字符串)
└── abi3_engine_backend.cpp    # Python abi3 入口

tests/                         # 测试套件
├── server/                    # API 测试
├── service/                   # 服务层测试
├── session/                   # 会话测试
├── storage/                   # 存储层测试
├── integration/               # 集成测试
├── unit/                      # 单元测试
├── vectordb/                  # 向量数据库测试
└── ...

examples/                      # 示例与插件
├── openclaw-plugin/           # OpenClaw 上下文插件
├── claude-code-memory-plugin/ # Claude Code 记忆插件
├── opencode-memory-plugin/    # OpenCode 记忆插件
├── codex-memory-plugin/       # Codex 记忆插件
├── basic-usage/               # 基础用法示例
├── cloud/                     # 云端示例
├── multi_tenant/              # 多租户示例
└── k8s-helm/                  # Kubernetes Helm 部署

third_party/                   # 第三方 C/C++ 库
docs/                          # VitePress 文档站
benchmark/                     # 性能基准测试
deploy/                        # 部署配置 (Helm)
docker/                        # Docker 相关文件
build_support/                 # 构建支持 (版本管理, x86 profiles)
```

---

## 5. 核心模块详解

### 5.1 Server 层

**路径**: [openviking/server/](file:///workspace/openviking/server/)

HTTP 服务器层，基于 FastAPI 构建，提供 RESTful API 和 MCP 端点。

#### 关键文件与类

| 文件 | 关键类/函数 | 职责 |
|------|------------|------|
| `app.py` | `create_app()` | 创建 FastAPI 应用实例，注册路由、中间件、异常处理、OAuth、MCP 端点 |
| `config.py` | `ServerConfig` | 服务器配置模型（host, port, auth_mode, encryption 等） |
| `auth.py` | `resolve_identity()`, `get_request_context()` | 认证中间件：API Key / OAuth 2.1 / Trusted / Dev 模式 |
| `identity.py` | `Role`, `AuthMode`, `ResolvedIdentity`, `RequestContext` | 身份与角色定义（ROOT/ADMIN/USER） |
| `models.py` | `Response`, `ErrorInfo`, `ERROR_CODE_TO_HTTP_STATUS` | 统一 API 响应模型与错误码映射 |
| `mcp_endpoint.py` | `create_mcp_app()` | MCP 协议端点（search, read, store, forget, health 5 个工具） |
| `dependencies.py` | `set_service()` | FastAPI 依赖注入：设置全局 Service 实例 |
| `error_mapping.py` | `map_exception()` | 异常到 API 错误码的映射 |

#### API 路由 (17 个 Router)

| Router | 路径前缀 | 功能 |
|--------|---------|------|
| `system_router` | `/api/v1/system` | 系统状态、健康检查 |
| `admin_router` | `/api/v1/admin` | 管理员操作（账户、用户、角色） |
| `resources_router` | `/api/v1/resources` | 资源管理（添加、删除、列表） |
| `filesystem_router` | `/api/v1/fs` | 文件系统操作（ls, tree, read, write, mkdir, rm, mv） |
| `content_router` | `/api/v1/content` | 内容读写与重建索引 |
| `search_router` | `/api/v1/search` | 语义搜索 |
| `relations_router` | `/api/v1/relations` | 关系管理 |
| `sessions_router` | `/api/v1/sessions` | 会话管理（创建、提交、上下文获取） |
| `stats_router` | `/api/v1/stats` | 统计信息 |
| `pack_router` | `/api/v1/pack` | 打包/导入 |
| `debug_router` | `/api/v1/debug` | 调试端点 |
| `observer_router` | `/api/v1/observer` | 观测端点 |
| `metrics_router` | `/api/v1/metrics` | Prometheus 指标 |
| `tasks_router` | `/api/v1/tasks` | 异步任务追踪 |
| `webdav_router` | `/api/v1/webdav` | WebDAV 协议支持 |
| `privacy_configs_router` | `/api/v1/privacy` | 隐私配置 |
| `bot_router` | `/bot/v1` | VikingBot 代理 |

#### 认证模式

```python
class AuthMode(str, Enum):
    API_KEY = "api_key"    # API Key 认证（root_api_key + 用户密钥）
    TRUSTED = "trusted"    # 信任模式（依赖网关注入身份头）
    DEV = "dev"            # 开发模式（仅限 localhost，无需认证）
```

#### 中间件链

```
请求 → CORS → HTTP Observability (metrics/tracing) → Header Logging → Timing → 路由处理
```

---

### 5.2 Service 层

**路径**: [openviking/service/](file:///workspace/openviking/service/)

业务逻辑服务层，封装核心业务操作，供 Server 层路由调用。

#### OpenVikingService (核心编排器)

**路径**: [openviking/service/core.py](file:///workspace/openviking/service/core.py)

```python
class OpenVikingService:
    """主服务类，组合所有子服务并管理基础设施生命周期"""
```

**核心职责**:
- 初始化所有基础设施（VikingFS, VikingDB, Embedder, LockManager, QueueManager）
- 管理子服务生命周期（FSService, SessionService, SearchService 等）
- 提供重索引 (`reindex()`) 和一致性检查 (`check_consistency()`) 功能

**初始化流程**:
1. 加载配置 → 初始化存储（AGFS, QueueManager, VikingDB, LockManager）
2. 初始化 Embedder → `initialize()` 异步初始化
3. 加密模块引导 → 创建 VikingFS → 启动队列工作器
4. 初始化目录结构 → 创建处理器（Resource, Skill, SessionCompressor）
5. 启动 LockManager → 启动 WatchScheduler → 连接子服务依赖

**暴露的子服务属性**:
- `fs` → FSService
- `sessions` → SessionService
- `search` → SearchService
- `resources` → ResourceService
- `relations` → RelationService
- `pack` → PackService
- `debug` → DebugService
- `privacy_configs` → UserPrivacyConfigService

#### 子服务一览

| 服务 | 文件 | 职责 |
|------|------|------|
| `FSService` | `fs_service.py` | 文件系统操作封装（ls, tree, read, write, mkdir, rm, mv, grep） |
| `SessionService` | `session_service.py` | 会话生命周期管理（创建、加载、提交、上下文组装） |
| `SearchService` | `search_service.py` | 语义搜索（调用 HierarchicalRetriever） |
| `ResourceService` | `resource_service.py` | 资源管理（添加、删除、监控、重索引） |
| `RelationService` | `relation_service.py` | 关系管理（link, unlink, 查询关系图） |
| `PackService` | `pack_service.py` | 打包与导入（ovpack 格式） |
| `DebugService` | `debug_service.py` | 调试信息（配置、存储状态） |
| `ReindexExecutor` | `reindex_executor.py` | 重索引执行器（向量/语义/全量） |

---

### 5.3 Session 会话管理

**路径**: [openviking/session/](file:///workspace/openviking/session/)

会话是 OpenViking 的核心概念之一，负责对话消息管理、压缩归档和记忆提取。

#### Session 类

**路径**: [openviking/session/session.py](file:///workspace/openviking/session/session.py)

```python
class Session:
    """会话管理类 - Message = role + parts"""
```

**关键数据结构**:

| 类 | 职责 |
|----|------|
| `Session` | 会话主类，管理消息、压缩、提交、记忆提取 |
| `SessionMeta` | 会话元数据（参与者、Token 用量、记忆提取统计） |
| `SessionCompression` | 压缩信息（摘要、原始/压缩消息数、压缩索引） |
| `SessionStats` | 会话统计（轮次、Token、压缩次数） |
| `Usage` | 使用记录（URI、类型、贡献度） |

**核心方法**:

| 方法 | 说明 |
|------|------|
| `add_message(role, parts)` | 添加消息，维护 pending_tokens 滑动窗口 |
| `commit_async(keep_recent_count)` | 异步提交：Phase1 归档（PathLock 保护）+ Phase2 记忆提取（后台） |
| `get_session_context(token_budget)` | 组装会话上下文（最新归档概览 + 活跃消息） |
| `get_context_for_search(query)` | 获取搜索用上下文（意图分析） |
| `used(contexts, skill)` | 记录实际使用的上下文和技能 |

**提交 (Commit) 两阶段流程**:

```
Phase 1 (同步，PathLock 保护):
  1. 检查消息是否为空
  2. 检查是否有阻塞的失败归档
  3. 获取分布式文件锁
  4. 按 keep_recent_count 分割消息
  5. 写入保留消息到 messages.jsonl
  6. 释放锁
  7. 写入原始归档 (archive_NNN/messages.jsonl)

Phase 2 (异步，后台任务):
  1. 等待前一个归档完成
  2. 并发执行:
     - 生成归档摘要 (Working Memory v2)
     - 提取用户长期记忆 (8 类别)
     - 提取 Agent 记忆
  3. 写入关系链接
  4. 更新 active_count
  5. 写入 .done 标记
```

#### Working Memory v2 (7 段式文档)

OpenViking 使用 7 段式 Working Memory 文档管理会话状态：

| 段落 | 说明 | 更新策略 |
|------|------|---------|
| Session Title | 会话标题 | 稳定性保护（拒绝零词义重叠的更新） |
| Current State | 当前状态 | 自由更新 |
| Task & Goals | 任务与目标 | 自由更新 |
| Key Facts & Decisions | 关键事实与决策 | 事实保留双重阈值保护（≥15% 条目率 + ≥70% 锚点覆盖率） |
| Files & Context | 文件与上下文 | 路径不可回退保护 |
| Errors & Corrections | 错误与修正 | 仅允许 APPEND |
| Open Issues | 待解决问题 | 静默丢弃恢复保护 |

#### SessionCompressor

**路径**: [openviking/session/compressor.py](file:///workspace/openviking/session/compressor.py)

```python
class SessionCompressor:
    """会话压缩器，负责从对话中提取长期记忆"""
```

**依赖组件**:
- `MemoryExtractor` — 8 类别记忆提取（profile, preferences, entities, events, cases, patterns, tools, skills）
- `MemoryDeduplicator` — LLM 驱动的记忆去重（CREATE / MERGE / DELETE / SKIP）

#### 记忆提取类别

| 类别 | 说明 |
|------|------|
| `PROFILE` | 用户画像（姓名、职业等） |
| `PREFERENCES` | 用户偏好（风格、习惯等） |
| `ENTITIES` | 实体信息（人名、项目等） |
| `EVENTS` | 事件记录 |
| `CASES` | 案例与经验 |
| `PATTERNS` | 行为模式 |
| `TOOLS` | 工具使用经验 |
| `SKILLS` | 技能知识 |

---

### 5.4 Storage 存储层

**路径**: [openviking/storage/](file:///workspace/openviking/storage/)

存储层是 OpenViking 的核心基础设施，提供虚拟文件系统、向量数据库、队列管理、分布式锁等能力。

#### VikingFS (虚拟文件系统)

**路径**: [openviking/storage/viking_fs.py](file:///workspace/openviking/storage/viking_fs.py)

```python
class VikingFS:
    """OpenViking 文件系统抽象层

    封装 AGFSClient，提供基于 Viking URI 的文件操作接口
    - URI 转换 (viking:// <-> /local/)
    - L0/L1 读取 (.abstract.md, .overview.md)
    - 关系管理 (.relations.json)
    - 语义搜索 (向量检索 + rerank)
    - 向量同步 (rm/mv 时同步向量存储)
    """
```

**核心方法**:

| 方法 | 说明 |
|------|------|
| `ls(uri)` | 列出目录内容 |
| `tree(uri)` | 递归目录树 |
| `read_file(uri)` | 读取文件内容 |
| `write_file(uri, content)` | 写入文件 |
| `append_file(uri, content)` | 追加内容 |
| `mkdir(uri)` | 创建目录 |
| `rm(uri)` | 删除（同步清理向量） |
| `mv(src, dst)` | 移动（同步迁移向量） |
| `stat(uri)` | 获取文件元信息 |
| `grep(pattern, uri)` | 内容搜索 |
| `link(src, dst)` | 创建关系 |
| `unlink(src, dst)` | 删除关系 |

#### VikingDBManager

**路径**: [openviking/storage/vikingdb_manager.py](file:///workspace/openviking/storage/vikingdb_manager.py)

```python
class VikingDBManager(VikingVectorIndexBackend):
    """扩展 VikingVectorIndexBackend，增加队列管理能力"""
```

继承自 `VikingVectorIndexBackend`，额外提供：
- 队列管理器集成
- 嵌入队列集成
- 后台处理能力
- 优雅关闭标记 (`mark_closing()`)

#### QueueManager

**路径**: `openviking/storage/queuefs/queue_manager.py`

管理嵌入队列和语义处理队列，协调异步向量化和语义生成。

#### LockManager

**路径**: `openviking/storage/transaction/`

基于 RAGFS 的分布式文件锁系统，支持：
- PathLock（路径级锁）
- 可重入锁
- 锁过期与staleness检测
- Redo Log（故障恢复）

#### Collection Schemas

**路径**: [openviking/storage/collection_schemas.py](file:///workspace/openviking/storage/collection_schemas.py)

定义向量数据库的集合模式（context collection），管理向量索引的创建与初始化。

---

### 5.5 Retrieve 检索层

**路径**: [openviking/retrieve/](file:///workspace/openviking/retrieve/)

#### HierarchicalRetriever

**路径**: [openviking/retrieve/hierarchical_retriever.py](file:///workspace/openviking/retrieve/hierarchical_retriever.py)

```python
class HierarchicalRetriever:
    """层级检索器，支持 dense 和 sparse 向量"""
```

**检索策略 — 目录递归检索**:

```
1. 意图分析 → 生成多个检索条件 (TypedQuery)
2. 全局向量检索 → 定位高分目录 (GLOBAL_SEARCH_TOPK=10)
3. 目录内二次检索 → 更新候选集
4. 递归下钻子目录 → 逐层精化
5. Rerank 重排序 → 最终结果聚合
```

**关键参数**:

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `MAX_CONVERGENCE_ROUNDS` | 3 | 收敛轮次上限 |
| `MAX_RELATIONS` | 5 | 每个资源最大关系数 |
| `DIRECTORY_DOMINANCE_RATIO` | 1.2 | 目录得分需超过子项得分的比率 |
| `GLOBAL_SEARCH_TOPK` | 10 | 全局检索候选数 |

**检索模式**:

| 模式 | 说明 |
|------|------|
| `THINKING` | 深度思考模式，完整递归检索 |
| `QUICK` | 快速模式，减少检索轮次 |

#### 辅助模块

| 文件 | 职责 |
|------|------|
| `intent_analyzer.py` | 意图分析，生成多维度检索条件 |
| `memory_lifecycle.py` | 记忆热度评分 (`hotness_score`) |
| `retrieval_stats.py` | 检索统计收集器 |

---

### 5.6 Parse 解析层

**路径**: [openviking/parse/](file:///workspace/openviking/parse/)

#### TreeBuilder

**路径**: [openviking/parse/tree_builder.py](file:///workspace/openviking/parse/tree_builder.py)

```python
class TreeBuilder:
    """从解析后的文档构建 OpenViking 上下文树 (v5.0)

    v5.0 架构:
    1. Parser: 解析 + 在临时 VikingFS 创建目录结构（无 LLM 调用）
    2. TreeBuilder: 移动到 AGFS + 入队 SemanticQueue + 创建 Resources
    3. SemanticProcessor: 异步生成 L0/L1 + 向量化
    """
```

#### 解析器架构

| 文件 | 职责 |
|------|------|
| `base.py` | 解析器基类 |
| `converter.py` | 格式转换器 |
| `custom.py` | 自定义解析器 |
| `directory_scan.py` | 目录扫描 |
| `gitignore.py` | .gitignore 规则处理 |
| `registry.py` | 解析器注册表 |
| `vlm.py` | VLM 驱动的视觉解析 |

**支持的文档格式**: PDF, Word, PowerPoint, Excel, Markdown, HTML, 图片 (OCR/VLM), 代码 (tree-sitter AST), 电子书 (ePub)

---

### 5.7 Core 核心抽象

**路径**: [openviking/core/](file:///workspace/openviking/core/)

| 文件 | 关键类/函数 | 职责 |
|------|------------|------|
| `namespace.py` | `canonicalize_uri()`, `classify_uri()`, `ResolvedNamespace`, `UriClassification` | Viking URI 规范化与分类（resources/user/agent/session） |
| `context.py` | `Context` | 上下文对象定义（L0/L1/L2 内容、向量化策略） |
| `directories.py` | `DirectoryInitializer` | 预设目录初始化 |
| `building_tree.py` | `BuildingTree` | 构建中的目录树 |
| `mcp_converter.py` | — | MCP 协议转换 |
| `path_variables.py` | — | 路径变量解析 |
| `skill_loader.py` | — | 技能加载器 |
| `uri_validation.py` | — | URI 验证 |

#### Viking URI 体系

```
viking://
├── resources/{account}/{user}/...     # 资源：项目文档、代码仓库、网页等
├── user/{account}/{user}/memories/... # 用户：个人偏好、习惯等
└── agent/{account}/{user}/{agent}/... # Agent：技能、指令、任务记忆等
    ├── skills/
    ├── memories/
    └── instructions/
```

---

### 5.8 CLI 命令行

**路径**: [openviking_cli/](file:///workspace/openviking_cli/)

#### 入口点

| 命令 | 入口 | 说明 |
|------|------|------|
| `ov` | `openviking_cli.rust_cli:main` | Rust CLI 极简包装器，查找并执行 `ov` 二进制 |
| `openviking` | `openviking_cli.rust_cli:main` | 同 `ov` |
| `openviking-server` | `openviking_cli.server_bootstrap:main` | 服务器启动入口 |
| `vikingbot` | `vikingbot.cli.commands:app` | VikingBot CLI |

#### Rust CLI 包装器

**路径**: [openviking_cli/rust_cli.py](file:///workspace/openviking_cli/rust_cli.py)

查找 `ov` 二进制的优先级：
1. Python-native 子命令（如 `doctor`）
2. `./target/release/ov`（开发环境）
3. Wheel 自带 `{package_dir}/openviking/bin/ov`
4. PATH 查找系统全局安装

#### 服务器启动流程

**路径**: [openviking_cli/server_bootstrap.py](file:///workspace/openviking_cli/server_bootstrap.py)

```
openviking-server [init|doctor|serve]
  ├── init    → setup_wizard.main()   # 交互式配置向导
  ├── doctor  → doctor.main()         # 环境诊断
  └── (serve) → server.bootstrap.main()  # 启动 HTTP 服务器
```

#### 关键 CLI 模块

| 文件 | 职责 |
|------|------|
| `doctor.py` | 环境诊断（Python 版本、配置文件、模型连通性、磁盘空间） |
| `setup_wizard.py` | 交互式配置向导（检测 Ollama、推荐模型、生成 ov.conf） |
| `client/http.py` | 异步 HTTP 客户端 |
| `client/sync_http.py` | 同步 HTTP 客户端 |
| `utils/config/` | 配置加载与管理（ov.conf, ovcli.conf） |
| `utils/logger.py` | 日志与 OpenTelemetry 集成 |
| `session/user_id.py` | 用户标识 (account_id, user_id, agent_id) |

---

### 5.9 Client SDK

**路径**: [openviking/client.py](file:///workspace/openviking/client.py), [openviking/async_client.py](file:///workspace/openviking/async_client.py), [openviking/sync_client.py](file:///workspace/openviking/sync_client.py)

| 类 | 说明 |
|----|------|
| `AsyncOpenViking` | 异步客户端（直接操作本地服务） |
| `SyncOpenViking` | 同步客户端（直接操作本地服务） |
| `AsyncHTTPClient` | 异步 HTTP 客户端（远程服务器） |
| `SyncHTTPClient` | 同步 HTTP 客户端（远程服务器） |

**客户端子模块** (`openviking/client/`):

| 文件 | 职责 |
|------|------|
| `local.py` | 本地客户端实现 |
| `session.py` | 会话客户端 |

---

### 5.10 VikingBot

**路径**: [bot/vikingbot/](file:///workspace/bot/vikingbot/)

VikingBot 是基于 OpenViking 构建的 AI Agent 框架，支持多平台多模态交互。

**安装**: `pip install "openviking[bot]"`

**启动**: `openviking-server --with-bot` 或 `ov chat`

**可选扩展**:

| 扩展 | 安装 | 说明 |
|------|------|------|
| `bot-langfuse` | `pip install "openviking[bot-langfuse]"` | Langfuse 可观测性 |
| `bot-telegram` | `pip install "openviking[bot-telegram]"` | Telegram 机器人 |
| `bot-feishu` | `pip install "openviking[bot-feishu]"` | 飞书机器人 |
| `bot-dingtalk` | `pip install "openviking[bot-dingtalk]"` | 钉钉机器人 |
| `bot-slack` | `pip install "openviking[bot-slack]"` | Slack 机器人 |
| `bot-qq` | `pip install "openviking[bot-qq]"` | QQ 机器人 |
| `bot-sandbox` | `pip install "openviking[bot-sandbox]"` | 代码沙箱 |
| `bot-fuse` | `pip install "openviking[bot-fuse]"` | FUSE 文件系统挂载 |
| `bot-opencode` | `pip install "openviking[bot-opencode]"` | OpenCode 集成 |

---

### 5.11 Rust 组件

**路径**: [crates/](file:///workspace/crates/)

#### ov_cli

**路径**: [crates/ov_cli/](file:///workspace/crates/ov_cli/)

Rust 实现的高性能 CLI 工具，提供 `ov` 命令的所有子命令。

**安装方式**:
```bash
curl -fsSL https://raw.githubusercontent.com/volcengine/OpenViking/main/crates/ov_cli/install.sh | bash
# 或
cargo install --git https://github.com/volcengine/OpenViking ov_cli
```

#### ragfs

**路径**: [crates/ragfs/](file:///workspace/crates/ragfs/)

RAG 文件系统核心库，提供高性能的文件存储与检索能力。

#### ragfs-python

**路径**: [crates/ragfs-python/](file:///workspace/crates/ragfs-python/)

通过 maturin 构建的 RAGFS Python 绑定，生成 `ragfs_python.abi3.so` 共享库，打包到 `openviking/lib/` 目录。

---

### 5.12 C++ 原生扩展

**路径**: [src/](file:///workspace/src/)

C++ 实现的高性能向量索引引擎和 KV 存储，通过 CMake 构建为 Python abi3 扩展模块。

#### 模块结构

| 目录 | 文件 | 职责 |
|------|------|------|
| `index/` | `index_engine.cpp/h`, `index_manager.h`, `common_structs.h` | 向量索引引擎（ANN 搜索） |
| `store/` | `persist_store.cpp/h`, `volatile_store.cpp/h`, `kv_store.h`, `bytes_row.cpp/h` | KV 存储（持久化 + 易失性） |
| `common/` | `log_utils.cpp/h`, `json_utils.h`, `string_utils.h`, `io_utils.h`, `ann_utils.h`, `zip_sort.h` | 通用工具 |

#### 构建系统

- 使用 CMake 构建，支持多 x86 SIMD 变体（SSE/AVX/AVX2/AVX-512）
- 通过 `build_support/x86_profiles.py` 检测 CPU 能力并选择最优构建配置
- 输出 `abi3` 兼容的 `.so`/`.pyd` 文件到 `openviking/storage/vectordb/engine/`

---

## 6. 辅助模块

### Telemetry 遥测

**路径**: [openviking/telemetry/](file:///workspace/openviking/telemetry/)

| 文件 | 职责 |
|------|------|
| `tracer.py` | 追踪器（`@tracer` 装饰器） |
| `context.py` | 遥测上下文管理 |
| `execution.py` | 执行遥测 |
| `operation.py` | 操作遥测 |
| `registry.py` | 遥测注册表 |
| `request.py` | 请求级遥测 |
| `request_wait_tracker.py` | 请求等待追踪 |
| `resource_summary.py` | 资源摘要 |
| `runtime.py` | 运行时遥测 |
| `snapshot.py` | 遥测快照 |
| `span_models.py` | Span 模型 |

### Metrics 指标

**路径**: [openviking/metrics/](file:///workspace/openviking/metrics/)

| 文件 | 职责 |
|------|------|
| `bootstrap.py` | 指标系统引导 |
| `global_api.py` | 全局指标 API（Prometheus + OTel） |
| `account_dimension.py` | 账户维度标签注入 |

### Crypto 加密

**路径**: [openviking/crypto/](file:///workspace/openviking/crypto/)

| 文件 | 职责 |
|------|------|
| `config.py` | 加密配置引导（`bootstrap_encryption()`） |
| `encryptor.py` | AES-GCM 加密器 |
| `providers.py` | 加密密钥提供者（本地 / 火山引擎 KMS） |
| `exceptions.py` | 加密异常 |

### Privacy 隐私

**路径**: [openviking/privacy/](file:///workspace/openviking/privacy/)

| 文件 | 职责 |
|------|------|
| `service.py` | 隐私配置服务 |
| `models.py` | 隐私模型 |
| `helpers.py` | 隐私辅助函数 |
| `skill_extractor.py` | 技能提取（隐私感知） |
| `skill_placeholder.py` | 技能占位符 |
| `skill_restore.py` | 技能恢复 |

### Utils 工具

**路径**: [openviking/utils/](file:///workspace/openviking/utils/)

| 文件 | 职责 |
|------|------|
| `agfs_utils.py` | AGFS 客户端创建 |
| `circuit_breaker.py` | 熔断器 |
| `code_hosting_utils.py` | 代码托管平台 URL 解析 |
| `embedding_utils.py` | 嵌入工具函数 |
| `media_processor.py` | 媒体文件处理 |
| `model_retry.py` | 模型调用重试 |
| `network_guard.py` | 网络守卫 |
| `process_lock.py` | 进程锁（数据目录互斥） |
| `resource_processor.py` | 资源处理器 |
| `search_filters.py` | 搜索过滤器 |
| `skill_processor.py` | 技能处理器 |
| `summarizer.py` | 摘要生成器 |
| `time_utils.py` | 时间工具 |
| `zip_safe.py` | 安全 ZIP 处理 |

### Prompts 模板

**路径**: [openviking/prompts/](file:///workspace/openviking/prompts/)

| 文件 | 职责 |
|------|------|
| `manager.py` | Prompt 模板管理器（Jinja2 渲染） |

模板存储在 `openviking/prompts/templates/**/*.yaml`，主要模板包括：
- `compression.structured_summary` — 归档摘要生成
- `compression.ov_wm_v2` — Working Memory 创建
- `compression.ov_wm_v2_update` — Working Memory 增量更新
- 记忆提取相关模板

### Console 控制台

**路径**: [openviking/console/](file:///workspace/openviking/console/)

Web 控制台 UI，提供可视化界面访问 OpenViking 服务。

| 文件 | 职责 |
|------|------|
| `app.py` | 控制台应用 |
| `bootstrap.py` | 控制台引导 |
| `config.py` | 控制台配置 |

---

## 7. 关键数据流

### 7.1 资源添加流程

```
用户 → ov add-resource <url/path>
  → ResourceService.add_resource()
    → Parser.parse()           # 解析文档，创建临时目录结构
    → TreeBuilder.finalize()   # 移动到 AGFS，入队语义处理
    → SemanticProcessor        # 异步生成 L0/L1 + 向量化
      → VLM.get_completion()   # 生成 .abstract.md, .overview.md
      → Embedder.embed()       # 向量化
      → VikingDB.upsert()      # 写入向量索引
```

### 7.2 语义搜索流程

```
用户 → ov find "query"
  → SearchService.search()
    → HierarchicalRetriever.retrieve()
      → IntentAnalyzer.analyze()     # 意图分析
      → Embedder.embed(query)        # 查询向量化
      → VikingDB.search()            # 全局向量检索
      → Rerank.rerank()              # 重排序
      → 目录递归检索                  # 下钻子目录
      → 结果聚合 + 热度评分
```

### 7.3 会话提交流程

```
Agent → POST /sessions/{id}/commit
  → SessionService.commit()
    → Session.commit_async()
      → Phase 1 (PathLock):
        → 分割消息 (keep_recent_count)
        → 写入保留消息
        → 写入归档
      → Phase 2 (asyncio.create_task):
        → 等待前归档完成
        → 并发:
          → 生成 WM v2 文档
          → 提取用户记忆 (8 类别)
          → 提取 Agent 记忆
        → 写入关系
        → 更新 active_count
        → 写入 .done 标记
```

### 7.4 认证流程

```
请求 → resolve_identity()
  ├── DEV 模式 → 返回 ROOT/default 身份
  ├── TRUSTED 模式 → 验证 root_api_key → 信任身份头
  └── API_KEY 模式
      ├── 检查 OAuth 前缀 → _try_resolve_oauth_token()
      │   → 验证 access token → 检查密钥指纹 → 检查角色降级
      └── APIKeyManager.resolve()
          → root key → ROOT 身份
          → user key → ADMIN/USER 身份
```

---

## 8. 项目构建与运行

### 前置要求

| 依赖 | 最低版本 |
|------|---------|
| Python | 3.10 |
| Rust | 1.91.1 |
| CMake | 3.12 |
| GCC | 9+ / Clang 11+ |

### 构建方式

#### 方式一：pip 安装（推荐）

```bash
pip install openviking --upgrade --force-reinstall
```

#### 方式二：从源码构建

```bash
# 检查依赖
make check-deps

# 完整构建（Rust CLI + RAGFS + C++ 扩展 + Python 包）
make build

# 仅构建 Rust CLI
make build-cli

# 清理构建产物
make clean
```

#### 方式三：开发模式安装

```bash
uv sync
# 或
pip install -e .
```

### 构建系统详解

`setup.py` 中的 `OpenVikingBuildExt` 自定义构建步骤：

1. **build_ov_cli_artifact()** — 构建 Rust CLI (`ov`)
   - 检查预构建二进制 (`OV_PREBUILT_BIN_DIR`)
   - 跳过构建 (`OV_SKIP_OV_BUILD=1`)
   - 从源码构建 (`cargo build --release`)
   - 复制到 `openviking/bin/ov`

2. **build_ragfs_python_artifact()** — 构建 RAGFS Python 绑定
   - 使用 maturin 构建 wheel
   - 从 wheel 中提取 `.so`/`.pyd` 文件
   - 复制到 `openviking/lib/`

3. **build_extension()** — 构建 C++ 原生扩展
   - 使用 CMake 构建
   - 支持多 x86 SIMD 变体
   - 输出 abi3 兼容模块

### 运行方式

#### 启动服务器

```bash
# 初始化配置
openviking-server init

# 环境诊断
openviking-server doctor

# 启动服务器
openviking-server

# 后台运行
nohup openviking-server > /data/log/openviking.log 2>&1 &

# 启用 VikingBot
openviking-server --with-bot
```

#### 使用 CLI

```bash
ov status                                    # 查看状态
ov add-resource <url/path>                   # 添加资源
ov ls viking://resources/                    # 列出资源
ov tree viking://resources/... -L 2          # 目录树
ov find "query"                              # 语义搜索
ov grep "pattern" --uri <uri>                # 内容搜索
ov chat                                      # 交互式聊天
```

#### 使用 Python SDK

```python
from openviking import SyncOpenViking

client = SyncOpenViking()
client.add_resource("https://github.com/...")
results = client.search("what is openviking")
```

### 配置文件

| 文件 | 环境变量 | 说明 |
|------|---------|------|
| `~/.openviking/ov.conf` | `OPENVIKING_CONFIG_FILE` | 服务器配置（存储、模型、加密等） |
| `~/.openviking/ovcli.conf` | `OPENVIKING_CLI_CONFIG_FILE` | CLI 客户端配置（服务器 URL、超时） |

---

## 9. 测试体系

### 测试框架

- **pytest** + **pytest-asyncio**（异步测试自动模式）
- 覆盖率: `pytest-cov`，目标覆盖 `openviking` 包

### 测试目录结构

| 目录 | 测试类型 | 说明 |
|------|---------|------|
| `tests/server/` | API 测试 | HTTP 端点测试（17+ 个路由） |
| `tests/service/` | 服务测试 | 业务逻辑测试 |
| `tests/session/` | 会话测试 | 会话生命周期、记忆提取、并发 |
| `tests/storage/` | 存储测试 | 向量数据库、锁、队列 |
| `tests/integration/` | 集成测试 | 端到端工作流 |
| `tests/unit/` | 单元测试 | 嵌入器、VLM、配置等 |
| `tests/vectordb/` | 向量数据库测试 | 压力测试、崩溃恢复 |
| `tests/transaction/` | 事务测试 | 分布式锁、重做日志 |
| `tests/retrieve/` | 检索测试 | 层级检索、rerank |
| `tests/parse/` | 解析测试 | 文档解析器 |
| `tests/cli/` | CLI 测试 | doctor、setup_wizard |
| `tests/client/` | 客户端测试 | SDK 集成 |
| `tests/engine/` | C++ 引擎测试 | CMake + GoogleTest |
| `tests/agfs/` | AGFS 测试 | 文件系统绑定 |

### 运行测试

```bash
# 运行全部测试
pytest

# 运行特定模块测试
pytest tests/server/
pytest tests/integration/

# 带覆盖率
pytest --cov=openviking --cov-report=term-missing
```

### CI/CD

GitHub Actions 工作流（`.github/workflows/`）：

| 工作流 | 触发条件 | 说明 |
|--------|---------|------|
| `ci.yml` | Push/PR | 主 CI 流水线 |
| `pr.yml` | PR | PR 检查 |
| `_build.yml` | — | 构建任务 |
| `_lint.yml` | — | 代码检查 (ruff) |
| `_test_full.yml` | — | 完整测试 |
| `_test_lite.yml` | — | 轻量测试 |
| `_publish.yml` | — | 发布到 PyPI |
| `rust-cli.yml` | — | Rust CLI 构建 |
| `release.yml` | Tag | 发布流程 |
| `docs.yml` | — | 文档构建 |

---

## 10. 部署方案

### Docker 部署

**Dockerfile** 多阶段构建：

```
Stage 1: rust:1.91.1-trixie        → Rust 工具链
Stage 2: uv:python3.13-trixie-slim → Python 构建（含 Rust CLI + C++ 扩展）
Stage 3: python:3.13-slim-trixie   → 运行时镜像
```

**运行**:
```bash
docker run -v ~/.openviking:/app/.openviking -p 1933:1933 -p 8020:8020 <image>
```

**端口**:
- `1933` — HTTP API + Console
- `8020` — VikingBot

### Kubernetes 部署

Helm Chart 位于 `examples/k8s-helm/`，支持：
- ConfigMap 管理 ov.conf
- PersistentVolume 持久化工作空间
- 多副本部署

### 云端部署

推荐火山引擎 ECS + veLinux，详见 [部署指南](docs/en/getting-started/03-quickstart-server.md)。

### 反向代理

项目包含 `Caddyfile`，支持 Caddy 反向代理配置。

---

## 附录：关键错误码

| 错误码 | HTTP 状态码 | 说明 |
|--------|-----------|------|
| `OK` | 200 | 成功 |
| `INVALID_ARGUMENT` | 400 | 无效参数 |
| `UNAUTHENTICATED` | 401 | 未认证 |
| `PERMISSION_DENIED` | 403 | 权限不足 |
| `NOT_FOUND` | 404 | 资源不存在 |
| `CONFLICT` | 409 | 冲突 |
| `ALREADY_EXISTS` | 409 | 已存在 |
| `FAILED_PRECONDITION` | 412 | 前置条件不满足 |
| `RESOURCE_EXHAUSTED` | 429 | 资源耗尽 |
| `SESSION_EXPIRED` | 410 | 会话过期 |
| `INTERNAL` | 500 | 内部错误 |
| `UNAVAILABLE` | 503 | 服务不可用 |
| `DEADLINE_EXCEEDED` | 504 | 超时 |
| `EMBEDDING_FAILED` | 500 | 嵌入失败 |
| `VLM_FAILED` | 500 | VLM 调用失败 |
