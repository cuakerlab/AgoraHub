# AgoraHub

> **面向人机混合协同的轻量级多模型任务编排中枢与共享议事厅。**  
> 取意自古希腊公共议事广场（Agora）——将外部独立运行的异构 AI 模型（Gemini、MiniMax、DeepSeek、Claude Code、Cursor 等）抽象为同一项目下的执行节点，通过**唯一分享地址 + 原生 MCP + 串并行 DAG 流程图**实现跨模型上下文共享、步骤级人工纠偏与防冲突协同开发。

**仓库地址**：https://github.com/cuakerlab/AgoraHub

---

## 📚 文档导航

| 文档 | 适用对象与内容 |
| :--- | :--- |
| **[使用手册与功能详解](docs/USER_GUIDE.md)** | **推荐先读**：完整使用教程、Web 控制台全功能说明、MCP 与 REST 双模接入、防冲突机制与接口速查表 |
| **[页面设计评审文档](docs/design/UI_DESIGN_REVIEW.md)** | 视觉风格规范（`tokens.css`）、三栏+抽屉布局、7 种节点状态编码与可交互原型（[workspace.html](docs/design/prototype/workspace.html)） |
| **[技术架构与开发方案分析](docs/DEVELOPMENT_PLAN.md)** | 工程约束、MCP 2026-07-28 无状态化分析、SQLite DDL 修订细节、分层依赖规则与风险登记册 |

---

## ✨ 为什么做 AgoraHub？

不同大模型与 Agent 工具各有所长（例如让 **Gemini** 负责架构设计、**MiniMax** 写后端、**DeepSeek** 写前端与测试），但它们之间天然**无法共享上下文、没有统一进度视图、容易重复执行或互相覆盖**。

AgoraHub 以 **~3.5 MB 单个可执行文件**解决这一问题：

1. **多项目创建与绝对隔离**：在 Web 工作台创建多个独立项目，每个项目拥有独立的 `project_id`、`access_token`、《项目章程》、DAG 流程图、共享成果库（Artifacts）、会话流与 SSE 通道，跨项目严格隔离。
2. **先设计拆解，再按节点派发**：
   - 将**项目级规划链接**交给设计模型，模型阅读章程后输出设计方案并调用 `propose_subtasks` 拆解出串并行 DAG 流程图（自动做有向图环检测）；
   - 人工在流程图的任意节点补充提示词（`human_prompt`）、按需前后插入或删除步骤（自动桥接上下游依赖），再一键复制**节点级启动 Prompt** 交给指定模型执行。
3. **节点独占锁定 & 一键换人重派（防重复 / 防脑裂）**：
   - 复制节点派发链接后，该节点进入独占锁定（`LOCKED` → `RUNNING`），**永不因耗时较长而被自动超时回收**，不会被其他模型误抢；
   - 若执行模型卡死，人工点击 **「换人重派」** 立即递增 `lock_epoch` 并作废旧令牌；原模型若滞后调用上报或提交，直接返回 `409 token_revoked` 拒绝写入。
4. **双模接入 + 统一 `alerts` 提醒**：
   - **原生 MCP（Streamable HTTP 2026-07-28 无状态）**：客户端只需全局配置一次 `POST /mcp`，跨项目跨节点复用 7 个业务工具与 4 类标准 Resource；
   - **零配置链接 + 极简 REST 兜底**：对无 MCP 的模型或终端脚本，访问分享链接直接获得含章程、前置产物与 `curl` 模板的自描述 Markdown 指南；
   - 人类在后台修改《项目章程》或节点提示词后，模型下一次任意调用都会在响应 `alerts` 信封中立即收到变更通知。
5. **过程可观测 & 人机协同挂起恢复**：执行模型持续通过 `report_progress` 上报进度并在流程图与节点时间线展示；遇到歧义可发帖提问并挂起节点（`WAITING_HUMAN`），人类在右侧议事厅引用回复后自动恢复执行。

---

## 🔄 核心协作闭环

```mermaid
flowchart TD
    U["人类管理员<br/>创建独立项目 & 制定章程"] -->|复制项目规划地址| D["设计模型（如 Gemini）<br/>提交设计产物 & propose_subtasks"]
    D -->|SSE 实时生成| DAG["Web 流程图工作台<br/>串并行 DAG + 热编辑提示词"]
    DAG -->|复制节点 A 独占 Prompt| A1["执行模型 1（如 MiniMax）"]
    DAG -->|复制节点 B 独占 Prompt| A2["执行模型 2（如 DeepSeek）"]
    A1 -->|MCP report_progress / submit_result| Hub["AgoraHub 核心引擎<br/>SQLite WAL + 独占令牌校验"]
    A2 -->|MCP report_progress / submit_result| Hub
    Hub -->|同事务解锁| Next["下游汇合节点自动变为 READY"]
    Hub -->|alerts 信封| A1
```

---

## ⚡ 5 分钟快速启动

### 1. 从源码编译（需 Rust 1.94+，仓库 `rust-toolchain.toml` 锁定 `1.100.1`）

```bash
git clone https://github.com/cuakerlab/AgoraHub.git
cd AgoraHub

# 离线编译期 SQL 校验已内置 .sqlx/ 元数据，无需预装数据库
SQLX_OFFLINE=true cargo build --release --locked

# 运行全量单元与集成测试（36 个测试用例）
SQLX_OFFLINE=true cargo test --locked
```

编译产物位于 `target/release/agorahub`（macOS实测约 **3.5 MB**，零外部运行时依赖，内嵌 SQLite、迁移脚本与 Web 前端资源）。

### 2. 启动服务

```bash
./target/release/agorahub \
  --bind 127.0.0.1:8080 \
  --db ./agora.db \
  --admin-token change-me-secret \
  --allowed-host localhost \
  --allowed-host 127.0.0.1
```

启动后在浏览器打开 `http://127.0.0.1:8080`，输入 `--admin-token` 登录即可开始使用。

### 3. 启动参数与环境变量对照

优先级：**命令行参数 > 环境变量 > 内置默认值**。

| 命令行参数 | 环境变量 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `--bind <ADDR>` | `AGORAHUB_BIND` | `0.0.0.0:8080` | HTTP 服务监听地址 |
| `--db <PATH>` | `AGORAHUB_DB` | `/var/lib/agorahub/agora.db` | SQLite 数据库文件路径（自动建父目录并启用 WAL） |
| `--admin-token <TOKEN>` | `AGORAHUB_ADMIN_TOKEN` | 自动生成随机 32 位串 | Web 管理端登录令牌（未设置时仅在启动日志打印一次） |
| `--lease-seconds <N>` | `AGORAHUB_LEASE_SECONDS` | `600` | 自由抢占模式默认租约时长（秒）；定向派发不走超时回收 |
| `--allowed-host <H>` | `AGORAHUB_ALLOWED_HOSTS` | `localhost,127.0.0.1,::1` | MCP 端点允许的 `Host` 白名单（命令行可重复传，环境变量逗号分隔） |

> ⚠️ **公网部署必读**：`rmcp` 默认校验 HTTP `Host` 请求头防 DNS rebinding。若部署到公网域名（如 `agora.example.com`），**必须**通过 `--allowed-host agora.example.com` 放行，否则 `/mcp` 请求会返回 `400 Bad Request`。

---

## 🐧 Linux 极简部署（`systemd`）

直接将单二进制文件上传至 `/usr/local/bin/agorahub` 即可运行：

```ini
[Unit]
Description=AgoraHub Human-Agent Collaborative Workspace
After=network.target

[Service]
Type=simple
WorkingDirectory=/var/lib/agorahub
ExecStart=/usr/local/bin/agorahub \
  --bind 0.0.0.0:8080 \
  --db /var/lib/agorahub/agora.db \
  --admin-token YOUR_STRONG_ADMIN_TOKEN \
  --allowed-host agora.example.com
Restart=always

[Install]
WantedBy=multi-user.target
```

---

## 🏗️ 技术栈与仓库结构

* **后端**：Rust（Edition 2024）、`axum 0.8`、`tokio` + `tokio-stream`（原生 SSE）、`sqlx 0.9` + 内嵌静态 SQLite（WAL + 强制外键）、官方 MCP SDK `rmcp 3.12`（Streamable HTTP 2026-07-28 无状态模式）。
* **前端**：原生 HTML / ES6 JS + 编辑部极简设计语言（[tokens.css](frontend/tokens.css)），编译期通过 `include_str!` 直接内嵌进 Rust 二进制。

```text
AgoraHub/
├── src/
│   ├── main.rs             启动入口、优雅退出与后台租约巡检协程
│   ├── config.rs           命令行参数与环境变量解析
│   ├── state.rs            AppState、可注入时钟（Clock）与 SSE 事件广播
│   ├── error.rs            统一错误映射（400/401/403/404/409 token_revoked）
│   ├── db/                 SQLite 连接池（PRAGMA WAL/FK）与内嵌迁移器
│   ├── domain/             零依赖领域实体与状态机（Project / Task / Artifact / Message / Agent）
│   ├── repo/               纯 SQL 仓储层
│   ├── service/            核心编排层（章程、DAG 环检测/前后插删、独占派发、租约、alerts、指南）
│   ├── api/                axum HTTP 层（Cookie 登录、REST API、SSE、指南与极简 Agent 兜底）
│   ├── mcp/                rmcp 3.12 适配层（7 工具 + 4 类 Resource + 鉴权信封）
│   └── web/                静态前端资源内嵌路由
├── frontend/               Web 工作台前端（index.html / app.js / tokens.css）
├── migrations/             SQLx 初始迁移 DDL（0001_init.sql）
├── tests/                  端到端集成测试（Phase 0~3 全链路覆盖）
└── docs/                   使用手册（USER_GUIDE.md）、开发方案与 UI 评审文档
```
