# server 核心（HTTP 服务、Manager、Engine 调度、编排）文件说明

## 目录职责概述

`server/` 是 ARTEX 后端唯一对外服务包（Go 1.26，`net/http` 标准库 ServeMux，Go 1.22+ 方法/路径模式路由），职责是把 PostgreSQL 数据层（`db/`）、LLM/Agent 运行时（`agent/`，底层 LLM 框架为 `norma`）、流量录制代理（`traffic/`）、拦截器（`intercept/`）与内嵌的 Next.js 静态前端（`webui`）粘合成一个单进程服务。

本包可分三类文件：

1. **核心调度与生命周期（本文档负责）**：进程启动装配（`Server`/`New`/`Handler`、`NewManager`）、任务托管（`Task`/`Manager`）、自主探索引擎（`Engine` 的 planner/worker 循环、任务级超时收尾、活动广播、日志汇聚、跨任务编排工具、调度触发器）、DTO 序列化与内嵌前端。
2. **功能路由文件（不在本文档范围，由另一文档覆盖）**：`auth.go`（JWT 登录/初始化/改密与 `requireAuth` 中间件）、`assets.go`/`asset_intercept.go`、`intercept.go`、`cmd` 类接口 `commands.go`、`conversations.go`（对话与 P3 触发队列 `StartTriggeredRun`）、`goals.go`（`launchTask`/`admitTask`/`reconcileConcurrency` 并发准入）、`task_control.go`（暂停/恢复/意图控制）、`task_llm.go`（任务级 LLM 路由与故障转移）、`llmpool.go`/`llmretry.go`、`notifier.go`/`notify_api.go`、`task_archives*.go`、`update.go`、`workspace.go`、`customtool.go`、`platform_tools.go`、`findings_*.go`、`side_questions.go`、`sync_scopesentry.go`、`skill_*.go` 等。
3. **测试文件**：各包内 `*_test.go`，多以真实 HTTP mux + PostgreSQL 为依赖（无库时 `t.Skip`）。

---

## 文件清单速查

| 文件 | 行数 | 一句话用途 |
| --- | ---: | --- |
| server.go | 3908 | `Server` 结构与启动装配 `New`，LLM provider/profile 缓存，HTTP 路由表 `Handler`，任务/发现/活动/日志/对话主处理器与 SSE 流。 |
| server_mgmt.go | 2232 | PostgreSQL 管理后台 API：任务删除屏障、Agent/提示词版本、工具表、MCP、Skill 文件系统 CRUD、LLM profile 管理与模型列表、提示词模板渲染。 |
| manager.go | 1860 | `Task` 与 `Manager`：任务句柄托管、生命周期字段持久化与内存镜像、并发排队、终态 CAS、级联删除与文件/流量暂存回滚、任务唤醒触发器。 |
| engine.go | 1245 | `Engine`：planner 循环、N 个 worker 循环与意图领取执行、暂停/取消原因、单意图控制（pause/cancel/kill/steer）、空转回合续跑、活动写入与广播。 |
| engine_timeout.go | 268 | 任务级超时收尾：settling 标记、在跑计数 drain、deadline 协调器、终局 planner 轮与终态定夺。 |
| orchestration.go | 920 | 跨任务编排 host 工具集（list_tasks/spawn_task/pause_task 等）与内置工具/提示词播种与一次性迁移。 |
| assembly.go | 373 | 启动时把 DB 的可见性/工具表接入 agent 运行时：`ToolAugment`（skill/MCP/host 工具装配）、`ToolResolve`（工具过滤装饰）、`seedPrompts`。 |
| scheduler.go | 374 | P3 触发器调度器：5s tick，定时/finding/目标达成/任务超时/任务创建/工具调用事件触发入队。 |
| broadcast.go | 62 | 每任务内存发布订阅 `Broadcaster`，引擎发布活动、SSE 处理器订阅。 |
| logsink.go | 226 | `log` 输出汇聚：内存环形缓冲 + SSE 订阅 + 异步写入 `server_logs` 表。 |
| webui_embed.go | 60 | `//go:build embedui` 时把 `webui/dist` 静态前端编译进二进制并提供 SPA 路由回退。 |
| webui_stub.go | 18 | `//go:build !embedui` 时的 404 桩，开发态前端由 `next dev` 单独运行。 |
| dto.go | 662 | 面向 `web/src/lib/types.ts` 的 DTO 转换层：Task/Finding/Graph/Activity/Agent/LLMProfile 等。 |
| engine_cancelcause_test.go | 217 | 引擎取消原因与暂停/删除屏障/恢复语义的单元测试。 |
| engine_emptyturn_test.go | 146 | 空转回合识别与 `steerHooks.Stop` 续跑注入测试。 |
| engine_llm_calls_test.go | 43 | `BeginLLMCall/EndLLMCall` 并发计数测试。 |
| manager_lifecycle_test.go | 109 | `Task` 生命周期快照拷贝与并发一致性测试。 |
| manager_delete_files_test.go | 280 | 任务删除涉及的工作目录/转录/流量文件的暂存、删除与回滚测试。 |
| assembly_test.go | 93 | 可见 skill 经 `ToolAugment` 打包为 Skill 元工具的验证。 |
| core_test.go | 181 | 经真实 mux 的任务生命周期端到端测试（创建→目标播种→列表→级联删除）。 |
| mgmt_test.go | 113 | 经真实 mux 的管理 API 测试（agent 列表、提示词模板校验/预览、MCP 可见性）。 |
| testmain_test.go | 30 | 测试套件级 PostgreSQL advisory lock，避免跨包清理竞争。 |

---

## 逐文件说明

### server.go

**用途**：`Server` 的装配与对外 API 总入口。`New(ctx, m, skillDir, dataDir, keyDir)` 负责加载/生成 JWT 签名密钥、初始化全部内存状态（chatBusy/chatCancel、触发器队列、按 profile 的 provider 与 ChatAgent 缓存、任务级 agent bundle、冷归档 worker 唤醒通道等），装配 DB 提示词/收尾词/工具表覆盖钩子（`agent.PromptOverride`、`WrapupOverride` 等），调用 `wireAgentAugment`/`wireTools`/`seedPrompts`/`seedOrchestrationTools`，并在后台启动 `Scheduler`、`Notifier`、MCP 发现、`logSink.SetDB`、`restoreTaskRuntimes`、`reconcileConcurrency` 与归档 worker。

**关键类型/函数**：
- `Server` 结构体持有 `m *Manager`、`engine *Engine`、`jwtKey`、`concMu`（并发准入与删除屏障串行化）、`cfgMu`/`llmProv`/`llmOn`、`triggerQ`/`triggerActive`（P3 触发队列与并发泵）、`provByProfile`（按 profile 共享 provider，保证同一限流器）、`taskAgents`（任务级动态 LLM 路由器 bundle）、`side`（旁路问题状态）。
- LLM 装配：`loadLLMConfig`、`applyLLM`（构建全局 provider + ChatAgent，唤醒活跃任务）、`providerForProfile`、`chatAgentForProfile`、`invalidateProfileAgents`、`reapplyActiveProfile`、`effectiveProfileForAgent`。
- `Handler()`：创建 `http.ServeMux`，按分组注册路由；最终 `api := cors(s.requireAuth(mux))`，`root.Handle("/api/", api)` 与 `root.Handle("/", s.webuiHandler())`。路由分组依次为：鉴权（`/api/auth/*`，`requireAuth` 放行、`/api/health` 也放行）、健康与日志（`/api/logs`、`/api/logs/history`、`/api/logs/stream`）、程序更新（`/api/update/*`）、任务与分类/模板（`/api/tasks*`、`/api/task-categories`、`/api/task-templates`）、任务拦截规则、任务归档（`/api/task-archives*`）、覆盖度与关联资产、工作空间文件管理（`/api/workspace/*`）、任务范围/目标/约束、任务控制与意图控制/重跑/worker 消息（`/api/tasks/{id}/control`、`/intents/{iid}/*`）、`/api/active`、LLM 旧端点（`/api/llm*`）、资产、企业、探索图（frontier/findings/intents/graph/nodes/activity 及 SSE `activity/stream`）、token 统计、审计/GC、流量、命令、LLM 记录、设置（`GET/PUT /api/settings`）、IM 推送（`/api/notify/*`）、报告、对话（`/api/chat*`、`/api/tasks/{id}/chat/*`）、管理后台（删除任务、对话、Agents 与提示词/触发器/可见性、tools、MCP、资产同步、Skill 文件、可见性、LLM profiles/retry-policy/pool/models）、拦截规则、资产拦截规则、拦截审批与判定。
- 主处理器：`createTask`（校验 profile 链、关联来源任务、企业、拦截规则后 `CreateTaskWithOptions` + `launchTask`）、`control`/`controlIntent`/`rerunIntent`/`rerunBlocked`、`stats`（派生 `engine_mode`：paused/stalled/exploring/idle）、`chat`（每任务串行、基于 `s.ctx` 派生每轮可取消 ctx，后台 goroutine 跑 `MainAgent.Chat`，活动走 SSE 回传；未配置 LLM 时 `fallbackChat` 规则回复）、`streamActivity`（SSE：`Last-Event-ID` 优先，先按 `since` 从 DB 分批补 backlog，再消费 `Broadcaster` 通道，20s ping）、`streamLogs`、`getLogs`/`getLogsHistory`、`putSettings`（各类开关，需要时 `applyLLM` 重建）、`getReport`。

**依赖与协作**：依赖 `Manager`（任务/资产/PG/流量）、`Engine`（`Run/Pause/Ready/Broadcaster`）、`agent` 运行时、`db`；并发准入 `admitTask`/`reconcileConcurrency` 位于 `goals.go`，任务控制位于 `task_control.go`，触发队列消费位于 `conversations.go`。

**备注**：并发模型为 per-任务 goroutine + 内存表；`concMu` 串行「准入/删除/暂停」与 `reconcile`，防止同一快照重复计数；所有 LLM 调用都在 `engine.BeginLLMCall/EndLLMCall` 包围下以正确显示「探索中」。主 Agent 对话不绑 HTTP 请求 ctx，避免刷新中断；`chatBusy` 保证同任务一轮。`/api/*` 一律 JWT 鉴权，WebUI 静态资源公开。

### server_mgmt.go

**用途**：管理后台（PostgreSQL 数据源）全部 REST 处理器，以及工具函数 `validSkillName`、路径安全 `skillRelPath`、提示词模板校验/渲染。同时实现任务删除的 HTTP 侧屏障与排空流程。

**关键类型/函数**：
- 删除流程：`beginTaskDelete`/`abortTaskDelete`（在 `concMu` 下与暂停/恢复/准入互斥地安装删除屏障）、`pgDeleteTask`（规范化任务 id → 屏障 → 取消主 Agent 对话 `cancelTaskChat` → `waitTaskQuiescent` 等 `chatBusy` 与 `engine.inflightCount` 清零（10s 超时）→ `drainTaskSideQuestions` → `m.DeleteTask` → `engine.StopTask` 并清理 `taskAgents`；DB 已提交但外部清理失败时走 `taskDeleteCommittedError` 分支仍完成运行时拆除）、`waitTaskQuiescent`。
- Agent 管理：`pgListAgents/pgCreateAgent/pgUpdateAgent/pgDeleteAgent/pgGetAgent`，`pgSaveAgentConfig`（模型/轮数/超时/web_search/interactive_shell/LLM 绑定等），提示词与收尾词版本 `pgSavePrompt/pgResetPrompt/pgListPromptVersions/pgPreviewPrompt`、`pgSaveWrapup/pgSaveTaskTimeoutWrapup` 及 reset，可见性 `pgGetAgentVisibility/pgSetAgentVisibility`。
- 工具与 MCP：`pgListTools/pgUpdateTool/pgResetTool`、自定义工具 CRUD 与测试、`pgListMCP/pgSaveMCP/pgDeleteMCP/pgRefreshMCP/pgMCPTools`，资源侧可见性 `pgResourceVisibility/pgToggleVisibility`。
- Skill 文件系统：`fsListSkills/fsCreateSkill/fsUploadSkill (zip)/fsUpdateSkillMeta (frontmatter 重写)/fsDeleteSkill/fsListFiles/fsReadFile/fsWriteFile/fsCreateDir/fsDeletePath/fsMissingSkills/fsSkillUsage`，`pgSkillVisibility/pgToggleSkillVisibility`。
- LLM Profile：`pgListProfiles/pgSaveProfile/pgDeleteProfile/pgActivateProfile`（均触发 `invalidateProfileAgents` + `reapplyActiveProfile`，删除后 `restoreTasksAfterProfileDelete` 重开配额阻塞意图）、`pgGetLLMRetryPolicy/pgSaveLLMRetryPolicy`（`applyRetryPolicy`）、`pgLLMPoolStatus/pgLLMPoolReset`、`pgListModels`（按 openai/anthropic 格式与回退端点探测模型列表）。
- 模板：`withGlobalVars/validateTemplate/renderPrompt/templateFields`，白名单变量目录校验 + 示例渲染预览。

**依赖与协作**：依赖 `Manager`、`Engine`（`IsDeleting/BeginDelete/AbortDelete/StopTask/inflightCount`）、`db`、`agent`、`norma/skill`；被 `server.go` 的 `Handler` 注册，与 `goals.go` 的并发准入共享 `s.concMu`。

**备注**：删除是两阶段：文件先 `stageTaskFiles`、流量在 PG 删除事务准备回调中 `StageDeleteHostsExact`，PG 失败时 `rollbackTaskDelete` 反向恢复，提交后才清理暂存目录；`taskDeleteCommittedError` 区分「已删除但清尾失败」。管理接口统一通过 `s.pg(w)` 在无 PG 时返回 503。Skill 名同时作目录名，`validSkillName` 禁止路径分隔符/点/空格并支持非 ASCII 字母。

### manager.go

**用途**：定义一次渗透任务的内存句柄 `Task` 与进程级 `Manager`。`NewManager(dir, proxyAddr)` 打开 PostgreSQL（强制唯一数据源）、恢复 finding 重测、建 LLM 录制/用量表、启动流量录制代理（并恢复未完成的 host 删除暂存）、读取各类开关（流量捕获、LLM 录制、联网搜索、全局代理）、创建资产补全引擎 `enrich`、同步浏览器 MCP 代理。`Manager` 同时托管任务集合、活跃任务、并发与 worker 配置、全局代理与设置读写。

**关键类型/函数**：
- `Task`：ID（PG 任务 id 字符串）、ExpID（所属 exploration）、描述/目标、LLM 链与故障转移状态、SourceTaskIDs/CompanyIDs、TimeoutSeconds/PlanHeartbeatSeconds/CoverageEnabled、`Store`（探索存储）、`Guard`、`notify` 通道、`lifecycleMu`/`llmMu`/`trigMu`、`pendingTriggers`。
- 生命周期视图：`taskLifecycleState` + `lifecycleSnapshot()`/`updateLifecycle()`（读写均在锁内拷贝切片/指针，避免别名竞争）、`taskLLMState` + `llmStateSnapshot()/setLLMState()`（revision 单调）。
- 任务加载与托管：`LoadExisting`（从 PG 加载未归档任务，默认活跃任务取最新创建）、`taskFromPG`、`List`（置顶优先、组内按置顶时间/ID 倒序）、`Task/ActiveTask/SetActive/ResolveTask`、`forgetTask`。
- 生命周期持久化（均持 `taskStateMu` 保证 PG 写入顺序与内存镜像发布顺序一致）：`SetTaskPaused`、`ApplyTaskAdmission`（单条 UPDATE 原子写 status/paused/queued/queued_at/queue_mode 及 timeout 复活时清 first_run_at/deadline_at）、`ApplyTaskPause`、`EnqueueTask`、`DequeueTask`、`StampTaskFirstRun`、`SetTaskStatusGuarded`（终态 CAS，`completed↔timeout` 先到先得）、`SetTaskStatus`。
- 删除：`DeleteTask(id, DeleteTaskOptions)` —— 文件暂存（`stageTaskFiles`/`taskFileDeleteStage`）、流量暂存、`DeleteTaskCascadePrepared`、提交后清理，失败时 `rollbackTaskDelete`；`DeleteTaskResult` 回报各项删除计数；`taskDeleteCommittedError` 标记「已提交但清尾失败」。
- 配置：`Workers/SetWorkers`（默认 3）、`ConcurrencyLimit/SetConcurrency`（默认上限 5）、`TrafficEnabled/SetTrafficEnabled`、`LLMRecordEnabled`、`LLMPoolEnabled/SetLLMPoolBindFallback`、`NoaCompactionEnabled`、`WebSearch/SetWebSearch`、`GlobalProxy/SetGlobalProxy`、`ProxyAddr/ProxyCACert`、`HostTools`、`Close`。
- 唤醒：`Task.Notify()`（非阻塞单槽）与 `NotifyDone/NotifyFinding/NotifyGoal/NotifyHint/NotifyGoalDeleted/NotifyGoalEdited/NotifyCancelled` 把具体事件追加到 `pendingTriggers`，供 planner 经 `drainTriggers()` 一次性取走。

**依赖与协作**：依赖 `db`（PG、ExplorationStore、AssetStore）、`traffic`、`enrich`、`intercept`、`guard`、`agent`。被 `Server`、`Engine`、`scheduler`、`orchestration` 等广泛调用；并发准入与任务目录生命周期由 `goals.go`/`task_control.go` 调用其方法。

**备注**：`taskStateMu` → `m.mu` 的加锁顺序避免「旧请求先写 PG 却后发布内存」；`lifecycleMu`/`llmMu` 保证快照一致（测试覆盖 4 写 4 读并发）。`Task.notify` 为容量 1 通道，突发唤醒可合并，事件负载在 `pendingTriggers` 中累积。删除文件只清任务自有工作目录与 `exp<id>` 转录（含子 agent），并保证幂等。

### engine.go

**用途**：自主探索引擎。每个已启动任务拥有一个 `plannerLoop` 协程和 N 个 `workerLoop` 协程（N=`m.Workers()`，在 `Run` 时读取），事件驱动：图谱变化经 800ms debounce 唤醒 planner，planner 读态势、判目标、产出意图；worker 从 frontier 领取意图并执行。引擎不提供模拟模式，LLM 未就绪时循环空转等待；`resolve` 由 `Server` 注入为任务级权威解析器（planner/worker 各自绑定 LLM profile/链）。

**关键类型/函数**：
- `Engine` 字段：`started/lastAct/llmCalls/paused/deleting/dropCnt/plannerRound/settling/deadline/stamped/inflight/coordStarted` 等 `sync.Map`；`runtimes map[string]*taskRuntime`（任务级 ctx + WaitGroup，供 `StopTask` 统一取消并等待）；`execCtx/execCancel`（每次 Plan/Execute 的可取消执行 ctx）；`work map[int64]*workExecution`（单意图控制）；`steerBox`（实时纠偏队列）；`debounce`、`bc *Broadcaster`、`resolve/readiness`。
- 启动与生命周期：`NewEngine`、`Run(ctx,t)`（幂等：已在跑仅 `Notify`；注册 1+workers 协程；启动 deadline 协调器；只有 `HasActiveIntent()` 为假才 kick 首轮 planner，种子意图任务跳过）、`Pause(taskID,cause)`（置暂停并 `cancelExec`）、`Resume(t)`（删除屏障下不可清除）、`BeginDelete/AbortDelete/IsDeleting`、`StopTask`（阻塞等待全部任务协程退出并清空所有 per-task 状态）、`Started/IsPaused/LastActivity/Ready/ReadyFor`。
- 调度循环：`plannerLoop` —— 心跳定时器（`PlanHeartbeatSeconds`，下限/默认 600s）在每次边沿（`t.notify`）或心跳后重臂；`runRound(src)` 先 debounce 合并突发事件，依次经过：解析 planner（nil 即空闲）、暂停/删除/终态/settling 早退、goalless 分支（无 open 目标则不调 LLM，只据 `HasActiveIntent` 判 done 并落终态）、`beginTaskOperation` 准入、`stampFirstRun`、`execContextFor`+`clockCtx`、写一轮 `round` 活动、`drainTriggers`、`BeginLLMCall`→`planner.Plan`→`EndLLMCall`；若 `met` 则 `SetTaskStatus(done)` 并 `cancelExec(AbortGoalMet)` 取消在跑 worker。
- worker 侧：`workerLoop` 每轮检查解析器/暂停/删除/settling/终态，`beginTaskOperation` 后 `runWorkerStep` → `claimNext`（`Frontier(20)` 中逐个 `ClaimIntent`）→ `runIntent`。`runIntent` 统一处理：执行 `worker.Execute`/`ExecuteWithMessage`（带 `steerHooks`）、`model_error` 退避重跑（`modelErrorRetryPolicy`，默认 2 次×3s）、`detachWork` 后按取消原因/状态分流：用户 pause→意图回 `open`、用户 cancel→落 `paused` 等清理、超时 settling→`exhausted`、任务终态→`stopped`、被 planner kill→`stopped`、出错→`blocked`（配额耗尽记 `IntentBlockedLLMQuota`）、步数/超时上限→`exhausted`、否则 `done`，并 `NotifyDone`。
- 单意图控制：`registerWork/detachWork`、`ControlWork`（pause/cancel，带 30s 等待超时与 ctx 取消，返回收尾错误）、`KillWork`、`SteerWork/drainSteer`、`KillWork`；`steerHooks` 包装 guard hooks：`PreToolUse` 先投递纠偏消息并阻止该次工具调用；`Stop` 在「仅思考无正文无工具」的空转回合注入续跑指令（`emptyTurnNudge`），配额 `emptyTurnNudgeLimit()`（默认 2，来自空响应重试次数配置）。
- 活动：`emitActivity`（`appendActivity` 最多 3 次重试 → 失败则 `bumpDrop` 计数并输出含 FK 诊断的日志 → 成功则 `Broadcaster.Publish` 并 `touch` 心跳）；`BeginLLMCall/EndLLMCall/ActiveLLMCalls`；`nextPlannerRound`。
- 人工消息路径：`runDetachedIntent` 在 worker 池之外为 `paused` 意图起独立 goroutine（CAS `paused→running`，不竞争 frontier 槽位，持一次任务操作准入）。

**依赖与协作**：依赖 `Manager`（workers 数、状态写入、assets、enrich）、`agent`（`Planner.Plan`、`Worker.Execute`、`MainAgent`、`AbortCause`）、`db`（ExplorationStore 节点 CAS、活动表）、`norma/harness`、`intercept`。领域任务控制（`applyTaskControl`）在 `task_control.go`，引擎状态被 `Server` 的 `stats`/`streamActivity` 读取。

**备注**：并发模型=每任务 1 个 planner + N 个 worker + 1 个 deadline 协调器，共享任务级 `taskRuntime.ctx`；执行级取消使用 `context.WithCancelCause` 并携带带名原因（`paused_by_user`、`killed_by_planner`、`goal_met`、`settle_drain_timeout`、`task_deleted` 等），`taskExecutionPaused` 据此把运行中意图退回 frontier。`deleteMu` 读写锁使「安装删除屏障」与「登记任务操作（`beginTaskOperation`）」原子互斥，删除等待 `inflight==0` 不会出现「检查后新建文件」竞态。

### engine_timeout.go

**用途**：任务级超时协调器与有序收尾时序（`docs/任务级超时与收尾设计.md` §4/§8.5），绝对墙钟计时，含暂停期间也继续计时。

**关键类型/函数**：`isSettling/markSettling`（settling 标记，仅首个调用者返回 true）；在跑计数 `beginTaskOperation/decInflight/inflightCount`（`beginTaskOperation` 在 `deleteMu` 读锁下校验删除屏障后自增，避免与删除竞态）；`taskDeadline`（优先内存 map，回退 DB `DeadlineAt`）、`stampFirstRun`（首次真正运行盖章 `first_run_at`+`deadline_at`，每进程一次）、`clockCtx`（把 `agent.TaskClock{DeadlineUnix, Final}` 注入执行 ctx，供 worker/planner 收缩预算并选择超时收尾词）、`resetTimeoutRevival`（终态 `timeout→running` 复活后清理内存超时态）；`startDeadlineCoordinator`（幂等，`Run` 与重启恢复路径都会调用，使非活跃 timeout 任务到点也能收尾）、`deadlineCoordinator`（轮询至截止，最长单次睡眠 30s）、`settleTask`（①settling → ②/③ 停领与丢弃普通唤醒 → ④ 等 `inflight==0`，超过 `settleDrainGrace=90s` 调 `cancelExec(AbortSettleDrainTimeout)` → ⑤ `runFinalPlannerRound` 仅跑一轮终局 planner（`Final=true`，不挂 execCancel）→ ⑥ `SetTaskStatusGuarded`：met→`done`，否则 `timeout`）。

**依赖与协作**：与 `engine.go` 的 `Run`/`plannerLoop`/`runIntent` 协同（它们检查 `isSettling` 并按 settling 分支归类意图为 `exhausted`），调用 `Manager.StampTaskFirstRun`/`SetTaskStatusGuarded`。

**备注**：`settleDrainGrace` 90s、`deadlinePollInterval` 2s、`deadlineMaxSleep` 30s。终局轮若 LLM 尚未就绪会等待（受 ctx 限制）而非直接判超时，避免可完成任务被误判。

### orchestration.go

**用途**：P2 跨任务编排 host 工具集与内置工具/提示词播种及一次性迁移。host 工具需要访问 `Manager`（任意任务 Store）、`Engine`（暂停）与建任务流程，因此放在 server 层；它们作为 host 工具注入每个 agent 基列表，再由 DB `tools` 表按绑定过滤（默认只绑给 `auto`；`bind_finding_traffic` 绑 `reporter`）。

**关键类型/函数**：`hostTools()`（聚合 Traffic 工具 + 编排工具 + finding 重测工具 + `platformTools()` + 用户自定义工具，并返回 `deferred` 自定义工具名→绑定 agent）；`orchestrationTools()` 包括 `list_tasks`、`list_llm_profiles`、`spawn_task`、`pause_task`、`get_task_graph`、`list_task_findings`、`add_task_hint`、`get_worker_trace`、`list_worker_traces`、`search_all_worker_traces`、`get_task_node_detail`、`update_finding_report` 与 finding 流量类工具；读工具经 `delegateToTask` 把 `task_id` 指向的任务 Store 构造成临时 `ToolSet` 调用同一 per-task 工具（复用逻辑）；`toolSpawnTask` 校验参数（含来源任务上限/存在性、LLM profile 继承顺序：显式 id > 父任务 pin > 全局激活），`CreateTaskWithOptions` 后写 `parent_ref` 并复用 `s.launchTask`；`toolPauseTask` 调 `applyTaskControlWithCause(AbortPausedByOrchestrator)`；`deriveTaskStatus`。播种与迁移：`seedOrchestrationTools` 串联 `SeedTool`、`refreshBuiltinToolSchemas`（flag 版本化刷新 schema）、各 `seed*/unbind*` 一次性绑定修正、`reseed*Prompt`（goals/mainagent/planner/worker 提示词版本升级）、`seedReporterAgent`、`upgradeReporterTriggerMessage` 等。

**依赖与协作**：被 `assembly.go` 的 `ToolAugment`（经 `hostTools`）与 `Server.New`（`seedOrchestrationTools`）使用；调用 `Manager.CreateTaskWithOptions/Task/List/Assets/PG`、`Server.launchTask`、`applyTaskControlWithCause` 与 finding 工作流工具。

**备注**：一次性迁移全部由 `settings` 标志（如 `tool_schema_refresh_v7_list_facts_paging`、`goal_met_unbind_default_v1`、提示词版本 flag）守卫，保证重启幂等且不覆盖用户改动。与 `task_llm.go` 的关系：`spawn_task`/`list_llm_profiles` 使用 `loadProfileConfig`、`Task.LLMProfileID`、`llmStateSnapshot` 等 `task_llm.go` 提供的任务级 LLM 路由能力，但本文件本身只负责工具面与播种，不实现 provider 链与故障转移（那在 `task_llm.go`/`llmpool.go`）。工具权限用 `roTool`（只读、可并发、自动允许）/`wrTool`（写、自动允许）构造。

### assembly.go

**用途**：启动时把 PG 中的 Agent 可见性与工具表接入 `agent` 运行时钩子。

**关键类型/函数**：`wireAgentAugment(pg, skillDir, hostTools)` 设置 `agent.ToolAugment`：按 `AgentSkillNames` 从磁盘加载可见 skill 为一个 `skill.Registry`（Skill 元工具）；读取 `AgentVisible(agentID,"mcp")` 与可见 skill 的 `mcps:` 字段，连接启用的 stdio MCP（直连可见且非门控→全局解锁；被 skill 引用→deferred，随 skill 加载 `unlockSkill` 解锁），返回 `agent.DeferredInfo`；再追加 `hostTools()` 并把 `deferred` 自定义工具登记；`cleanup` 负责关闭 MCP 连接。`seedPrompts` 把内置提示词写入 `agent_prompts`（仅空时）。`wireTools(pg, domainReg)` 设置 `FindingTrafficBindingEnabled` 与 `agent.ToolResolve`：从 `ListTools` 读取工具表，按 `Enabled` 与 `Agents` 绑定过滤内置工具并用 DB 描述/schema 装饰、外包 `meterTool` 计量；对数据库已绑定但基础列表缺失的领域工具用 `buildDomainReg`（仅真实 AssetStore、nil ExplorationStore）注入；拼接 `kind="shell"` 工具的 Bash 环境说明；按 `InteractiveShell` 开关注入 `shell_*` 工具并补 Bash 描述。`buildDomainReg`、`idSet`、`contains`、`jsonStrSlice/jsonStrMap` 为辅助函数。

**依赖与协作**：被 `Server.New` 调用；依赖 `db`、`agent`、`traffic`、`norma/skill`、`actool`。与 `orchestration.go` 的 `hostTools` 配合。

**备注**：装配在每次 agent run 时触发（`ToolAugment` 闭包重建），因此工具表/可见性修改对下一次 run 生效；server 级领域工具故意无 ExplorationStore，把探索图工具绑定给无任务 agent 只会返回提示而非崩溃。测试 `assembly_test.go` 覆盖可见 skill 打包。

### scheduler.go

**用途**：P3 触发器调度器。每 5s tick，先调用 `s.reconcileConcurrency()` 补位排队任务，再 `step()` 扫描启用触发器；每次触发通过 `StartTriggeredRun` 在目标 agent 的每 agent 队列中入队一个新会话（同 agent FIFO、不同 agent 并发）。仅自定义 agent 可挂触发器。

**关键类型/函数**：`Scheduler{s, pg, tick}`、常量 `schedKeyLastFinding/last_timeout/last_toolcall/last_taskcreate/fired_goals`；`newScheduler`、`Run`、`init`（首次启动设置各水位与已触发目标集合，历史事件不补放）、`step`（`ListEnabledTriggers`，依次 `fireIntervals`、`fireFindings`、`fireGoals`、`fireTaskTimeouts`、`fireTaskCreates`、`fireToolCalls`）；各 fire 函数按水位单调推进（无论是否有活跃触发器都推进水位，避免后开启触发器回放积压），消息附事件上下文（finding/目标/超时/创建/工具调用的截断输入输出）；`mustState/firedGoalSet/saveFiredGoalSet` 持久化到 `sched_state`；`containsFold`、`trunc`。

**依赖与协作**：由 `Server.New` 以 goroutine 启动；调用 `Server.reconcileConcurrency`、`Server.StartTriggeredRun`（`conversations.go`）、`db` 的 `NewFindingsSince/MetGoals/TimedOutTasksSince/NewToolCallsSince/NewTasksSince/TouchTriggerFire/SetSchedState`。

**备注**：状态持久化在 PG，重启后按水位续跑不重复触发。`fireToolCalls` 跳过 `report_finding` 失败的记录。调度器与 IM 推送 `notifier` 独立并行，互不阻塞。

### broadcast.go

**用途**：每任务内存活动发布订阅 `Broadcaster`。

**关键类型/函数**：`Broadcaster{subs map[string]map[chan db.Activity]struct{}}`；`NewBroadcaster`、`Subscribe(task)`（256 缓冲通道 + `sync.Once` 幂等取消订阅，并在无订阅者时清理任务键）、`Publish(task, a)`（持锁非阻塞投递，缓冲满则丢弃——客户端凭 seq 游标重连从 DB 补齐，绝不阻塞引擎）。

**依赖与协作**：`Engine` 持有 `bc` 并在 `emitActivity` 发布；`server.go` 的 `streamActivity` 订阅。

**备注**：存储（activity 表）与实时流来自同一次 `emitActivity`，不会分叉；SSE 端以 `id:` 行携带活动 ID 供浏览器重连。

### logsink.go

**用途**：捕获标准 `log` 包输出并镜像到内存环形缓冲（容量 3000）、SSE 订阅者与 `server_logs` 表，同时仍直通 stderr。

**关键类型/函数**：`LogLine{Seq, DBID, TS, Level, Tag, Text}`、`dbWriteReq`、`logSinkT`、全局 `logSink`；`StartLogCapture()`（`log.SetOutput(logSink)`，启动尽早调用）、`SetDB(ctx, pg)`（`sync.Once`：回填最近 100 条到环前面，启动异步写协程从 2000 缓冲通道取行 `InsertLog` 并把 `DBID` 写回环中对应 seq）、`Write`（`io.Writer`）、`add`（分配 seq、入环、非阻塞投递 DB 与订阅者）、`recent(since, limit)`（返回 `Seq>since` 的行与最新游标）、`subscribe`、`parseLog`（剥离 LstdFlags 前缀、提取 `[tag]` 与捕获时间）、`levelOf`（关键词判 info/warn/error）。

**依赖与协作**：`Server.New` 中 `logSink.SetDB(ctx, m.pg)`；`server.go` 的 `getLogs/getLogsHistory/streamLogs` 读取环、查询 DB 历史与订阅实时流。

**备注**：DB 写入在极端负载下满队列即丢弃（通过 `os.Stderr` 报错，避免递归打日志）；环形缓冲无锁外回流，读接口持锁拷贝。

### webui_embed.go / webui_stub.go

**用途**：前端分发有两种构建标签版本。`webui_embed.go`（`//go:build embedui`）用 `//go:embed all:webui/dist` 把静态导出的 Next.js 前端编进二进制，`webuiHandler()` 依次尝试「精确文件 → `<p>/index.html` → `<p>.html`」，均不存在则回落 `index.html` 交给客户端路由；`serveFileIfExists` 判断常规文件后 `http.ServeFileFS`。`webui_stub.go`（`//go:build !embedui`）返回 404 提示，开发时用 `next dev`、发布用 `-tags embedui` 构建（需要先 `npm run build:static` 并拷贝 `web/out` 到 `server/webui/dist`）。

**依赖与协作**：`Server.Handler` 把它挂在根路径 `/`（`/api/` 之外）；该路径公开不鉴权，鉴权在前端与 `/api` 层完成。

**备注**：`all:` 前缀用于包含 `_next/`（下划线开头）目录；两文件互斥由 build tag 保证。

### dto.go

**用途**：DTO 序列化层，把 `db` 结构重塑为前端 `web/src/lib/types.ts` 规定的形状，避免内部模型泄漏到 API。

**关键类型/函数**：`TaskDTO`（含派生 `status`、RFC3339 时间与 unix 副本、TokenTotalDTO、Goals/Finding 计数、LLM 链字段、归档阻塞字段）、`FindingSeverityDTO`、`TokenTotalDTO`；`taskDTO`、`applyTaskArchiveBlocker`、`completedRFC`；`TrafficExchangeDTO/trafficDTOs`；`TaskNodeDTO/taskNodeDTO(s)`；`GoalDTO/goalDTO(s)`（解包 payload 的 text/vulnclass）、`ConstraintDTO`；`EdgeDTO/edgeDTOs`；`CoverageAssetRefDTO`；`FindingDTO/FindingAssetDTO/findingDTO`（解析 worker `report_finding` 的 payload）、`findingDTOsForTask`/`findingDTOsForOwner`、`findingFromDB`、`findingAssetDTOs`、`assetLabel`；`ActivityDTO/activityDTO(s)`；`AgentDTO/agentDTO(s)`、`LLMProfileDTO/llmProfileDTO(s)`；工具函数 `i64s`、`rfc3339`、`rawString`、`idStrings`。

**依赖与协作**：被 `server.go`、`server_mgmt.go` 等全部处理器使用；依赖 `db` 与 `traffic`。

**备注**：纯转换代码无锁无状态；`FindingDTO` 的归属/继承判定与归档阻断由调用方（`server.go` 的 `findingProvenanceInTask`、`applyTaskArchiveBlocker`）提供。

---

## 测试文件一览

| 测试文件 | 覆盖对象 | 验证要点 |
| --- | --- | --- |
| engine_cancelcause_test.go | `engine.go` 取消原因、`engine_timeout.go` 的 settling/删除屏障 | `Pause`/`KillWork`/`ControlWork` 携带带名原因（`paused_by_user`/`killed_by_planner`/`work_paused_by_user`/`work_cancelled_by_user`）；单意图取消不影响任务 ctx；`settle_drain_timeout` 与 `goal_met` 区分；暂停后新执行 ctx 立即带 `paused_race_guard`；恢复后生成新 ctx 且旧原因保留；删除取消会把运行中意图退回 frontier；`Resume` 不清除删除屏障；bootstrap 准入清除排队暂停屏障。 |
| engine_emptyturn_test.go | `engine.go` 的 `isThinkingOnlyTurn`、`steerHooks.Stop` | 仅思考（无正文无工具）判定；空转回合注入 `emptyTurnNudge` 且不硬停；正常回复不介入不计数；达配额后放行；limit<=0 关闭；尊重 inner 的硬停或自有续跑消息；缺少计数器时不注入。 |
| engine_llm_calls_test.go | `Engine.BeginLLMCall/EndLLMCall/ActiveLLMCalls` | 64 并发调用计数准确回到 0；多余 end 不会出现负值。 |
| manager_lifecycle_test.go | `Task.lifecycleSnapshot/updateLifecycle` | 快照与更新都拷贝切片/指针，修改返回值或入参不影响内部状态；4 写 4 读并发下快照字段保持一致（status/queued/paused/queueMode 及时间一致）。 |
| manager_delete_files_test.go | 任务删除文件暂存（`stageTaskFiles`/`deleteTaskFiles`）、`Manager.DeleteTask` 回滚 | 种子流程为目标登记资产；删除仅清任务自有工作目录与 `exp<id>` 转录；仅转录存在也能报告删除；缺失目标幂等；暂存回滚可恢复目录与转录、恢复失败时保留暂存并合并原错误；注入 PG BEFORE DELETE 触发器失败时文件与流量目录/索引均被恢复。 |
| assembly_test.go | `assembly.go` 的 `wireAgentAugment` | 磁盘 skill 未对 planner 可见时无 Skill 元工具，开启 `ToggleSkillVisibility` 后 `ToolAugment`/`AugmentTools` 均打包出 Skill 元工具（并恢复原可见性）。 |
| core_test.go | `server.go` 路由 + `Manager` + `engine` 端到端 | 真实 serve mux 下创建任务返回 201 与 exploration_id；目标节点异步播种；`/api/tasks` 与 `/api/stats?task=` 中 `engine_mode` 与 `active_task.engine_mode` 一致；非规范 id（`000<id>`）删除仍归一；级联删除 exploration 节点、finding、LLM 记录、任务目录与主/子 agent 转录。 |
| mgmt_test.go | `server_mgmt.go` 管理 API | `/api/agents` 至少含 5 个内置 agent；提示词模板非法变量返回 400、合法模板可保存、预览能替换变量；MCP 创建后可设为 planner 可见、资源侧反查可见、删除后清理。 |
| testmain_test.go | 全部 `server` 集成测试 | 启动时获取 PostgreSQL advisory lock（7337741002）并在结束时释放，若数据库不可用直接运行测试（各用例自行 skip），避免与 `db`/`agent` 包测试的清理竞争。 |
