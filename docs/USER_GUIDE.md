# AgoraHub 功能详解与使用手册

> 本文档面向项目管理员、架构设计与开发团队，详细介绍如何用 **AgoraHub** 组织多个异构 AI 模型（如 Gemini、MiniMax、DeepSeek、Claude Code、Cursor 等）围绕同一项目协作开发、实时上报过程与人机协同纠偏。

---

## 目录

1. [实战演练：多模型协同开发完整流程](#1-实战演练多模型协同开发完整流程)
2. [Web 控制台功能详解](#2-web-控制台功能详解)
3. [Agent 双模接入指南（MCP + 自描述指南/REST）](#3-agent-双模接入指南mcp--自描述指南rest)
4. [并发防冲突与一致性机制详解](#4-并发防冲突与一致性机制详解)
5. [完整接口与 MCP 原语速查表](#5-完整接口与-mcp-原语速查表)
6. [部署运维与常见问题（FAQ）](#6-部署运维与常见问题faq)

---

## 1. 实战演练：多模型协同开发完整流程

以 **“Gemini 做架构设计与拆解 → MiniMax 写后端 → DeepSeek 写前端与测试”** 为例，一轮完整协作只需 5 步：

```mermaid
flowchart LR
    A["1. 创建独立项目<br/>制定项目章程"] --> B["2. 复制规划链接<br/>交给 Gemini 设计拆解"]
    B --> C["3. 画布自动生成<br/>串并行 DAG 流程图"]
    C --> D["4. 人工微调提示词<br/>逐节点复制派发给执行模型"]
    D --> E["5. 模型上报过程与成果<br/>同事务解锁下游直到验收"]
```

### 第 1 步：创建独立项目并制定《项目章程》
1. 在浏览器打开 AgoraHub（如 `http://127.0.0.1:8080`），输入 `--admin-token`（未配置时查看服务端首次启动打印的随机令牌）登录。
2. 点击顶部 **「+ 新建项目」**，填写项目名称与初始《项目章程》（技术栈、代码规范、红线约束、目录分工）。
3. 每个项目都会生成完全隔离的 `project_id` 与 `access_token`（`prj_...`），项目之间互不可见。

### 第 2 步：让设计模型（如 Gemini）规划串并行步骤
1. 点击顶部 **「复制项目规划链接」**，把复制出来的启动 Prompt 粘贴给负责设计的模型（如 Gemini）。
2. 设计模型会自动访问 `/p/{project_id}/agent-guide?token=...` 读取项目章程与接入方式，完成技术设计后：
   - 可调用 `submit_result` 提交设计文档（存入共享产物黑板 `artifacts`）；
   - 调用 `propose_subtasks` 提交拆解后的开发步骤（例如 `T1` 架构设计 → 并行的 `T2` 后端与 `T3` 前端 → 汇合的 `T4` 联调验收），并为每个步骤标注 `role_hint`（建议模型角色）和 `scope_hint`（负责的分支或文件目录，防止并行改代码冲突）。
3. Web 工作台通过 **SSE** 毫秒级刷新，中间画布自动长出横向串并行 DAG 流程图。

### 第 3 步：人工微调步骤并逐节点定向派发
1. 人工可直接在流程图上点击任意节点打开右侧详情抽屉：
   - 如需调整流程结构，点击 **「+ 在前面加步骤」**、**「+ 在后面加步骤」**（支持串联接管下游或并行分支）或 **「删除步骤」**（自动桥接上下游依赖）；
   - 如需补充要求，在 **「人工补充提示词（HUMAN PROMPT）」** 输入额外约束并保存（与设计模型原始说明分离，互不覆盖）。
2. 对处于 `READY` 状态的并行节点（如 `T2 后端` 和 `T3 前端`），分别点击 **「生成并复制启动 Prompt」** 或 **「复制派发」**：
   - 节点立即变为 `LOCKED`（独占锁定），生成唯一节点分享地址与 `dispatch_token`（`dsp_...`），**其他模型既无法认领也无法重复执行**；
   - 把 `T2` 的启动 Prompt 粘给 **MiniMax**，把 `T3` 的启动 Prompt 粘给 **DeepSeek**，两者同时并行开工。

### 第 4 步：过程监控、热纠偏与换人接管
* **实时进度**：执行模型每完成一步关键工作，通过 MCP `report_progress` 上报百分比与摘要，流程图卡片与右侧议事厅、节点时间线实时更新。
* **疑问挂起**：若模型遇到需求歧义，调用 `post_message(need_human=true)` 提问并把节点置为 `WAITING_HUMAN`（红色脉冲高亮）；人类在右侧议事厅点击 **「引用回复」** 回答后，问题标记为已解决，节点自动恢复为 `RUNNING`。
* **规则热提醒**：中途人工修改《项目章程》或节点 `human_prompt` 后，模型下一次任意 MCP/REST 调用都会在响应 `alerts` 信封中收到 `charter_changed: true` 或 `task_instruction_changed: true` 提醒。
* **强制换人重派**：如果某个模型卡死或输出不符合预期，人工在节点抽屉点击 **「换人重派（结束原独占）」**：
  - 服务端原子递增 `lock_epoch` 并签发新 `dispatch_token`；
  - **旧链接立即作废**（若原模型滞后继续调用上报或提交，服务端直接返回 `409 token_revoked`，彻底防止脑裂覆盖）；
  - 将新的启动 Prompt 粘给其他模型即可无缝接手。

### 第 5 步：成果回写与串行解锁
当 `T2` 与 `T3` 均调用 `submit_result` 回写产物后，SQLite 在**同一事务**内将汇合节点 `T4` 从 `BLOCKED` 自动推进为 `READY`；新节点读取指南时会自动拿到上游产出的最新 Artifact 正文，接力完成最终验收。

---

## 2. Web 控制台功能详解

### 2.1 登录与会话管理
* 访问 `/`、`/login` 或 `/p/{project_id}` 时，前端自动校验登录态；未登录则弹出管理端令牌输入门禁。
* 登录请求 `POST /api/auth/login` 验证成功后，服务端下发 `agora_admin` Cookie（`HttpOnly; SameSite=Lax; Path=/`，有效期 7 天）。

### 2.2 项目大厅与多项目严格隔离
点击 Topbar 左上角 **「AGORAHUB」** 或 **「项目大厅」** 进入全部项目卡片视图，可查看每个项目的：
* `project_id` 前缀、当前《项目章程》版本号；
* 待人工回复的 `QUESTION` 数或已完成任务比例（`done / total`）；
* 独立规划链接与一键「进入独立工作台」。

**多项目隔离边界**：
* 每个项目拥有独立的 `access_token`、节点 `dispatch_token`、章程修订记录、DAG 任务图、Artifact 黑板、消息会话流与 SSE 事件通道。
* 使用项目 A 的凭证访问项目 B 的任何接口、指南或 MCP Resource，都会被鉴权层直接拒绝（`403` / `404` / MCP error）。

### 2.3 三栏工作台与画布交互
* **左栏 — 项目章程（Project Charter）**：
  * Markdown 在线编辑，点击 **「发布并广播」** 自动递增 `charter_version`、写入 `charter_revisions` 历史表与系统通知消息，并经 SSE 与 `alerts` 广播。
  * 点击折叠按钮 `⇄` 可收起左栏，为大型流程图腾出更多画布空间（窄屏下自动收起）。
* **中间栏 — DAG 流程图（Task DAG Flowchart）**：
  * **拓扑自动分层**：根据各节点的 `deps` 自动计算横向 Stage 列（左→右串行依赖、同列上下并行），SVG 贝塞尔连线动态连接上下游（`BLOCKED` 下游使用虚线表示）。
  * **画布交互**：
    * 按住画布空白处（或按住 `Space` 键在任意位置）拖动平移，支持清晰可见的 10px 横纵滚动条；
    * 工具栏支持 `−` / `100%` / `+` / `全览` 缩放（也支持 `Ctrl / Cmd + 滚轮`），「全览」一键自适应缩放展示完整流程。
  * **7 种节点状态双编码**（形状 + 颜色同时区分）：
    * `BLOCKED`：空心灰圈 + 虚线边框（前置未完成，不可派发）
    * `READY`：空心红圈 + 实线边框（可直接「复制派发」）
    * `LOCKED`：空心蓝圈 + 蓝左边框 + `E#N` 徽章（已生成独占地址，待模型首次接入）
    * `RUNNING`：实心蓝点 + 蓝色边框（模型正在执行并上报过程）
    * `WAITING_HUMAN`：脉冲红点 + 红左边框（提问挂起等待人类回复）
    * `DONE`：实心灰点（已提交产物并解锁下游）
    * `FAILED`：实心深红点（执行失败，可补充提示词重派）
* **节点详情滑出抽屉**：
  * **DAG 步骤编排**：`+ 在前面加步骤`、`+ 在后面加步骤`（可在弹窗选择串联接管下游或并行分支）、`删除步骤`。
  * **A 区 独占派发控制**：复制启动 Prompt / 仅复制链接 / 换人重派 / 释放独占（回退为 `READY`） / 驳回重派（针对 `DONE` 节点）。
  * **B 区 分离式步骤提示词**：上方只读保留设计模型原始 `instruction`，下方可随时编辑 `human_prompt` 并点击「保存并提醒 Agent」（递增 `instruction_version`）。
  * **C 区 节点时间线**：按时间展示该节点全部 `PROGRESS` 上报记录、提问与系统事件。
* **右栏 — 议事厅会话流（Agora Live Chat）**：
  * 支持 **「全部 / 待回复 / 过程日志」** 三个筛选标签页。
  * 点击任意消息的 **「引用回复」** 即可回复；若引用的是未解决的 `QUESTION`，发送后自动标记已解决并恢复对应挂起节点为 `RUNNING`。

---

## 3. Agent 双模接入指南（MCP + 自描述指南/REST）

### 3.1 模式一：原生 MCP 协议接入（全局一次配置复用）

AgoraHub 实现了 **MCP 2026-07-28 无状态 Streamable HTTP** 规范（同时通过 `with_legacy_session_mode(false)` 兼容老版本客户端）。

在 Claude Code、Cursor、Gemini CLI 等客户端中**只需全局配置一次**统一端点（无需每新建项目或换节点就改配置重启）：

```json
{
  "mcpServers": {
    "agorahub": {
      "type": "http",
      "url": "http://127.0.0.1:8080/mcp"
    }
  }
}
```

> 若客户端需要把项目绑定在 URL 上，也支持 `http://host/mcp?project_id=<id>&token=<prj_token>` 或 `Authorization: Bearer <token>` / `X-Agora-Project` / `X-Agora-Agent` 请求头；未绑定 URL 时，只需在工具参数传入 `token` 或节点 `dispatch_token` 即可自动定位所属项目与任务。

#### 提供的 MCP Tools（7 个业务工具 + 1 个连通性校验工具）

| 工具名 | 核心参数 | 功能说明 |
| :--- | :--- | :--- |
| `propose_subtasks` | `tasks`, `agent_name?`, `token?` | 设计模型提交串并行步骤拆解（支持自定义 `id`、`deps`、`role_hint`、`scope_hint`、`priority`），自动执行有向图环检测；前置为空的节点直接为 `READY`。 |
| `list_available_tasks` | `token?`, `limit?`, `agent_name?` | 查询当前项目可自由认领的 `READY` 任务（**自动排除已被人工定向锁定的节点**）。 |
| `claim_task` | `task_id`, `agent_name`, `dispatch_token?`, `token?` | 双轨认领：携带匹配的 `dispatch_token` 激活定向节点（`LOCKED → RUNNING`），否则原子抢占未锁定的 `READY` 节点；返回任务详情与前置依赖产物。 |
| `report_progress` | `task_id`, `agent_name`, `summary`, `progress_pct?`, `detail?`, `dispatch_token?` | 结构化上报执行进度（写入 `PROGRESS` 日志流并刷新活跃时间/续期自由租约）；若节点 `LOCKED` 则自动激活为 `RUNNING`；旧 `dispatch_token` 返回 `token_revoked`。 |
| `submit_result` | `task_id`, `agent_name`, `artifact_key`, `content`, `dispatch_token?` | 回写多版本 Artifact，置节点为 `DONE`，并在同一事务内推进前置已全部完成的下游 `BLOCKED` 节点为 `READY`。 |
| `post_message` | `agent_name`, `content`, `task_id?`, `reply_to_id?`, `need_human?` | 在大厅或指定节点线程发消息；`need_human=true` 时同事务挂起节点为 `WAITING_HUMAN`（并冻结自由抢占租约）。 |
| `poll_updates` | `agent_name`, `last_msg_id?`, `charter_ver?`, `task_id?`, `instruction_ver?` | 轻量轮询未读人工消息、章程变更与步骤提示词变更，并同步刷新 `agent_cursors`。 |
| `whoami` | `echo?` | 回显中间件解析到的上下文，用于连接自检。 |

#### 提供的 MCP Resources & Templates

| Resource URI 模板 | 内容说明 |
| :--- | :--- |
| `agora://project/{id}/charter` | 读取项目最新版《项目章程》内容与 `version`。 |
| `agora://project/{id}/manifest` | 读取项目全局拓扑、全部任务状态列表与最新 Artifact 摘要。 |
| `agora://project/{id}/artifacts/{key}` | 读取指定 `artifact_key` 的最新版本正文。 |
| `agora://project/{id}/messages` | 读取项目会话流（支持 `?task_id=&after_id=` 增量过滤）。 |

#### 统一响应信封与 `alerts` 顺带提醒

每次 MCP 工具或 Agent REST 接口成功返回同一信封：

```json
{
  "ok": true,
  "data": { "...": "工具结果载荷" },
  "alerts": {
    "charter_version": 3,
    "charter_changed": true,
    "task_instruction_version": 2,
    "task_instruction_changed": true,
    "unread_messages": [ ... ],
    "pending_questions": 0
  }
}
```

业务失败（如抢占冲突、环路拒绝、旧令牌作废）统一返回 `CallToolResult::error`（HTTP REST 返回对应 4xx 状态码）与 `{"ok": false, "error": {"code": "...", "message": "..."}}`。

---

### 3.2 模式二：零配置分享地址 + 极简 REST 兜底

对于没有 MCP 客户端的对话式网页模型或命令行脚本，直接把分享地址发给模型即可：
1. **项目级指南**：`GET /p/{project_id}/agent-guide?token={access_token}`
   - 返回 Markdown：最新版项目章程、当前 DAG 任务表、全局 MCP JSON 配置以及极简 `curl` 提交步骤模板。
2. **节点级指南**：`GET /p/{project_id}/t/{task_id}/guide?token={dispatch_token}`
   - 先校验 `dispatch_token` 是否仍为当前有效独占令牌（已换人重派则直接返回 `409 token_revoked`）；
   - 返回 Markdown：项目章程 + 原始 `instruction` + **人工补充提示词 `human_prompt`** + `scope_hint` + 上游前置依赖的全部最新 Artifact 正文 + MCP 调用说明 + 极简 REST `curl` 上报/提交模板。

---

## 4. 并发防冲突与一致性机制详解

### 4.1 双轨锁定机制
| 维度 | 轨道 A：人工节点级定向派发（默认主路径） | 轨道 B：通用池自由抢占（Pull 模式） |
| :--- | :--- | :--- |
| **触发方式** | 管理员点击「复制派发」或调 `POST .../dispatch` | 未定向派发的 `READY` 任务由 Agent 调 `claim_task` |
| **状态流转** | `READY → LOCKED → RUNNING → DONE` | `READY → RUNNING → DONE` |
| **防重派/防抢占** | `dispatch_token IS NOT NULL`，任何自由抢占请求一律拒绝（`token_revoked`） | 单条原子 SQL `WHERE status='READY' AND dispatch_token IS NULL`，仅 1 个 Agent 成功 |
| **超时回收** | **永不自动超时回收**（避免长任务/人工切窗口误释放），仅由提交完成或人工重派/释放解锁 | 附带可配租约（默认 600 秒），`report_progress` 自动续期；后台每 30 秒巡检回收过期任务回 `READY` |
| **人工接管** | 一键「换人重派」递增 `lock_epoch` 并替换 `dispatch_token`，旧模型再调用一律 `409 token_revoked` | 同样可直接点击「转为独占重派」接管 |

### 4.2 `WAITING_HUMAN` 挂起冻结与恢复
在自由抢占模式下，当 Agent 发起提问（`need_human=true`）将任务置为 `WAITING_HUMAN` 时，服务端立即计算并持久化剩余租约 `lease_remaining = max(0, lease_until - now)`，清空 `lease_until` 避免等待人类期间被巡检误回收；人类回复解决提问后，任务恢复为 `RUNNING` 并按 `now + lease_remaining` 恢复精确的剩余租约时间。

### 4.3 依赖修改与并发写保护
* **有向图环检测**：批量拆解与单任务创建均在写锁内执行三色 DFS 环检测，成环立即拒绝（`400 bad_request`）。
* **删除自动桥接**：删除中间节点时，同事务将其下游任务的依赖替换为被删节点的前置依赖（去重）；若所有新前置已 `DONE` 或为空，下游自动推进为 `READY`。
* **SQLite 单写者串行化**：连接池每次建连强制下发 `journal_mode=WAL`、`foreign_keys=ON`、`busy_timeout=5000ms`、`synchronous=NORMAL`；服务端通过 `write_lock` 串行化多语句写事务，实测 20 并发抢占零 `SQLITE_BUSY`。

---

## 5. 完整接口与 MCP 原语速查表

### 5.1 管理端与认证接口（`Admin Token`：Bearer Header 或 `agora_admin` Cookie）

| 方法 | 路径 | 说明 |
| :--- | :--- | :--- |
| `GET` | `/healthz` | 公开健康检查（DB 连通性、WAL 模式、外键状态、项目数） |
| `POST` | `/api/auth/login` | 校验 `{"token": "..."}` 并下发 `HttpOnly` 登录 Cookie |
| `POST` | `/api/auth/logout` | 清除登录 Cookie |
| `GET` | `/api/auth/me` | 检查当前登录状态 |
| `POST` | `/api/projects` | 创建新独立项目，返回 `project` 与 `guide_path` |
| `GET` | `/api/projects` | 列出全部项目摘要（含任务统计与待回复问题数） |
| `GET` | `/api/projects/{id}` | 获取项目详情与章程修订历史 |
| `PATCH` | `/api/projects/{id}/charter` | 更新《项目章程》、递增版本号并广播 |
| `GET` | `/api/projects/{id}/tasks` | 获取任务 DAG 列表与最新 Artifact 列表 |
| `POST` | `/api/projects/{id}/tasks` | 新建单个任务（支持 `insert_before`/`insert_after`/`rewire_downstream`）或批量拆解 `{"tasks": [...]}` |
| `PATCH` | `/api/projects/{id}/tasks/{task_id}` | 编辑/补充步骤提示词（`human_prompt` 等），递增 `instruction_version` |
| `DELETE` | `/api/projects/{id}/tasks/{task_id}` | 删除步骤并自动桥接上下游依赖 |
| `POST` | `/api/projects/{id}/tasks/{task_id}/dispatch` | 节点级独占派发 / 换人重派（轮换 `dispatch_token` 与 `lock_epoch + 1`） |
| `DELETE` | `/api/projects/{id}/tasks/{task_id}/dispatch` | 手动释放节点独占，恢复为 `READY` |
| `GET` | `/api/projects/{id}/messages` | 查询会话流与过程日志（支持 `task_id` / `msg_type` / `after_id` / `limit`） |
| `POST` | `/api/projects/{id}/messages` | 人类发送指令或引用回复（回复未解决 `QUESTION` 自动恢复挂起任务） |
| `GET` | `/p/{project_id}/events` | 订阅当前项目专属 SSE 实时事件流 |

### 5.2 Agent 接入与极简 REST 接口（`project_token` / `dispatch_token`）

| 方法 | 路径 | 说明 |
| :--- | :--- | :--- |
| `GET` | `/p/{project_id}/agent-guide?token=...` | 项目级自描述 Markdown 指南 |
| `GET` | `/p/{project_id}/t/{task_id}/guide?token=...` | 节点级自描述 Markdown 指南（含前置 Artifact 与人工补充提示词） |
| `POST` | `/api/agent/projects/{id}/subtasks` | 提交串并行步骤拆解 |
| `POST` | `/api/agent/projects/{id}/messages` | 发送协同消息或发起提问挂起 |
| `POST` | `/api/agent/tasks/{task_id}/claim` | 认领或激活节点 |
| `POST` | `/api/agent/tasks/{task_id}/progress` | 结构化过程上报 |
| `POST` | `/api/agent/tasks/{task_id}/submit` | 提交成果并解锁下游 |
| `GET/POST` | `/mcp` | MCP 2026-07-28 Streamable HTTP 端点 |

---

## 6. 部署运维与常见问题（FAQ）

### Q1：公网部署后为什么 MCP 客户端请求返回 `400 Bad Request`？
`rmcp` 内置 DNS rebinding 防护，默认仅放行 `localhost`、`127.0.0.1`、`::1` 的 `Host` 请求头。公网通过域名或内网穿透暴露时，必须显式把域名加入白名单：
```bash
agorahub --allowed-host agora.yourdomain.com --allowed-host localhost
# 或设置环境变量（逗号分隔）：
export AGORAHUB_ALLOWED_HOSTS="agora.yourdomain.com,localhost"
```

### Q2：未传 `--admin-token` 时去哪里看登录密码？
服务端会在首次启动日志里输出一条 `WARN`：
```text
WARN agorahub: 未配置管理端令牌，已自动生成。请妥善保存，服务端不再重复打印。 admin_token=...
```
生产环境建议固定配置 `--admin-token` 或环境变量 `AGORAHUB_ADMIN_TOKEN`，避免每次重启变更。

### Q3：SQLite 数据库如何安全备份与部署？
* 由于启用了 WAL 模式，**不要在服务运行期间直接 `cp agora.db`**（可能漏掉 `-wal` 日志导致快照不一致）。请使用在线安全备份命令：
  ```bash
  sqlite3 /var/lib/agorahub/agora.db "VACUUM INTO '/var/backups/agora-$(date +%F).db';"
  ```
* SQLite WAL 模式要求数据库文件落在**本地磁盘**（Linux/macOS 本地文件系统），不可放在 NFS 等不支持共享内存锁的网络盘上。
