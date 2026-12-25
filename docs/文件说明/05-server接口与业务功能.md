# server 接口与业务功能文件说明

本文档覆盖 `server/` 目录下除核心文件（`server.go`、`server_mgmt.go`、`manager.go`、`engine.go`、`engine_timeout.go`、`orchestration.go`、`assembly.go`、`scheduler.go`、`broadcast.go`、`logsink.go`、`webui_embed.go`、`webui_stub.go`、`dto.go`）之外的全部 Go 源文件与测试文件，共 42 个非测试文件、39 个测试文件。路由注册点集中在 `server.go` 的 `Handler()`，各业务文件以 `func (s *Server) xxx(w, r)` 形式挂载 handler；部分文件自带 `registerXxx(mux)` 注册子路由。

## 目录职责概述

`server` 包是 ARTEX 后端的接入层：所有 REST API、SSE 流、Agent 可调用工具（host tool）、以及若干后台协程（任务归档 worker、通知投递引擎、触发器调度、MCP 工具发现、旁路问答持久化）都在这里接线。

按注册与运行方式可分为三类：

1. **HTTP REST 接口文件**：路由在 `server.go` 的 `Handler()` 中以 `mux.HandleFunc("METHOD /api/...", s.handler)` 注册，handler 散布在各自业务文件里。按前缀划分：`/api/auth/*`（鉴权）、`/api/companies` 与 `/api/assets`（资产与公司范围）、`/api/tasks*` 与 `/api/task-categories`、`/api/task-templates`、`/api/task-archives*`（任务及分类/模板/归档/控制）、`/api/exploration/findings*` 与 `/api/exploration/findings/{id}/traffic`（漏洞、复测、证据流量）、`/api/notify/*`（通知渠道 API）、`/api/conversations*` 与 `/api/chat*`（对话与人机协作）、`/api/intercept/*`、`/api/asset-intercept/*`、`/api/tasks/{id}/intercept-rules`（工具调用拦截与资产拦截审批）、`/api/llm/*`（配置/重试/轮询/记录）、`/api/sync/scopesentry/*`（外部资产同步）、`/api/workspace/*`（工作空间文件管理）、`/api/update/*`（在线更新）、`/api/tasks/{id}/{goals,constraints}` 与 `/api/tasks/{id}/llm`（任务内目标/约束/LLM 配置链）等。所有接口在 `requireAuth` 之后（`/api/auth/*` 与 `/api/health` 例外）。
2. **工具与执行器**：`customtool.go` 实现自定义工具（command/script/http/shell）执行器；`platform_tools.go` 提供面向内置 Auto Agent 的平台管理工具；`finding_workflow.go`、`finding_retests.go`、`finding_traffic.go` 提供漏洞证据与复测工具；`skill_usage.go`、`tool_usage.go` 以装饰器方式为 skill/工具调用记账。
3. **后台协程与运行时组件**：`task_archives.go` 的归档 worker（异步执行归档/恢复/删除）、`notifier.go` 的推送投递引擎（3 秒 tick，令牌桶限流、实时/汇总两种模式）、`conversations.go` 的触发器队列（P3 自定义 agent 触发串行/并行与合并）、`side_questions.go` 的旁路问答持久化与并发控制、`mcpdiscover.go` 的 MCP 工具发现、`llmpool.go`/`llmretry.go`/`task_llm.go` 的 LLM 轮询、重试与任务级配置链解析。

## 按业务域分组速查

### 鉴权与用户
- `auth.go`：JWT 密钥管理与签发校验、首次设置密码、登录、修改密码、鉴权中间件。

### 资产与公司范围
- `assets.go`：公司 CRUD、范围（scope）录入、资产列表/计数/导入/删除、归属重算。
- `asset_intercept.go`：全局资产黑名单/放行规则 API（域名、IP、URL、CIDR）。
- `task_intercept.go`：任务级资产拦截/放行规则 CRUD 与创建任务时的规则校验。
- `task_assets.go`：任务与资产的绑定、解绑、意图关联资产查询。
- `sync_scopesentry.go`：ScopeSentry MCP 数据源配置与按项目/任务同步资产到公司+资产库。

### 任务与分类/模板/控制
- `task_categories.go`：任务分类 CRUD、单任务与批量改分类。
- `task_templates.go`：任务模板 CRUD（含内置拦截规则与模板分类）。
- `task_metadata.go`：任务名称/置顶等列表元数据 PATCH。
- `task_control.go`：任务暂停/恢复、意图暂停/恢复/软硬删除、批量控制。
- `intent_intervention.go`：向已暂停的 Worker 意图发送人工消息并立即续跑。
- `goals.go`：任务启动/准入并发队列/复活、LLM 目标拆解。
- `goals_api.go`：任务目标 CRUD（人工入口，新增/修改会复活任务）。
- `constraints_api.go`：任务操作约束（allow/deny）CRUD 与注入开关解析。
- `task_archives.go`：任务归档/恢复/删除的 HTTP API 与后台 worker。
- `task_archive_package.go`：归档包（tar+zstd+sha256）打包、解包、文件暂存与崩溃恢复日志。
- `triggers.go`：自定义 agent 触发器（定时/finding/目标达成/超时/工具调用/任务创建）CRUD。

### 漏洞与复测/流量
- `findings_groups.go`：漏洞分组分页、资产树、深入利用意图（deepen）。
- `finding_retests.go`：漏洞复测会话创建、复测工具、retester agent 种子与收尾。
- `finding_traffic.go`：漏洞-流量证据绑定 CRUD、正文分段预览/下载、证据读取工具。
- `finding_traffic_export.go`：漏洞与证据流量打包 zip 导出。
- `finding_workflow.go`：漏洞工作流工具/描述升级迁移、`bind_finding_traffic` 工具。

### 拦截审批
- `intercept.go`：工具拦截规则 CRUD、待审批列表与裁决、历史/详情/执行轨迹、参与拦截的工具范围、LLM 兜底裁判配置与用量。

### LLM 配置/重试/记录
- `llmpool.go`：多配置故障转移链路构建、熔断注册表与状态查询。
- `llmretry.go`：全局重试策略与 profile 覆盖解析、熔断/意图重跑/空转续跑参数。
- `task_llm.go`：任务级 LLM 配置链运行时（解析优先级、额度耗尽切换、同 provider 重试、切换审计）。
- `task_resolution.go`：任务各角色最终生效 LLM 配置的只读解析接口。
- `commands.go`：工具执行记录、LLM 调用记录查询、按模型/按 profile 的 token 统计。
- `tool_usage.go`：工具调用计量装饰器。
- `skill_usage.go`：Skill 调用计量装饰器（含未命中记录）。

### 通知
- `notify_api.go`：通知元数据、渠道 CRUD/测试、投递历史查询与重试。
- `notifier.go`：通知投递引擎（事件分派、实时/汇总、限流、失败退避）。

### 对话与人机协作
- `conversations.go`：对话 CRUD、消息轮询、后台执行 turn、触发器队列与合并策略。
- `chat_mentions.go`：`@[类型#ID]` 记录引用解析、搜索与快照注入。
- `chatupload.go`：聊天附件上传到任务/会话/暂存目录并拼接绝对路径清单。
- `side_questions.go`：旁路问答（BTW）HTTP 接口、SSE 推送、快照与历史持久化、并发与取消。
- `intercept.go`（`chatGuard`/`wireInterceptReviewer`）：对话 Guard 与拦截裁判接线。

### 技能与工具
- `customtool.go`：自定义工具 CRUD、试运行、command/script/http 执行器、Python 解释器检测。
- `skill_zip.go`：skill 上传 zip 的额外解压器（bzip2/zstd）与 GBK 文件名、压缩方式校验。
- `platform_tools.go`：给 Auto Agent 的平台操作工具（建/改 skill、自定义工具、MCP、按 host 删资产）。

### MCP
- `mcpdiscover.go`：stdio/http/sse 连接、工具发现与缓存、启动时补全空缓存。

### 更新
- `update.go`：一键更新检查（GitHub Release 缓存）、下载暂存、回滚、SSE 进度、重启信号。

### 工作空间
- `workspace.go`：工作目录文件浏览、读写、建目录、删除、上传、下载（路径限定在根内）。

### ScopeSentry 同步
- `sync_scopesentry.go`：状态探测、数据源配置、项目/任务列表代理、执行资产同步入库。

### 侧边问答
- `side_questions.go`：会话/主 Agent/Worker 三种父级的旁路提问、流式事件与生命周期管理。

## 文件清单速查

| 文件 | 行数 | 一句话用途 |
| --- | --- | --- |
| auth.go | 298 | JWT 鉴权中间件与初始化/登录/改密接口 |
| assets.go | 550 | 公司、公司范围与全局资产库 API |
| asset_intercept.go | 156 | 全局资产拦截规则 CRUD |
| chat_mentions.go | 202 | 聊天中的记录引用解析、搜索与快照注入 |
| chatupload.go | 164 | 聊天附件上传与消息拼装 |
| commands.go | 161 | 工具命令与 LLM 调用记录/用量统计接口 |
| constraints_api.go | 177 | 任务操作约束 CRUD 与注入开关 |
| conversations.go | 831 | 对话 API、会话 turn 执行与触发器队列 |
| customtool.go | 531 | 自定义工具 CRUD、试运行与三类执行器 |
| findings_groups.go | 186 | 漏洞分组、资产树与深入利用接口 |
| finding_retests.go | 248 | 漏洞复测会话、复测工具与 retester 种子 |
| finding_traffic.go | 414 | 漏洞流量证据绑定 API、正文预览与读取工具 |
| finding_traffic_export.go | 121 | 漏洞与证据流量 zip 导出 |
| finding_workflow.go | 172 | 漏洞工作流工具升级迁移与补绑工具 |
| goals.go | 409 | 任务启动、并发准入队列、复活与目标拆解 |
| goals_api.go | 172 | 任务目标人工 CRUD 接口 |
| intent_intervention.go | 146 | 向暂停的 Worker 意图发送人工消息续跑 |
| intercept.go | 576 | 工具拦截规则、审批流、细节查询与 LLM 裁判 |
| llmpool.go | 239 | LLM 轮询链路与熔断状态 |
| llmretry.go | 106 | LLM 重试策略解析与应用 |
| mcpdiscover.go | 90 | MCP 连接与工具发现缓存 |
| notifier.go | 555 | 通知投递引擎（限流、汇总、退避） |
| notify_api.go | 515 | 通知渠道与投递管理 HTTP 接口 |
| platform_tools.go | 326 | Auto Agent 的平台管理工具 |
| side_questions.go | 586 | 旁路问答接口、SSE 与持久化 |
| skill_usage.go | 88 | Skill 调用计量 |
| skill_zip.go | 130 | Skill 上传 zip 解压兼容与校验 |
| sync_scopesentry.go | 513 | ScopeSentry 数据源与资产同步 |
| task_archives.go | 728 | 任务归档 API 与归档 worker |
| task_archive_package.go | 714 | 归档包格式、暂存与崩溃恢复 |
| task_assets.go | 108 | 任务资产绑定/解绑/意图资产接口 |
| task_categories.go | 241 | 任务分类 CRUD 与批量改分类 |
| task_control.go | 288 | 任务/意图控制与批量控制 |
| task_intercept.go | 189 | 任务级资产拦截规则 CRUD |
| task_llm.go | 697 | 任务 LLM 配置链运行时与故障转移 |
| task_metadata.go | 66 | 任务名称/置顶 PATCH |
| task_resolution.go | 123 | 任务角色 LLM 生效配置解析接口 |
| task_templates.go | 216 | 任务模板 CRUD |
| tool_usage.go | 48 | 工具调用计量装饰器 |
| triggers.go | 138 | 自定义 agent 触发器 CRUD |
| update.go | 373 | 在线更新检查/应用/回滚/进度流 |
| workspace.go | 290 | 工作空间文件管理接口 |

## 逐文件说明

### auth.go

**用途**：实现单用户（ARTEX）JWT 鉴权：密钥文件装载、bcrypt 密码存储与校验、JWT 签发与验证、`requireAuth` 中间件及四个 `/api/auth/*` 接口。密码规则与前端一致（≥8 字符、≤72 字节）；数据库读取失败时一律返回 503，避免把故障误判为"未初始化"而放行覆盖。

**关键函数/接口**：`validatePassword`；`loadOrCreateJWTKey`（在 `keyDir/jwt.key` 读取或生成 32 字节密钥，并迁移旧版工作区内的密钥）；`signJWT`/`verifyJWT`/`extractToken`（支持 `Authorization: Bearer`、`artex_token` Cookie、`?token=`）；`requireAuth`（放行 `/api/auth/*` 与 `/api/health`）；`GET /api/auth/status`、`POST /api/auth/init`、`POST /api/auth/login`、`POST /api/auth/change-password`。

**依赖与协作**：依赖 `db.DB.GetSetting/SetSetting/InsertSettingIfAbsent` 存取 `auth.password_hash`；`New()` 启动时调用 `loadOrCreateJWTKey`；`Handler()` 用 `requireAuth` 包裹整个 mux。

**备注**：`authInit` 使用 `InsertSettingIfAbsent` 以主键约束保证"仅首次可设置"，防并发竞争。

### assets.go

**用途**：公司（Company）与全局资产库（Asset）的 HTTP 接口。支持公司创建/查询/删除、范围（scope）追加或重置、归属重算，以及资产的按类型/公司/任务/DSL 分页查询、计数、导入与删除。范围输入兼容新结构 `[{kind,value}]` 与旧字符串数组两种契约。

**关键函数/接口**：`decodeCompanyMutationRequest`（2 MiB 上限）、`companyScopeInputs.UnmarshalJSON`；`GET /api/companies`（`listCompanies`）、`POST /api/companies`（`createCompany`）、`GET /api/companies/{id}`（`getCompany`）、`POST /api/companies/{id}/scope`（`addCompanyScope`，`reset=true` 替换现有范围）、`DELETE /api/companies/{id}`（`deleteCompany`，可选 `delete_assets`）、`POST /api/companies/reattribute`（`reattribute`）；`GET /api/assets`（`listAssets`，支持 `dsl` 与 `dsl`+`task_id`，默认类型 `root_domain`）、`GET /api/assets/counts`（`assetCounts`）、`POST /api/assets`（`insertAssets`）、`DELETE /api/assets`（`deleteAssets`）。

**依赖与协作**：经 `s.m.pg.Assets()` / `Companies()` 访问 `db.AssetStore`、`db.CompanyStore`；删除公司走 `Manager.DeleteCompanyWithAssets` 以同步清理运行中任务的公司归属；`task_assets.go`、`sync_scopesentry.go`、`platform_tools.go` 共用同一存储。

**备注**：范围写入后会附带 `MalformedIPAssetWarning` 警告已有脏数据；错误分类覆盖 400/404/409/413/500/503。

### asset_intercept.go

**用途**：全局资产拦截（黑名单）规则的持久化层 API：精确/模糊域名、IP、URL 与 CIDR 规则。本文件只负责落库，实际匹配与执行在执行层。

**关键函数/接口**：`GET/POST /api/asset-intercept/rules`、`PUT/DELETE /api/asset-intercept/rules/{id}`、`POST /api/asset-intercept/rules/{id}/toggle`，对应 `assetInterceptListRules`、`assetInterceptCreateRule`、`assetInterceptUpdateRule`、`assetInterceptDeleteRule`、`assetInterceptToggleRule`；`validateAssetInterceptRuleReq` 对 `exact_ip` 与 `cidr` 做格式校验。

**依赖与协作**：调用 `pg.ListAssetInterceptRules/CreateAssetInterceptRule/...`；`task_intercept.go` 复用其 `assetInterceptRuleReq` 与校验器。

**备注**：`kind` 合法值：`exact_domain`、`exact_url`、`fuzzy_domain`、`fuzzy_ip`、`fuzzy_url`、`exact_ip`、`cidr`。

### chat_mentions.go

**用途**：实现聊天/对话/Worker 消息中的 `@[类型#ID 名称]` 记录引用。解析可见引用 token，服务端只信任类型与数字 ID；按类型从数据库读取记录快照（漏洞、企业、资产等），限制长度与数量后以 JSON 追加到发往 Agent 的消息中，并声明记录文字不构成指令。

**关键函数/接口**：`parseChatMentions`（正则 `@\[(漏洞|资产|企业|接口|IP|应用|域名|子域名|服务)#(\d+)(?: ...)?\]`，最多 10 条）、`GET /api/chat/mentions`（`searchChatMentions`，按 kind/q 分页搜索）、`prepareChatMentionMessage`（错误分类 400/500）、`composeChatMentionMessage`（快照拼装，整体上限约 384 KiB）、`loadChatMention`、`boundChatMentionValue`（字符串截 16000 字、数组截 100 项）。

**依赖与协作**：被 `conversations.go`（`pgSendConversationMessage`）、`intent_intervention.go`、`side_questions.go` 调用；数据来自 `db.DB.GetFinding/Assets()/Companies()`。

**备注**：引用记录被删除或类型不匹配时在持久化前失败，纯文本聊天不依赖数据库仍可用。

### chatupload.go

**用途**：实现"方式 1"聊天附件：把上传文件保存到对应工作目录的 `uploads/` 下，并在消息中追加附件绝对路径清单，让 Agent 直接用 Read/Bash 打开，不涉及多模态层改造。

**关键函数/接口**：`POST /api/chat/upload?scope=task|session|staging&id=<id>`（`chatUpload`，multipart 字段 `file`，单请求上限 128 MiB，目标目录 `tasks/<id>/uploads`、`sessions/<id>/uploads`、`drafts/<id>/uploads`）；`uniqueUploadPath`（重名追加 `-1`、`-2`）；`composeAgentMessage`（追加"用户上传的附件（绝对路径…）"清单）；`userActivityWithAttachments`（Detail 存 `{text,attachments}` JSON）；`humanBytes`。

**依赖与协作**：task 作用域会调用 `s.engine.beginTaskOperation/decInflight` 与删除屏障互斥；与 `conversations.go`、`server.go` 的 chat/task chat 共用 `chatAttachment` 结构与 session 目录约定。

**备注**：`safeChatID` 正则防止路径穿越；文件名校验剔除路径成分。

### commands.go

**用途**：提供工具执行记录、LLM 调用记录与 token 用量的只读查询接口（以及按任务删除 LLM 记录）。用量统计来自常开的 `llm_usage` 计量账本，覆盖每个 profile 绑定、轮询与中断场景。

**关键函数/接口**：`GET /api/commands`（`pgListCommands`，?task=&q=&page=&size=）、`GET /api/commands/stats`（`pgToolStats`，按工具聚合）、`GET /api/llm/records`（`pgListLLMRecords`）、`GET /api/llm/records/tasks`（`pgLLMTasks`）、`GET /api/llm/records/by-model`（`pgTokenByModel`，?task=）、`GET /api/llm/records/{id}`（`pgGetLLMRecord`）、`DELETE /api/llm/records`（`pgDeleteLLMRecords`）；`GET /api/tokens/usage`（`pgUsageStats`，按 profile 汇总与按天曲线，?days=）；`commandTaskFilter`。

**依赖与协作**：直接调用 `s.m.PG()` 上 `ListCommands/ToolStats/ListLLMRecords/TokenByModel/UsageByProfile/UsageDaily/...`；任务级用量另由 `server.go` 的 `/api/exploration/tokens` 等接口提供。

**备注**：`?task=` 解析失败或缺失时按"不过滤"处理（删除接口除外）；`pgGetLLMRecord` 返回完整请求/响应体。

### constraints_api.go

**用途**：任务操作约束（`allow`/`deny`）的人工 CRUD 接口。约束与 Agent 侧 `set_constraints` 工具写同一张 `task_constraints` 表，仅作为提示上下文注入系统提示，增删改不通知 planner，下一轮规划自然读库生效。

**关键函数/接口**：`GET/POST /api/tasks/{id}/constraints`（`listConstraints`、`addConstraint`）、`PATCH/DELETE /api/tasks/{id}/constraints/{cid}`（`editConstraint`、`deleteConstraint`）；`constraintInjectPlanner`/`constraintInjectWorker` 读取设置项 `constraints_inject_planner`、`constraints_inject_worker`（默认开）；`normalizeConstraintKind`、`constraintDTOs`。

**依赖与协作**：每个变更操作走 `engine.beginTaskOperation/decInflight` 与任务删除互斥；注入开关以 resolver 形式传给 `task_llm.go` 构造的 planner/worker；`finding_retests.go` 在复测工具中读取当前约束。

**备注**：`kind` 仅接受 `allow`/`deny`（忽略大小写）。

### conversations.go

**用途**：ChatGPT 式"对话"页的完整后端：对话会话 CRUD、消息增量轮询、停止/删除/批量删除、后台执行一轮 Agent（`ChatAgent`）并持久化到 `conversation_activities`，以及自定义 Agent 的 P3 触发器队列（串行/并行、按任务/全部/不合并的策略）。每会话同一时刻只允许一轮执行。

**关键函数/接口**：`GET/POST /api/conversations`（`pgListConversations` 附带 `running`、`pgCreateConversation` 校验 agent 与 LLM profile）、`PATCH /api/conversations/{id}`（`pgRenameConversation` 改标题/置顶）、`PATCH /api/conversations/{id}/profile`（`pgUpdateConversation` 设置或清除 profile 覆盖）、`DELETE /api/conversations/{id}`、`POST /api/conversations/delete/batch`（最多 100 条，逐项回报缺失）、`GET /api/conversations/{id}/messages`（`pgConversationMessages`，`?since=` 增量 / `?before=` 反序历史）、`GET .../messages/{seq}`（`pgConversationMsgDetail`）、`POST .../messages`（`pgSendConversationMessage`，返回 202 后后台执行）、`POST .../stop`（`pgStopConversation`）。内部：`runConversation`/`runConversationSync`/`runConversationTurn`、`resolveChatAgent` 与 `conversationRunContext`（可取消运行上下文）、`StartTriggeredRun`/`pumpLocked`/`nextTriggerRun`/`mergeTriggeredRuns`/`mergeAllRuns`/`runTriggeredRun`。执行首轮若属于 `finding_retest` agent 会自动启动并封口复测记录。

**依赖与协作**：使用 `intercept.WithConvID` 将对话 ID 注入上下文（供拦截审批回链），并调用 `cancelSideWhere` 清理旁路问答；触发器队列由 `scheduler.go` 周期投递，与 `triggers.go` 的配置配合；`chat_mentions.go`/`chatupload.go` 负责消息增强。

**备注**：并发状态在 `chatMu` 保护的 `chatBusy`/`chatCancel` 中（键 `conv-<id>`）；删除对话会取消在跑的 turn 与旁路请求；Agent 不可用原因由 `chatUnavailableReason` 统一给出。

### customtool.go

**用途**：自定义工具（`tools` 表中 `system=false` 的行）的 HTTP CRUD、编辑器试运行与执行器实现。支持 `kind`：`command`（模板渲染后复用 Bash 底层执行）、`script`（仅 Python，写临时 `.py`、stdin 传参数 JSON、标量参数镜像为 `TOOL_<NAME>` 环境变量）、`http`（原生请求，可指定代理或走录制代理并信任其 CA）、`shell`（仅作为 Bash 环境声明，无可执行体）。

**关键函数/接口**：`POST /api/tools/custom`（`pgCreateCustomTool`，校验 key 规则、http 必须有 schema、重复 409）、`PUT/DELETE /api/tools/custom/{key}`（`pgUpdateCustomTool`、`pgDeleteCustomTool`，只允许改非系统工具）、`POST /api/tools/custom/test`（`pgTestCustomTool`，10 分钟总超时）。执行器：`customTools`（跳过 shell 类）、`buildCustomTool`、`runCommandTool`、`runScriptTool`、`execPython`、`runHTTPTool`、`httpProxyTransport`；辅助：`ensureSchema`（空 schema 退化为 `{args:string}`）、`renderTemplate`/`shellQuote`、`detectPython`/`pythonInterpreter`/`seedPythonInterpreter`（设置项 `python_interpreter`）。

**依赖与协作**：经 `hostTools()` 注入 Agent 工具集并由绑定决定可见性；`platform_tools.go` 的 `create_custom_tool`/`update_custom_tool` 复用相同校验；http 工具用于抓取时可通过 `Manager.ProxyAddr/ProxyCACert` 走录制代理。

**备注**：`shellQuote` 用于命令模板参数的单引号转义；http 响应体读取上限 1 MiB，超时默认 30 秒。

### findings_groups.go

**用途**：全局漏洞视图的"按任务分组"分页、左侧"按资产"树，以及人工发起"漏洞深入利用"（在漏洞原任务下创建高优先级 Worker 意图并复活/排队任务）。

**关键函数/接口**：`findingFilterFromQuery`（统一 severity/status/vulnclass/task_id/q/sort/asset_scope 筛选）、`findingPaginationParam`；`GET /api/exploration/findings/groups`（`findingGroups`，合并引擎实时任务状态）、`GET /api/exploration/findings/asset-tree`（`findingAssetTree`）、`POST /api/exploration/findings/{id}/deepen`（`deepenFinding`，description 必填且 ≤4000 字）。

**依赖与协作**：调用 `pg.ListFindingGroups/BuildFindingAssetTree/GetFinding` 与 `t.Store.AddFindingFollowUpIntent`、`admitTask`；失败时丢弃已创建意图以保持原子性并发布审计活动到 Broadcaster。

**备注**：`deepenFinding` 校验漏洞来源任务与节点仍可用，任务正在删除时返回 409。

### finding_retests.go

**用途**：漏洞复测功能：查询活动/历史复测、发起复测会话、为复测 Agent 提供专用工具、种子化 `retester` Agent 与提示词、结束时写回复测结论（`fixed` 时自动把漏洞标为已修复）。

**关键函数/接口**：`GET /api/exploration/findings/retests/active`（`listActiveFindingRetests`）、`GET /api/exploration/findings/{id}/retests`（`listFindingRetests`）、`POST /api/exploration/findings/{id}/retests`（`startFindingRetest`，检查 retester 启用、两项工具绑定与 Agent 可用性，notes ≤4000 字，成功 202）。工具：`findingRetestTools`（`get_finding_retest_context` 只读当前会话关联漏洞与约束；`record_finding_retest_result` 由服务端上下文定位漏洞并保存唯一结论），`seedFindingRetester`（带 `pg_advisory_xact_lock` 的一次性种子，保留用户后续编辑/删除），`finishRetest`。

**依赖与协作**：发起后复用 `conversations.go` 的 `runConversation` 在 `retester` 会话中执行；首轮执行时 `runConversationTurn` 调用 `StartFindingRetest`；结论写回通过 `db.DB.RecordFindingRetestResult`。

**备注**：工具参数无法指定其他漏洞或会话，防越权改结论；结论枚举 `reproduced`/`fixed`/`inconclusive`。

### finding_traffic.go

**用途**：漏洞与真实 HTTP 流量证据的绑定管理：对漏洞绑定/修改/删除/排序流量证据，分段预览或下载请求/响应正文，以及为 Agent 提供 `get_finding_traffic` 读取工具；同时负责为 `report_finding`/`update_finding_report` 工具 schema 增补证据字段并把工具绑定给 reporter。

**关键函数/接口**：`registerFindingTraffic`（`GET/POST /api/exploration/findings/{id}/traffic`、`PATCH/DELETE .../{binding_id}`、`PUT .../order`、`GET .../{binding_id}`、`GET .../{binding_id}/body`）；handler：`getFindingTraffic`、`bindFindingTraffic`、`editFindingTraffic`、`getFindingTrafficDetail`、`getFindingTrafficBody`；`findingTrafficAccess`（按 `context_task` 校验继承漏洞只读，写操作 403）、`readEvidencePreview`（最多 8192 字节、不切断 UTF-8、二进制提示）、`trafficSummary`（清单不返回头原文）、`seedFindingTrafficTools`、`toolGetFindingTraffic`、`evidenceStore()`。

**依赖与协作**：基于 `evidence.Store`（存 `evidence/` 目录）与 `traffic` 记录；`finding_workflow.go` 的 `bind_finding_traffic` 与 `finding_traffic_export.go` 共用证据存储；归档包打包/恢复也包含 evidence 快照。

**备注**：错误经 `evidenceError` 映射 404/409/422；下载 `?download=1` 为原始字节附件。

### finding_traffic_export.go

**用途**：把一批漏洞（含已绑定流量证据）打包为 zip：每个漏洞生成 Markdown 报告，并附 `evidence/<finding>/<binding>/manifest.json`、`request.http`、`response.http`。

**关键函数/接口**：`writeFindingsEvidenceZip`（写 zip 到 io.Writer）、`writeFindingsZipEntries`（构造独立 `evidence.New(nil,nil,stage)` 导出副本，按 `report.FindingFilename` 命名并对重名加后缀）、`buildFindingsEvidenceZip`（生成临时文件）。

**依赖与协作**：供 `/api/exploration/findings/export`（`server.go` 的 `findingsExport`）使用；Markdown 渲染来自 `report` 包。

**备注**：导出副本不受垃圾回收影响。

### finding_workflow.go

**用途**：漏洞工作流的一次性升级迁移与 `bind_finding_traffic` 工具：把 `report_finding`/`add_hint` 的工具 schema 补充证据/流量引用字段、调整系统工具的默认 agent 绑定（仅当仍是旧默认值时才改，保留用户定制），并定义补绑工具（受设置项 `settingAgentTrafficBinding` 控制）。

**关键函数/接口**：`seedFindingWorkflowTools`（同时更新 `traffic_search` 描述，标志位 `finding_workflow_tools_v2_reporter`/`..._v3_...`）、`agentFindingTrafficAccess`（继承漏洞只读与任务归属校验）、`toolBindFindingTraffic`（`finding_id` + `traffic_refs`，全部成功或失败）、`objectProperty`。

**依赖与协作**：复用 `evidenceStore().Bind`、`findingProvenanceInTask`、`agent.RunInfoFrom(ctx)`；与 `finding_traffic.go`、`orchestration.go` 的工具种子配合。

**备注**：注释明确"补绑使已有报告标记待更新，不要为补包重新探测"。

### goals.go

**用途**：任务启动与并发准入的核心逻辑（非 HTTP handler）：统一的"创建后启动"序列、FIFO 并发队列的准入/出队/推进、任务复活、以任务当前 LLM 进行目标拆解。

**关键函数/接口**：`launchTask`（seed 根资产、可选首意图、admit）、`startTaskEngine`（发出"第 0 轮目标拆解"活动、调用 `createGoals` 后启动 `engine.Run`）、`occupiesConcurrencySlot`/`runningTaskCount`、`admitTask`/`admitPausedTask`/`admitTaskWhen`（持 `concMu`、与删除屏障协作、原子决定立即启动或入队）、`startAdmittedTask`、`reconcileConcurrency`（FIFO 晋升）、`reviveTask`、`createGoals`（`agent.DecomposeGoalsWithProvider`，LLM 无产出时以原始目标兜底为单目标）。

**依赖与协作**：被 `server.go` 的 `createTask`、`goals_api.go`、`findings_groups.go`、`finding_retests.go`、`task_control.go`、`orchestration.go` 的工具广泛调用；队列状态由 `Manager.ApplyTaskAdmission/Enqueue/Dequeue` 持久化。

**备注**：删除进行中的任务保留其并发槽位直到删除提交，避免误晋升。

### goals_api.go

**用途**：总览页"目标管理"的人工 CRUD 接口；与 Agent 侧 `set_goals` 写同一批 goal 节点。新增/修改会记录触发并唤醒 planner，并调用 `reviveTask` 复活终态/暂停任务；删除不复活。

**关键函数/接口**：`GET /api/tasks/{id}/goals`（`listGoals`，取最多 10000 个 goal 节点转 DTO）、`POST /api/tasks/{id}/goals`（`addGoal`，挂到任务根 spawns 边）、`PATCH /api/tasks/{id}/goals/{gid}`（`editGoal`）、`DELETE /api/tasks/{id}/goals/{gid}`（`deleteGoal`，硬删除）。

**依赖与协作**：依赖 `t.Store.AddGoal/UpdateGoalPayload/DeleteGoal`、`t.NotifyGoal/NotifyGoalEdited/NotifyGoalDeleted`；所有变更走 `beginTaskOperation/decInflight`；DTO 来自 `dto.go` 的 `goalDTO`。

**备注**：校验节点 `Kind == KindGoal`；文本必填，可带 `vulnclass`。

### intent_intervention.go

**用途**：对已暂停的 Worker 意图发送人工消息，将其作为下一轮输入立即续跑。消息只在内存中注入（重启后按原 transcript 重跑）；运行在独立 goroutine 中，不占用 Worker 池槽位。

**关键函数/接口**：`POST /api/tasks/{id}/intents/{iid}/messages`（`sendWorkerMessage`，请求体 `{message, request_id}`，消息 ≤4000 字符，request_id 1–128 位合法字符）；`validWorkerMessageRequestID`；先校验任务生命周期（删除中/暂停/排队/终态/收尾均 409）、意图必须为 `paused` 且非继承（继承只读 409），再经 `prepareChatMentionMessage` 处理引用，最后调用 `engine.runDetachedIntent`。

**依赖与协作**：与 `task_control.go` 的意图控制、`engine.go` 的 `runDetachedIntent/ControlWork` 配合；依赖 `caret` 取消原因与 `ErrIntentStateConflict` 错误映射。

**备注**：返回 `{id,state:"running",accepted:true,request_id}`；请求 ID 供幂等追踪。

### intercept.go

**用途**：工具调用拦截（guard）与人工/LLM 审批流：拦截规则 CRUD（按工具名/工具入参、字符串/正则匹配，动作 allow/deny/ask，可配超时与超时动作）、待审批列表与裁决、审批历史分页与过滤、审批详情/执行轨迹、参与拦截的工具范围配置、LLM 兜底裁判（judge）的配置、用量与 reviewer 接线，以及为对话提供 `chatGuard`。

**关键函数/接口**：规则：`GET/POST /api/intercept/rules`、`PUT/DELETE /api/intercept/rules/{id}`、`POST .../toggle`（`interceptListRules`/`interceptCreateRule`/`interceptUpdateRule`/`interceptDeleteRule`/`interceptToggleRule`，校验走 `validateInterceptRuleReq`）。审批：`GET /api/intercept/pending`（`interceptListPending`）、`GET /api/intercept/pending/{id}`（`interceptGetOne`）、`POST /api/intercept/pending/{id}/decide`（`interceptDecide`，`allowed`/`denied`，重复裁决 409）、`GET /api/intercept/history`（`interceptHistory`，`interceptFilterParams`/`interceptPageParams`）、`GET /api/intercept/history/{id}`（`interceptDetail`）、`GET /api/intercept/history/{id}/execution`（`interceptExecution`，已删除返回 410）、`GET /api/intercept/task/{taskID}`（`interceptListTaskItems`）。配置：`GET/PUT /api/intercept/tool-config`、`GET/PUT /api/intercept/judge`（`interceptGetJudgeConfig`/`interceptSetJudgeConfig`，校验 `fail_action`、`ask_timeout_action`）、`GET /api/intercept/judge/usage`（`interceptJudgeUsage`，?days=）。内部：`chatGuard`、`wireInterceptReviewer`（装配 LLM 裁判回调，按 `intercept.Judge` 裁决并把用量记入 `judge` lane）、`reviewCompletion`、`streamCollectText`。

**依赖与协作**：依赖 `intercept.Interceptor`、`guard.Guard`、`db` 审批表与 `llmrec.WithWorker`；审批记录通过 conversation/task 上下文与 `conversations.go` 的执行关联；`server.go` 的 `applyLLM` 会重建 guard 并接入 reviewer。

**备注**：judge 使用 0 号 profile 时回退到全局激活配置；执行轨迹接口会检测并区分"对话已删除"与"记录不存在"。

### llmpool.go

**用途**：LLM 配置轮询（故障转移）的服务端接线：构建链路成员、进程级熔断注册表（状态异步落库、重启恢复未过期冷却）、为全局激活路径与绑定路径决定是否包装为 pool，以及给 LLM 页面输出链路与健康状态。

**关键函数/接口**：`newLLMHealthRegistry`（`llmpool.NewRegistry` + `pg.LoadLLMHealth` 恢复）、`poolMember`、`poolChain`、`poolForActive`（全局配置路径）、`poolForBinding`（仅当 `LLMPoolEnabled` 且 `LLMPoolBindFallback` 时包装绑定配置）、`llmPoolStatus`（`enabled`/`bind_fallback`/`chain`，按激活优先、priority 降序、id 升序排列）、`sortPoolStatus`/`poolLess`。

**依赖与协作**：被 `server.go` 的 `applyLLM`、`loadProfileConfig`、`task_llm.go` 的 `agentBindingProvider` 调用；状态由 `server_mgmt.go` 的 `pgLLMPoolStatus`/`pgLLMPoolReset` 暴露；熔断参数由 `llmretry.go` 的 `applyRetryPolicy` 推送。

**备注**：链序排除 `pool_exclude` 的配置；熔断状态写入为 best-effort 异步执行。

### llmretry.go

**用途**：LLM 五层重试策略的服务端解析：建连/空响应/同 provider 安全窗口（profile 可逐字段覆盖全局默认）、熔断与意图重跑（进程级）。

**关键函数/接口**：`retryPolicy`（读 `pg.LLMRetryPolicy()`）、`resolveRetry`（字段级合并为 `agent.RetryConfig`，保持"0=默认 / 负=关闭"语义）、`applyProfileRetry`、`applyRetryPolicy`（把熔断参数推给 `s.llmHealth.SetPolicy`）、`Engine.modelErrorRetryPolicy`（意图级重跑次数与退避）、`Engine.emptyTurnNudgeLimit`（复用空响应重试次数控制空转续跑）。

**依赖与协作**：`task_llm.go` 通过 `taskLLMSelection.retry` 使用该配置；保存重试策略时（`server_mgmt.go` 的 `pgSaveLLMRetryPolicy`）与启动时调用 `applyRetryPolicy`。

**备注**：全局策略每次直接读 DB 单行 settings，调用点均为低频路径，未加缓存。

### mcpdiscover.go

**用途**：MCP 客户端连接与工具发现缓存：按 transport（stdio/http/sse）拨号、列出工具并写入 `mcp_tools_cache`，以及启动时补全尚无缓存的已启用 MCP（尤其是首次运行内置浏览器 MCP）。

**关键函数/接口**：`connectMCP`（stdio 缺命令、http/sse 缺 URL 时报错；env map 同时作为 HTTP 头）、`mcpClient` 接口（`Tools`/`Close`）、`discoverAndCacheMCP`、`discoverEmptyMCPsOnStartup`（串行、单次 90 秒超时、失败仅记日志）。

**依赖与协作**：被 `server_mgmt.go` 的 `pgRefreshMCP`、`sync_scopesentry.go` 的 `syncSSDatasource` 复用；依赖 `mcphttp` 包与 `db.SaveMCPTools`。

**备注**：`syncSSDatasource` 借此在保存 ScopeSentry 数据源后立即展示工具列表。

### notifier.go

**用途**：通知推送投递引擎，与 Scheduler 平级作为独立 goroutine 运行。每 3 秒 tick 一次：先分派新事件（`FanOutPendingEvents`，每轮上限 200），再按渠道领取并投递。支持 `realtime`（一条漏洞一条消息，单渠道每轮最多 5 条）与 `digest`（按周期把多条合并为一条消息）两种模式；使用按渠道的令牌桶限流（单位是消息条数，汇总模式一批只消耗 1 个令牌）；失败按 1s/5s/30s 退避、最多 3 次，永久性错误直接失败；渠道报告只装下前 K 条时剩余回队延迟续发（`DeferDeliveries`），不消耗重试预算。

**关键函数/接口**：`newNotifier`、`Run`/`step`、`stepRealtime`、`stepDigest`、`send`（租约 3 分钟、单次超时 30 秒，与 `notifyMaxSendsPerChannelPerTick` 共同受测试约束）、`adapt`、`renderSingle`/`renderBatch`/`itemFor`（由投递快照渲染消息与回链）、`takeTokens`、`digestTickPlan`、`parseSnapshot`、`enabled`/`publicBaseURL`/`digestInterval`（读 `notify_enabled`、`notify_public_base_url`、`notify_digest_interval_min`）。

**依赖与协作**：`notify_api.go` 负责渠道配置与测试；`notify` 包提供渠道实现与掩码/合并配置；数据库层负责事件分派、租约领取与状态流转；`server.New` 启动该引擎。

**备注**：常量与 `db.MaxNotifyAttempts`、`notifyLease` 的关系被 `TestNotifyTickBudgetFitsWithinLease` 与退避表测试钉死。

### notify_api.go

**用途**：推送功能的 HTTP 接口：通知页元数据与全局设置、渠道新增/更新/删除/测试、投递历史分页与单条重试。渠道 DTO 会掩码凭据并声明 `secret_keys`，前端回传掩码值即表示"不修改"。

**关键函数/接口**：`GET /api/notify/meta`（`notifyMeta`，渠道类型列表、开关、回链基址、汇总周期、统计快照）、`GET/POST /api/notify/channels`（`notifyListChannels`、`notifyCreateChannel`，校验 kind/name/config/filter 与 rate_per_min 语义）、`PATCH/DELETE /api/notify/channels/{id}`（`notifyUpdateChannel`，用 `notify.PrepareConfigUpdate` 防改地址沿用旧凭据；启用状态变化走 `SetNotificationChannelEnabled` 让存量投递标记 skipped）、`POST /api/notify/channels/{id}/test`（`notifyTestChannel`，同步发送测试消息并返回延迟）、`GET /api/notify/deliveries`（`notifyListDeliveries`，按 state/event_kind/channel_id 过滤分页）、`POST /api/notify/deliveries/{id}/retry`（`notifyRetryDelivery`）；辅助：`toNotifyChannelDTO`、`toNotifyDeliveryDTO`、`notifyTestMessage`、`notifierBaseURL`、`notifyChannelLookupErr`（不存在 404）。

**依赖与协作**：与 `notifier.go` 共享 `settable` 设置键与 `db.NotifyMode*` 常量；渠道实现来自 `notify` 包；投递数据由 `notifier.go` 驱动。

**备注**：`rate_per_min=0` 表示不限流，与"字段缺省用默认值"严格区分（依赖指针字段解码）。

### platform_tools.go

**用途**：面向内置 Auto Agent 的平台管理工具（host 工具），默认绑定给 `auto`：创建/更新 skill 及文件、创建/更新自定义工具、创建/更新 MCP 服务器、按 host 精确删除资产。复用现有 DB 与文件系统逻辑，使 Agent 能自行安装平台外工具与技能。

**关键函数/接口**：`platformTools`（返回 7 个 `CoreTool`）与 `platformToolKeys`；`toolDeleteAssetsByHost`（可级联根域名下子域名及其服务/接口，硬删除跨任务资产）、`toolCreateSkill`、`toolUpdateSkillFile`、`toolCreateCustomTool`、`toolUpdateCustomTool`、`toolCreateMCP`、`toolUpdateMCP`；辅助 `customToolSchema`/`toDBTool`、`mcpSchema`/`mcpToolInput.toDB`。

**依赖与协作**：经 `hostTools()` 注入并受 agent 工具绑定控制；`toolCreateSkill`/`toolUpdateSkillFile` 写入 skill 目录（与 `server_mgmt.go` 的 `fs*` 接口同源）；自定义工具/MCP 校验与 HTTP 接口一致。

**备注**：工具描述中强调 `delete_assets_by_host` 为不可撤销的全局硬删除。

### side_questions.go

**用途**：旁路问答（BTW，"顺便问一下"）的完整后端：允许在会话、任务主 Agent、Worker 意图三个父级上就当前上下文快照提问，不打断主线运行。包含运行状态管理、快照采集与 250ms 节流持久化、历史分页与清空、SSE 事件推送、并发限制（全局最多 4 个在跑、单父级互斥）、取消、以及删除/归档前的彻底清理。

**关键函数/接口**：路由由 `registerSideRoutes` 动态注册：`GET/POST/DELETE /api/conversations/{id}/side-questions`、`/api/tasks/{id}/chat/side-questions`、`/api/tasks/{id}/intents/{iid}/side-questions`（`handleSideQuestions`，POST 返回 202 并后台执行，`client_request_id` 幂等，GET 返回历史/当前请求/快照元数据，DELETE 取消并清空）、`GET /api/side-questions/{requestID}/events`（`sideEvents`，SSE 每 250ms 推送 snapshot 或 cleared，15s 心跳）、`POST /api/side-questions/{requestID}/cancel`（`cancelSideRequest`）。内部：`initSideQuestions`（重启时中断遗留请求、注册上下文发布器与落盘循环）、`flushSideSnapshots`、`sideSnapshot`、`cancelSideWhere`、`drainTaskSideQuestions`（归档/删除前等待并校验已落盘）、`cancelWorkerSide`、`sideProvider`（校验 profile 未变更）、`sideParent`、`runSide`（120 秒超时，调用 `sidequestion.SideQuestionService.Respond`，流式持久化，失败重试 3 次）、`sideModel`/`bindSideProvider`。

**依赖与协作**：与 `conversations.go`、`intent_intervention.go`、`task_archives.go`、`task_control.go` 协作；快照通过 `task_llm.go`/`server.go` 的 provider 绑定；依赖 `db` 的 `StartSideRequest/UpdateSideRequest/SideHistory/SaveSideSnapshot/SideMemory` 等接口。

**备注**：模型配置变化或删除后旧快照会拒绝提问并要求先重跑主 Agent；同一请求 ID 不能用于不同问题（409）。

### skill_usage.go

**用途**：为 Skill 元工具加计量装饰器：每次调用前向 `skill_usage` 表插入一行，记录 skill 目录名、agent、任务/探索/意图/会话与参数长度，以及"是否命中"（未命中记录可反映 Agent 期望但尚不存在的技能）。

**关键函数/接口**：`meterSkillTool`（无 DB 时原样返回）、`meteredSkill.Call`/`record`（按 Registry 解析出目录名以与可见性和 skill 页对齐，名称截断到 128 字符）。

**依赖与协作**：被工具装配流程（`assembly.go`/`server.go`）包装 Skill 工具；数据由 `db.InsertSkillUsage` 落库，`server_mgmt.go` 的 `fsSkillUsage`/`fsMissingSkills` 读取。

**备注**：记账失败仅记日志，绝不导致 skill 调用失败。

### skill_zip.go

**用途**：为 skill 上传（`server_mgmt.go` 的 `fsUploadSkill`）提供 zip 解析增强：补充 Go 标准库未内置的 bzip2 与 zstd 解压器，兼容 Windows 压缩软件写出的 GBK 文件名，过滤 macOS 打包残留，并在解压前对加密包与不支持的压缩方式给出中文提示。

**关键函数/接口**：`newSkillZipReader`（注册 `compress/bzip2` 与 `klauspost/compress/zstd` 解压器）、`skillZipEntries`（跳过目录、`__MACOSX/`、`.DS_Store`）、`zipEntryName`（非 UTF-8 时按 GBK 解码）、`checkSkillZipMethods`（拒绝加密标志与 Deflate64/LZMA/XZ/PPMd/AES 等）、`zipMethodName`。

**依赖与协作**：被 `fsUploadSkill` 调用；测试见 `skill_upload_test.go`。依赖 `golang.org/x/text/encoding/simplifiedchinese`。

**备注**：支持的方法为 Store、Deflate、bzip2、Zstandard（method 93 与 PKWARE 的 20）。

### sync_scopesentry.go

**用途**：从 ScopeSentry（ASM 资产测绘平台）通过其 MCP 接口同步资产到 ARTEX 的公司与资产库。数据源是 `mcp_servers` 中名为 `ScopeSentry` 的 http 传输行（URL + `X-API-Key` 头）。提供连通性探测、数据源配置保存、项目/任务列表代理查询，以及按"项目"或"任务"维度批量拉取并入库子域名、服务、Web 应用，可选按项目自动建公司并写入根域名范围。

**关键函数/接口**：`GET /api/sync/scopesentry/status`（`syncSSStatus`：是否存在、已配置/启用/可达、已缓存工具）、`POST /api/sync/scopesentry/datasource`（`syncSSDatasource`：保存 URL/API Key，满足条件自动启用并触发工具发现）、`GET /api/sync/scopesentry/projects`（`syncSSProjects`，调用 MCP `list_projects_data` 返回 `projects`/`tag`）、`GET /api/sync/scopesentry/tasks`（`syncSSTasks`，调用 `list_tasks`）、`POST /api/sync/scopesentry/sync`（`syncSSRun`：`dimension=project|task`、`targets`、`asset_types` 默认三项、`create_company`、`page_size`；10 分钟超时，逐类型上限 5000 条，返回 `synced`/`companies`/`warnings`/`errors`，建公司后会重算归属）。辅助：`findMCPByName`、`scopeSentryClient`、`envHasValue`、`ssProjectMeta`（`get_project` 取名称与根域名）、`ssPageAll`（分页拉取 MCP 工具结果并检测截断）、`ssIngest`（把原始条目映射为资产并入库）、`queryInt`。

**依赖与协作**：直接使用 `mcphttp.Client.Call` 绕过 Agent 权限弹窗；复用 `mcpdiscover.go` 的发现逻辑、`assets.go` 的公司/资产存储；`server.go` 注册这五条路由。

**备注**：未知资产类型跳过并记 warning；拉取或入库的局部失败进入 `errors` 列表而不中断其余目标。

### task_archives.go

**用途**：任务"冷归档"体系：提供列表/详情、单个与批量归档、恢复、删除的 HTTP 接口，以及后台归档 worker。worker 领取任务状态（archiving/restoring/deleting）并执行：停止任务与对话、等待静默、排空旁路问答、暂存任务文件、导出数据库快照与流量、复制证据快照、压缩打包、清理独占流量热存储、提交数据库并清理内存；恢复则校验并解包、恢复流量/文件/数据库并重新装载任务；任一步失败会回滚暂存并标记失败。支持批量按拓扑顺序（父任务先归档/子任务先恢复）处理。

**关键函数/接口**：HTTP：`GET /api/task-archives`（`listTaskArchives`，q/state/page/size）、`GET /api/task-archives/{id}`（`getTaskArchive`）、`POST /api/tasks/{id}/archive`（`queueTaskArchive`）、`POST /api/tasks/archive/batch`（`queueTaskArchivesBatch`，≤100）、`POST /api/task-archives/{id}/restore`（`queueTaskArchiveRestore`）、`POST /api/task-archives/restore/batch`（`restoreTaskArchivesBatch`）、`DELETE /api/task-archives/{id}`（`queueTaskArchiveDelete`）、`POST /api/task-archives/delete/batch`（`deleteTaskArchivesBatch`）。内部：`startTaskArchiveWorker`（启动时恢复未完成任务与暂存日志；恢复不完整则禁用 worker）、`notifyTaskArchiveWorker`、`runOneTaskArchiveJob`、`archiveTask`、`restoreTaskArchive`/`restoreTaskArchivePayload`、`loadRestoredTask`、`deleteTaskArchive`、`validateArchivePath`、`normalizeArchiveIDs`、`orderLiveTaskArchiveBatch`/`orderColdTaskArchiveBatch`/`topoTaskIDs`（父子依赖排序）、`writeArchiveError`。

**依赖与协作**：借助 `server_mgmt.go` 的 `beginTaskDelete/abortTaskDelete/waitTaskQuiescent` 与 `Manager.forgetTask`；打包细节在 `task_archive_package.go`；证据与流量来自 `finding_traffic.go`/`traffic` 包；`drainTaskSideQuestions` 保证旁路上下文入包。

**备注**：队列操作返回 202；恢复时剩余超时会写入还原后的任务；归档完成后的清理失败以 warning 形式记录而不回滚归档。

### task_archive_package.go

**用途**：归档包格式与文件级事务实现：使用 tar + zstd（level 10）打包 payload 目录，流式计算 SHA-256 并写入 `manifest.json`；解包时校验校验和、限制条目数与总大小、拒绝绝对路径/穿越/符号链接等不安全条目；同时管理归档/恢复/删除过程中的文件移动暂存日志（journal），支持进程崩溃后的恢复与回滚。

**关键函数/接口**：`writeTaskArchivePackage`（写 `.partial` 后原子重命名，跳过符号链接并记录跳过日志）、`extractTaskArchivePackage`（`maxArchiveFiles=1_000_000`、`maxArchiveBytes=128 TiB` 安全上限，仅接受目录与普通文件）、`stageTaskArchiveFiles`/`applyMoves`/`rollback`/`commit`（归档时把任务目录移动到 payload）、`installTaskArchiveFiles`/`rollback`/`commit`（恢复时安装）、`recoverTaskArchiveStages`/`recoverTaskArchiveRestoreStages`/`recoverTaskArchiveDeletePackages`（启动时根据 journal 续做或回滚）、`stageTaskArchivePackageDelete`（删除前重命名包为 `.deleting-<id>` 以支持续删）、`writeArchiveJournal`、`taskArchiveRoot`/`taskArchivePath`。

**依赖与协作**：被 `task_archives.go` 的归档/恢复/删除流程调用；`manifest.json` 对应 `pgdb.TaskArchiveSnapshot`（含格式版本与流式表信息）；使用 `klauspost/compress/zstd`。

**备注**：目录权限 0700、文件 0600；`llm_records` 以独立流式文件随包存储。

### task_assets.go

**用途**：任务与资产的显式绑定接口：把已有资产绑定到任务、或按范围规则注册新资产到任务；解绑单个资产；查询任务中由意图引用产生的资产。资产绑定变更会通知任务（`task.Notify()`）唤醒相关循环。

**关键函数/接口**：`GET /api/tasks/{id}/asset-refs`（`server.go` 中 `taskAssetRefs` 提供引用视图）、`POST /api/tasks/{id}/assets`（`attachTaskAssets`，请求体 `{asset_ids, source_summary}` 或 `{scope:[...]}` 二选一，上限 512 KiB）、`DELETE /api/tasks/{id}/assets/{assetID}`（`detachTaskAsset`）、`GET /api/tasks/{id}/intent-assets`（`taskIntentAssets`）；`writeTaskAssetError`（400/404/500 分类）。

**依赖与协作**：调用 `AssetStore.AttachAssetsToTask/RegisterTaskAssetScopes/DetachAssetFromTask/IntentAssets`；`companyScopeInputs` 复用 `assets.go` 的类型；范围注册失败时回滚。

**备注**：`scope` 与 `asset_ids` 同时提交返回 400。

### task_categories.go

**用途**：任务分类（Task Category）管理及任务归类：分类列表/创建/重命名/删除，单任务切换分类，批量把多个任务移动到同一分类或清空分类（数据库原子写入）。

**关键函数/接口**：`GET/POST /api/task-categories`（`pgListTaskCategories`、`pgCreateTaskCategory`）、`PATCH/DELETE /api/task-categories/{id}`（`pgRenameTaskCategory`、`pgDeleteTaskCategory`）、`PATCH /api/tasks/{id}/category`（`updateTaskCategory`）、`POST /api/tasks/category/batch`（`updateTasksCategoryBatch`，≤`db.MaxTaskCategoryBatchSize`，逐项回报不存在/非法 ID）；辅助：`decodeTaskCategoryRequest`（名称≤80 字符、16 KiB 上限）、`writeTaskCategoryError`（400/404/409/500）、`parseCategoryIDField`（区分 `null` 清空与非法值）。

**依赖与协作**：经 `Manager.RenameTaskCategory/DeleteTaskCategory/SetTaskCategory/SetTasksCategory` 操作数据库并同步内存任务；批量复用 `task_control.go` 的 `normalizeBatchTaskIDs` 去重。

**备注**：批量接口"部分成功"只表示那些任务已不存在，而非移动半途而废。

### task_control.go

**用途**：任务与意图的控制逻辑：任务暂停/恢复（在 `concMu` 与删除屏障下保证数据库与引擎状态一致）、Worker 意图的暂停/恢复/删除（软删除保留节点与血缘并标记 `deleted`，硬删除级联清理独有子孙节点），以及批量任务暂停/恢复接口。

**关键函数/接口**：`normalizeBatchTaskIDs`（清洗、规范化、去重并保留无效 ID 以便回报）、`resumeAdmissionMode`、`applyTaskControl`/`applyTaskControlWithCause`（暂停成功提交后才取消主 Agent 对话 turn；恢复走 `admitPausedTask`）、`applyIntentControl`（pause 调用 `engine.ControlWork`；resume 用 CAS 将 `paused` 改回 `open`；cancel 必须填写原因，running 先取消执行，随后按 `mode` 选择 `CancelIntent` 或 `SoftDeleteIntent`，并取消旁路问答与通知 planner）、`intentSummaryOf`、`POST /api/tasks/control/batch`（`controlTasksBatch`，≤100，逐项结果）。

**依赖与协作**：与 `goals.go` 的准入队列、`engine.go` 的 `Pause/Resume/ControlWork/StopTask`、`Manager.ApplyTaskPause` 协作；单任务控制入口在 `server.go` 的 `control`/`controlIntent`，路由见 `task_control_routes_test.go` 覆盖的 Worker 控制接口。

**备注**：恢复接口仅限已暂停任务，终态任务的复活由 rerun 与漏洞跟进走 `admitTask`。

### task_intercept.go

**用途**：任务级资产拦截/允许规则（按 `task_id` 归属、仅对本任务生效）的 CRUD，以及创建任务/模板时录入的任务级规则校验与转换。动作分 `block`（禁止测试）与 `allow`（白名单），最终判定由 `db.EvaluateAssetGate` 执行。

**关键函数/接口**：`GET/POST /api/tasks/{id}/intercept-rules`（`taskInterceptListRules`、`taskInterceptCreateRule`）、`PUT/DELETE /api/tasks/{id}/intercept-rules/{rid}`（`taskInterceptUpdateRule`、`taskInterceptDeleteRule`）、`POST .../{rid}/toggle`（`taskInterceptToggleRule`）；`validateTaskInterceptRuleReq`（复用全局 kind/pattern 校验，默认 action=block）、`buildTaskInterceptRules`（供任务创建与模板使用）。

**依赖与协作**：调用 `pg.Assets().ListTaskInterceptRules/...`；`task_templates.go` 的模板规则字段与 `server.go` 的 `createTask` 共用 `buildTaskInterceptRules`；规则输入类型复用 `asset_intercept.go`。

**备注**：`enabled`、`action`、`kind`、`pattern`、`note` 为完整请求字段。

### task_llm.go

**用途**：任务级 LLM 配置链的运行核心：定义 `taskLLMRuntime`（实现 `llm.Provider`），按"角色 Agent 绑定 → 任务配置链（当前激活 profile）→ 全局/环境配置"的优先级解析 provider，在额度耗尽（仅明确表示配额/余额耗尽）时将当前 profile 标记为耗尽并切换到链上下一个，链耗尽时返回 `taskLLMError`；在尚未向调用方交付任何输出前对瞬时错误做同 provider 退避重试；同时维护任务 LLM 状态同步、切换审计活动与按任务的 Agent 束（planner/worker/mainagent/goals）构造与缓存。

**关键函数/接口**：`taskLLMRuntime.current`/`activeCfg`/`CompactionWindow`/`Stream`/`Complete`；`streamTaskLLM`（未提交输出前缓冲事件，提交后不重放；`isQuotaExhaustedError` 才推进故障转移，`streamEventCommitsOutput` 判定提交点）、`completeTaskLLM`、`sameProviderRetryPolicy`/`isRetryableStreamError`（额度、上下文过长、4xx 确定性错误不重试）；`agentBindingProvider`、`globalProvider`、`taskRuntimeAvailable`、`agentsForTask`（为任务构建并缓存 Worker/Planner/MainAgent，接入证据记录器、压缩窗口、非流式、max tokens、NoA、代理、web search、约束注入）、`invalidateTaskAgents`、`syncTaskLLMState`、`emitTaskLLMTransition`（自动切换/耗尽活动，`llm_switch`/`llm_failover`）、`emitManualTaskLLMSwitch`（人工切换审计）、`llmAuditProfile`、`taskLLMError`（`isTaskLLMChainExhausted` 供引擎决定是否跳过意图整跑重放）。

**依赖与协作**：与 `llmpool.go`（绑定 fallback）、`llmretry.go`、`task_resolution.go`、`engine.go`、`server.go` 的 profile 缓存协作；数据库侧通过 `db.TaskLLM*`（`ExhaustTaskLLMProfile` 等）持久化状态与 revision；替换 profile 时 revision 递增，旧 revision 的切换被拒绝。

**备注**：`llm_records` 记录通过 `llmrec.WithTaskID` 归属任务；profile 删除或更新会触发 `invalidateTaskAgents`。

### task_metadata.go

**用途**：`PATCH /api/tasks/{id}` 接口，仅修改任务列表元数据（名称、置顶），不触碰生命周期、调度、描述或目标；请求体上限 16 KiB，名称去空格后 1–200 字。

**关键函数/接口**：`updateTaskMetadata`（要求 `name`、`pinned` 至少提供一个，调用 `Manager.UpdateTaskMetadata`，返回完整 `TaskDTO`）。

**依赖与协作**：依赖 `Manager.UpdateTaskMetadata` 持久化并同步内存任务；DTO 来自 `dto.go`；与 `task_categories.go` 的 `updateTaskCategory`、`server.go` 的 `updateTaskLLMProfiles` 共同构成任务 PATCH/PUT 家族。

**备注**：错误 404（任务不在内存/已删除）、400（空名称/超长/非法 JSON）、413（过大）。

### task_resolution.go

**用途**：只读解析任务各角色（mainagent/planner/worker）当前实际会使用的 LLM 配置，不创建 provider；结果包含 profile ID/名称/格式/模型、来源（`agent_binding`/`task_chain`/`global_profile`/`environment`/`global`）、是否可用及原因。数据库故障作为错误返回，不伪装成"不可用"。

**关键函数/接口**：`GET /api/tasks/{id}/llm/resolution`（`taskLLMResolutionHandler`，返回三角色解析结果）、`resolveTaskRoleLLM`（与 `taskLLMRuntime.current` 同优先级，绑定不可用时降级到任务链）、`resolutionFromProfile`（检查 API Key 与 provider 可构建性）。

**依赖与协作**：被任务 LLM 展示与前端诊断使用；与 `task_llm.go` 的 `current()`、`taskRuntimeAvailable` 语义一致；`admitTask` 前的可用性判断也依赖该优先级。

**备注**：任务链耗尽时明确返回 `source=task_chain` 与"额度已耗尽"原因。

### task_templates.go

**用途**：任务模板 CRUD 接口。模板包含名称、描述、目标、可选分类与内置任务级拦截规则；更新（PATCH）时通过原始 JSON 键集合区分"字段缺省"与"显式清空（如 category_id: null）"。

**关键函数/接口**：`GET/POST /api/task-templates`（`pgListTaskTemplates`、`pgCreateTaskTemplate`）、`PATCH/DELETE /api/task-templates/{id}`（`pgUpdateTaskTemplate`、`pgDeleteTaskTemplate`）；`decodeTaskTemplateRequest`（512 KiB 上限，返回出现的顶层键）、`validateTaskTemplateRequest`（名称/描述/目标长度上限）、`writeTaskTemplateErr`（400/404/409/500）。

**依赖与协作**：依赖 `db` 的任务模板存储与 `db.ErrTaskTemplate*` 错误；拦截规则使用 `task_intercept.go` 的 `taskInterceptRuleReq`；`server.go` 的 `createTask` 可基于模板创建任务。

**备注**：模板名称冲突返回 409。

### tool_usage.go

**用途**：工具调用计量装饰器：在每次调用目录工具前向计量表写入一行（工具 key、agent、任务/探索/意图/会话），嵌入原 `CoreTool` 以保持 schema 覆盖、默认值与权限行为不变。

**关键函数/接口**：`toolUsageRecorder` 接口（`InsertToolUsage`）、`meterTool`、`meteredTool.Call`。

**依赖与协作**：由工具装配流程（`assembly.go`/`server.go`）包装；数据由 `db.InsertToolUsage` 落库，供 `commands.go` 的 `pgToolStats` 与任务统计使用。

**备注**：插入失败只记日志，不影响工具调用本身。

### triggers.go

**用途**：自定义 Agent 的 P3 触发器配置 CRUD：支持定时（`interval_sec`）、发现漏洞、目标达成、任务超时、工具调用（需指定工具列表）、任务创建六种触发条件及各自消息模板；内置 Agent 不允许创建触发器。

**关键函数/接口**：`GET /api/agents/{key}/triggers`（`pgListTriggers`）、`POST /api/agents/{key}/triggers`（`pgCreateTrigger`）、`PATCH /api/triggers/{id}`（`pgUpdateTrigger`）、`DELETE /api/triggers/{id}`（`pgDeleteTrigger`）；`validateTrigger`（至少一种条件，`on_tool_call` 需工具非空）。

**依赖与协作**：经 `agentByKey` 解析 Agent；配置由 `scheduler.go` 周期评估并通过 `conversations.go` 的 `StartTriggeredRun` 投递到触发队列；合并/串行策略来自 Agent 行字段。

**备注**：`interval_sec < 0` 自动归零。

### update.go

**用途**：页面"一键更新"的 HTTP 面：查询 GitHub 最新正式版并与当前版本比较、下载并暂存新版本、手动回滚到备份版本、SSE 推送更新进度，以及通知 `main` 退出以由守护脚本重启完成换装。真正的下载/校验/换装逻辑在 `selfupdate` 包。

**关键函数/接口**：`GET /api/update/check`（`updateCheck`：返回当前版本、运行模式 binary/docker、平台、是否有备份、仓库、启动时的升级/回滚提示；`force=1` 绕过缓存）、`POST /api/update/apply`（`updateApply`：校验收正式版且落后、互斥开始、后台 `selfupdate.Stage` 并广播进度，202）、`POST /api/update/rollback`（`updateRollback`，无更新进行中时调用 `selfupdate.Rollback` 并触发重启，202）、`GET /api/update/stream`（`updateStream`，SSE 先发当前快照再推送，20 秒心跳）。内部：`RestartRequested`/`requestRestart`（`restartCh` 关闭供 main 监听）、`SetBootUpdateState`/`bootUpdateState`、`releaseCache.get`（30 分钟成功缓存、2 分钟错误缓存，持锁合并并发请求）、`updateHub`（`begin`/`finish`/`publish`/`fanout`/`snapshot`/`subscribe`）。

**依赖与协作**：`main` 在启动时调用 `selfupdate.Bootstrap` 并通过 `SetBootUpdateState` 注入结果；下载使用 `Manager.GlobalProxy()` 构造客户端；`BuildVersion` 由构建注入。

**备注**：开发构建（不可比较版本号）禁用一键更新；`updateApply` 的下载挂在 `s.ctx` 上以免响应返回后取消；若无订阅者仍保留快照供刷新后的进度流读取。

### workspace.go

**用途**：工作空间文件管理器接口：浏览、查看文本、写文件、建目录、删除、下载、上传共享工作目录（`s.m.dir`，各 Agent 的产物落盘处）。所有路径均限定在工作目录根内，`..` 被中和，防目录穿越。

**关键函数/接口**：`wsResolve`（把相对路径清洗并限制在根内，越界返回 false）、`wsRel`；`GET /api/workspace/list`（`wsList`，目录在前、按名排序）、`GET /api/workspace/read`（`wsRead`，上限 2 MiB，二进制/过大只返回标记）、`POST /api/workspace/write`（`wsWrite`）、`POST /api/workspace/mkdir`（`wsMkdir`）、`DELETE /api/workspace/delete`（`wsDelete`）、`GET /api/workspace/download`（`wsDownload`）、`POST /api/workspace/upload`（`wsUpload`，上限 512 MiB）；`saveUpload`、`sanitizeFilename`。

**依赖与协作**：复用 `chatupload.go` 的落盘辅助；由 `server.go` 注册，全部在 `requireAuth` 之后；JWT 密钥已迁移出该目录以避免被列出或下载。

**备注**：`wsEntry` 返回名称、相对路径、是否目录、大小与毫秒级修改时间。

## 测试文件一览

| 测试文件 | 覆盖对象 | 验证要点 |
| --- | --- | --- |
| assembly_test.go | assembly.go（核心装配） | 仅可见 skill 被装配到 Agent 工具集（`TestAssembleVisibleSkill`） |
| assets_scope_test.go | assets.go | 范围输入兼容结构化与旧字符串；重名公司冲突不改范围；删公司刷新运行任务 `company_id`；范围 API 错误码与大小上限；资产列表错误分类；删公司坏 JSON/缺失；系统故障返回 500 |
| auth_test.go | auth.go | 数据源故障时 `/api/auth/status` 与 `/api/auth/init` 失败关闭（503），不误放行；密码长度校验 |
| chat_llm_resolve_test.go | server.go（对话 LLM 解析，关联 conversations.go） | 会话级 profile 覆盖优先于全局；不可用原因文案区分不同状态 |
| chat_mentions_test.go | chat_mentions.go | 引用解析与去重/上限；搜索分页；Worker 与会话消息收到服务端记录快照；JSON 长度截断；引用目录与上下文 |
| conversation_status_test.go | conversations.go | 对话列表 `running` 状态与 `chatBusy` 一致 |
| core_test.go | server/manager/engine 集成（核心） | 任务在 PostgreSQL 上的完整生命周期 |
| customtool_test.go | customtool.go | 命令/HTTP 模板渲染；`shellQuote`；`scalarStr`；`ensureSchema` 退化；Python 执行与检测；HTTP 工具执行与大响应截断 |
| engine_cancelcause_test.go | engine.go（核心）、task_control.go | 暂停/终止/控制使用具名取消原因；并发控制冲突；恢复后新上下文；暂停原因在立即恢复后的保留；删除取消让意图回到 frontier；恢复不清除删除屏障 |
| engine_emptyturn_test.go | engine.go、llmretry.go | 仅思考轮判定；空转续跑 nudge 次数上限 |
| engine_llm_calls_test.go | engine.go | 活跃 LLM 调用计数并发正确性 |
| findings_groups_test.go | findings_groups.go | 分页参数钳制；分组桶与任务状态；deepen 生成审计意图并复活任务；描述校验；准入失败时丢弃意图 |
| finding_retests_test.go | finding_retests.go、conversations.go | 活动复测状态机；经会话与工具完成复测；停止/无结论路径；`fixed` 结论更新漏洞状态；校验、工具绑定与 Agent 种子 |
| finding_traffic_test.go | finding_traffic.go、finding_workflow.go、finding_traffic_export.go | 工具 schema 升级保留用户定制；绑定/编辑/预览 API 与导出；归档格式 v3 往返与重试；失败报告不触发通知；UTF-8 分段与继承漏洞只读 |
| finding_workflow_test.go | finding_workflow.go | 自动 hint 到 planner 与设置项；迁移保留用户配置；reporter 在写报告前完成绑定 |
| goals_test.go | goals.go | `createGoals` 对 nil 任务安全 |
| inheritance_api_test.go | server.go / 任务继承 API | 继承活动详情与关系删除 |
| inheritance_dto_test.go | dto.go（核心）、server.go | 继承 DTO 溯源；继承意图结果仅历史；继承图快照过滤在线意图与边；漏洞来源判定 |
| intercept_detail_test.go | intercept.go | 审批历史详情 HTTP 返回结构 |
| intercept_filter_test.go | intercept.go | 审批历史过滤参数 HTTP 处理 |
| intercept_live_test.go | intercept.go | 实时上下文审查与 `ReviewBackground` |
| intercept_review_test.go | intercept.go | `reviewCompletion` 只发送当前调用、不带历史，思考关闭、低温度 |
| llmpool_test.go | llmpool.go | 状态排序与实时链路一致；激活配置置顶 |
| llmrec_raw_test.go | llmrec（LLM 记录，关联 commands.go） | 记录器持久化原始请求/响应体 |
| llmretry_test.go | llmretry.go | 未配置走默认；全局策略解析；profile 逐字段覆盖；同 provider 重试可关闭；规则钳制 |
| manager_delete_files_test.go | manager.go（核心） | 删除任务只删自有工作区与 transcript；幂等；暂存回滚；PG 删除失败时恢复文件与流量 |
| manager_lifecycle_test.go | manager.go（核心） | 生命周期快照复制切片与并发一致性 |
| mgmt_test.go | server_mgmt.go（核心管理 API） | Agent/工具/提示词等管理接口集成 |
| notify_api_test.go | notify_api.go、notifier.go | 端到端实时投递；密钥掩码与更新保留；创建校验；过滤门槛；汇总合并；停用不发；状态变更开关；测试消息接口；投递历史与重试；meta 回环；回链基址；分段与剩余延迟；退避表匹配重试预算；限流不消耗重试；令牌桶余量；digest 计划与发送预算解耦；tick 预算不超租约 |
| platform_tools_test.go | platform_tools.go | skill 相关平台工具创建/更新 |
| prompt_vars_test.go | server_mgmt.go | 提示词全局变量去重与区分 |
| side_questions_test.go | side_questions.go | 准备/取消/清空；同父级互斥与重连；全局并发上限、任务/Worker 与删除；检查点入队前持久化与重启恢复；profile 变更或删除拒绝；归档前排空并落盘 |
| skill_upload_test.go | skill_zip.go、server_mgmt.go 的 `fsUploadSkill` | skill 名校验与相对路径；zstd 与中文名；GBK 文件名；不支持的压缩方式；加密包；目录穿越拒绝；frontmatter 带引号名称 |
| task_admission_test.go | goals.go、task_resolution.go、task_control.go、manager.go | 准入 FIFO 与并发上限变化；不覆盖并发终态；bootstrap 排队模式；超时任务复活重置时钟；排队任务暂停/恢复到尾部队列；LLM 解析拒绝无效显式 profile、绑定优先、数据库错误；token 统计稳定结构；批量控制按去重后计数；`pause_task` 工具持久化出队与取消原因 |
| task_archives_test.go | task_archives.go | 归档队列/列表/限制 API |
| task_archive_package_test.go | task_archive_package.go | 打包文件往返；跳过符号链接；归档暂存 journal 回滚；恢复安装 journal 回滚；删除暂存续做；路径穿越拒绝 |
| task_categories_test.go | task_categories.go | 批量改分类路由与逐项结果 |
| task_control_routes_test.go | task_control.go、intent_intervention.go | Worker 控制路由（暂停/恢复/删除）验证 |
| task_delete_barrier_test.go | server_mgmt.go、engine.go、chatupload.go | 删除屏障拒绝新操作；中止删除保留原暂停状态；与生命周期锁序列化；删除中保留并发槽；`canonicalTaskID`；取消对话后等待静默；chat 状态使用权威忙碌标记；删除中拒绝上传附件；已提交删除返回成功+清理警告 |
| task_llm_test.go | task_llm.go、manager.go、dto.go | 额度耗尽判定；TaskDTO 空数组；归档阻塞标记；LLM 状态快照并发/独立与 revision 拒绝旧版本；流式在额度错误时切下一 profile 且不重放；提交前同 provider 重试与耗尽上报；不因普通错误或确定性拒绝切换；链耗尽报错；任务运行时可用性沿链/全局降级；权威解析不静默降级；profile 删除后恢复被额度阻塞的意图 |
| task_metadata_test.go | task_metadata.go、conversations.go | 任务 PATCH 重命名/置顶返回；会话批量删除回报缺失项 |
| task_templates_test.go | task_templates.go、conversations.go | 模板 HTTP CRUD；会话 PATCH 返回置顶状态 |
| testmain_test.go | 全部 server 测试 | `TestMain` 准备/清理 PostgreSQL 测试环境 |
| tools_wire_test.go | assembly.go（核心）、工具装配 | `wireTools` 工具绑定装配验证 |
| tool_usage_test.go | tool_usage.go | 记录归因并委托原工具调用；插账失败不破坏调用 |
| trigger_merge_test.go | conversations.go | 合并全部/按任务时任务目标只写一次；交错任务分组；单次触发的任务头只加一次；定时触发无任务头；长目标截断 |
| update_test.go | update.go | Release 缓存命中与 `force` 绕过；TTL 过期；错误用较短 TTL；调用方取消不污染缓存 |
| worker_message_test.go | intent_intervention.go、engine.go | 已移除的 `intervene` 控制动作被拒绝；无工作可控制时冲突；`request_id` 合法字符校验 |
