# LLM 池、LLM 记录、MCP HTTP 客户端、通知、侧边问答与自更新包文件说明

## 目录职责概述

- **llmpool/**：LLM 故障转移池。把多个 LLM 配置（`llm_profiles`）包装成一条有序链路，作为 `llm.Provider` 装饰器对外提供服务。`pool.go` 负责按轮询顺序尝试并在失败时切换、按上下文窗口跳过容量不足的成员；`health.go` 维护进程级熔断注册表（`Registry`），记录失败次数、熔断窗口与持久化回调。它是 norma SDK 之上的编排层，不直接访问数据库，持久化由宿主注入。
- **llmrec/**：LLM 调用记录装饰器。`llmrec.go` 的 `Recorder` 包装具体 Provider，记录每次 `Stream`/`Complete` 的用量（`llm_usage`）、标准化请求/响应体（`llm_records`）；`capture.go` 的 `Capture` 经 context 传给 HTTP 传输层，把未经归一化的原始请求体与每一次重试的原始响应字节（含 SSE 帧）捕获回来。它通常位于 `llmpool` 链的每个成员内部，使失败尝试也按各自配置名落库。
- **mcphttp/**：远程 MCP 客户端。`client.go` 实现 MCP Streamable HTTP（JSON-RPC over POST，服务端可选 JSON 或 SSE 应答）与旧版 SSE 传输（长连 GET `/sse` + POST `/message`），把远程工具适配为 `mcp__server__tool` 形式的 `CoreTool`，也可绕过权限层直接 `Call`。
- **notify/**：漏洞发现的 IM / 邮件推送适配层，叶子包只依赖标准库。包含渠道注册表与 `Channel` 接口（`channel.go`）、事件与消息载荷（`event.go`）、过滤（`filter.go`）、渲染/截断/打包（`render.go`、`markdown.go`、`html.go`）、凭据掩码与配置合并（`mask.go`）、带 SSRF 拨号守卫与错误脱敏的 HTTP 基础层（`http.go`），以及钉钉、飞书、企微、Telegram、Webhook、SMTP 邮件六个渠道适配器。宿主（server）负责编排、限流、重试与落库。
- **sidequestion/**：`/btw` 旁路问答。`capture.go` 在主 Agent 的模型调用边界捕获不可变上下文快照；`context.go` 与 `request.go` 负责历史回放、滚动摘要、副本压缩与上下文预算；`service.go` 对具体 Provider 发起单次完成（不建 agent 会话、不接工具执行器、不进故障转移链）。`README.md`、`CONTEXT_BUDGET.md`、`VALIDATION.md`、`validation-*.json` 记录设计、预算策略与验证证据。
- **selfupdate/**：页面一键更新。`github.go` 查询 GitHub Release 并以 HTTPS + 域名白名单下载资产（支持私有仓库令牌）；`stage.go` 下载 zip、比对 `SHA256SUMS`、解压并冒烟，暂存为 `artex.new`；`bootstrap.go` 在进程启动最早期完成校验、换装、尝试计数、自动/手动回滚与稳定确认；`selfupdate.go` 定义路径、版本比较、退出码 75 协议与标记文件。

协作关系：server 按 `llm_profiles` 构造 `llmpool.Pool`，每个成员由 `llmrec.Wrap` 包裹（内部按需挂 `Capture`）；`llmpool` 的失败切换与 `llmrec` 的用量/报文记录共用同一套 `llm.Provider` 接口。`sidequestion` 通过 `llmpool`/`llmrec` 之上的具体 Provider 绑定读取实际选中模型，其请求仍可被 `llmrec` 统计用量，但不进入工具执行与主 transcript。`notify`、`mcphttp`、`selfupdate` 为独立业务基础包，仅通过 server 层与其他模块组合。

## 按包清单速查

### llmpool/

| 文件 | 行数 | 一句话用途 |
| --- | --- | --- |
| pool.go | 299 | 故障转移池：成员排序与轮询、可用性/窗口过滤、`Stream`/`Complete` 切换与错误分类 |
| health.go | 184 | 熔断注册表：失败计数、硬/软熔断、退避阶梯、策略覆盖、持久化与快照 |
| pool_test.go | 370 | 池行为单测：故障转移、熔断、轮询、窗口跳过、耗尽错误 |
| health_policy_test.go | 67 | 熔断策略覆盖（阈值、冷却、关闭软熔断、零值默认）单测 |

### llmrec/

| 文件 | 行数 | 一句话用途 |
| --- | --- | --- |
| llmrec.go | 388 | 记录装饰器：用量计量、请求/响应序列化、上下文中的任务/worker 标识 |
| capture.go | 162 | 原始报文捕获：经 context 挂载，Tee 响应流并按尝试保存状态码与字节 |
| llmrec_test.go | 125 | 任务 ID 绑定、会话解析、`Complete` 透传与取消时单次用量记录测试 |
| capture_test.go | 103 | 捕获器空值容忍、单次原文、重试多次拼接与无 HTTP 时为空测试 |

### mcphttp/

| 文件 | 行数 | 一句话用途 |
| --- | --- | --- |
| client.go | 578 | MCP 远程客户端：Streamable HTTP 与旧版 SSE 两种传输、工具适配、会话关闭 |
| client_sse_test.go | 107 | 旧版 SSE 客户端的端点发现、初始化与工具调用测试 |

### notify/

| 文件 | 行数 | 一句话用途 |
| --- | --- | --- |
| notify.go | 95 | 包说明、渠道与事件常量、级别序数与中文标签 |
| channel.go | 194 | `Channel` 接口、注册表、永久错误标记、JSONB 配置读取 helper |
| http.go | 255 | 共用 HTTP 客户端：SSRF 拨号守卫、跨主机重定向拒绝、`doJSON` 错误分级与地址脱敏 |
| mask.go | 252 | 凭据掩码、配置合并与「目的地变更需重新表态凭据」安全校验 |
| render.go | 160 | UTF-8 安全截断、单行化、HTML 安全截断、按整条打包计数、资产行 |
| markdown.go | 203 | Markdown 系渠道（钉钉/企微）标题、正文渲染、转义与批量打包 |
| html.go | 140 | 邮件 HTML 正文渲染（内联样式）与 HTML 转义 |
| webhook.go | 224 | 通用 Webhook 渠道：可配方法/头/JSON 模板、默认模板与模板函数 |
| email.go | 215 | SMTP 邮件渠道：隐式 TLS/STARTTLS、认证、4xx/5xx 分级、RFC 5322 组装 |
| dingtalk.go | 160 | 钉钉机器人：加签 URL、ActionCard/Markdown 投递、errcode 判定、URL 校验 |
| feishu.go | 206 | 飞书机器人：交互卡片、反向加签算法、code/StatusCode 判定 |
| telegram.go | 191 | Telegram Bot：HTML 渲染与转义、按字符预算打包、ok/error_code 判定 |
| wecom.go | 78 | 企业微信机器人：4096 字节截断、errcode 与 45009 限流分类 |
| filter.go | 119 | 渠道过滤条件契约：解析宽容策略、写时校验、匹配判定 |
| event.go | 69 | 通知载荷契约：`Snapshot`、`Item`、`Message` 及标题/状态判断 |
| channels_test.go | 506 | 六渠道构造、签名、业务错误分类、验证与注册表覆盖测试 |
| email_test.go | 336 | 本地假 SMTP 服务器的投递、无认证、应答分级、明文拒发与配置容错测试 |
| filter_test.go | 143 | 过滤解析兜底、级别门槛、范围、类型关键词与状态变更开关测试 |
| http_test.go | 119 | `doJSON` 的 HTTP 状态分级、响应摘要限长与单行化测试 |
| mask_test.go | 403 | 掩码格式、合并规则、目的地变更守卫、重复保存容错与凭据键声明测试 |
| pack_test.go | 208 | 整条打包与 kept 计数、Markdown 转义、标题不带转义测试 |
| redact_test.go | 236 | 错误文本不泄露凭据的不变量、地址脱敏与跨主机重定向拒绝测试 |
| render_test.go | 150 | UTF-8 截断、字符/字节口径、单行化、HTML 标签/实体不切断、标签文案测试 |
| sign_test.go | 94 | 钉钉/飞书签名对照 OpenSSL 基准值、算法差异与 URL 校验测试 |
| ssrf_test.go | 193 | 环回地址默认拒绝与环境变量放行、阻断 IP 集合、SMTP 拨号守卫测试 |
| webhook_template_test.go | 106 | 模板能力边界：无方法、函数最少、无法访问未知数据、只能产出 JSON |

### sidequestion/

| 文件 | 行数 | 一句话用途 |
| --- | --- | --- |
| context.go | 374 | 上下文构建：历史分页回放与滚动摘要、快照副本压缩、预算裁剪、一次溢出恢复 |
| capture.go | 197 | 主 Agent 检查点捕获：父会话键、模型身份、快照发布、Provider 绑定与终态补齐 |
| request.go | 120 | 交换记录模型、输入/输出预算估算、消息组装与请求构建 |
| service.go | 67 | `SideQuestionService`：流式/非流式单次完成、文本与工具调用判断 |
| README.md | 66 | `/btw` 功能边界、持久化与恢复、HTTP 契约、验证与参考链接 |
| CONTEXT_BUDGET.md | 56 | 长对话与上下文预算设计说明：预算口径、摘要分块、缓存、验证记录 |
| VALIDATION.md | 93 | 工程检查、浏览器检查、真实模型对话与 Qwen 审查记录 |
| validation-2026-09-10.json | 297 | 真实验证的过程数据：可用性探测、流式/非流式断言、回答快照与审查原文 |
| context_test.go | 311 | 20 组边界与重启、预算口径、长回复/快照压缩、溢出重试一次、摘要失败与调用上限测试 |
| sidequestion_test.go | 266 | 检查点深拷贝与发布边界、池成员选择、请求压缩与工具配对、服务无工具、并发隔离测试 |

### selfupdate/

| 文件 | 行数 | 一句话用途 |
| --- | --- | --- |
| selfupdate.go | 175 | 包说明、升级路径推导、标记文件读写、版本比较、容器检测、退出码常量 |
| bootstrap.go | 299 | 启动自举：暂存件校验/冒烟/换装、尝试计数与自动回滚、稳定确认、手动回滚 |
| stage.go | 341 | 下载 Release zip、解析并比对 SHA256SUMS、解压、冒烟、暂存与进度回调 |
| github.go | 175 | GitHub Release 查询与下载客户端：仓库常量、域名白名单、令牌注入、资产命名 |
| github_test.go | 151 | 私有/公开 Release 下载、令牌不外泄、认证错误提示测试 |
| selfupdate_test.go | 459 | 版本比较、路径命名、校验/冒烟拒篡改、换装、回滚可逆、标记计数与结算测试 |

## 逐文件说明

### llmpool/pool.go

**用途**：把若干 LLM 配置组成一条有序故障转移链，实现 `llm.Provider` 的两个方法。成员在构造时即按「活动配置优先、其余按优先级降序」排好，池本身无状态变更，所有可变健康状态委托给共享 `Registry`，因此并发安全且对同一进程的所有任务生效。

**关键类型/函数**：`Member`（ID、Name、Model、Format、Priority、Rank、WindowTokens、Prov）、常量 `RankActive`、错误 `ErrExhausted`、`Pool`（members、health、原子轮询计数）、`New`、`Members`/`Head`、`Stream`、`Complete`、`order`、`rotateGroups`、`statusOf`、`shouldFailover`、`isHardFailure`、`trimErr`、`estimateTokens`、`blocksLen`。

**依赖与协作**：依赖 `norma/llm` 的请求、事件与 Provider 接口，以及同包的 `health.go`。被 server 用于包装真实 Provider；通常每个成员已由 `llmrec` 包裹，失败尝试按自身配置名记录。

**备注**：核心不变量是「只在尚未向调用方 yield 任何事件前切换成员」，避免重复输出破坏对话历史；流中错误原样上抛。是否切换由 HTTP 状态决定：无状态（传输故障）、401/402/403/404/408/429 与 5xx 切换；上下文取消与 400 不切换。401/402/403/404 视为硬失败立即熔断。`order` 跳过冷却中与上下文窗口放不下的成员，全被过滤时仍探测链首以免引擎停摆；同 Rank 组由原子计数轮转起点分摊负载。

### llmpool/health.go

**用途**：提供进程级熔断注册表，记录每个配置的连续失败、累计熔断次数、冷却截止时间与最后错误，并支持将状态持久化到数据库以便重启后仍遵守冷却窗口。

**关键类型/函数**：`State`（Fails、Trips、OpenUntil、LastError、LastAt、`Open`）、`Registry`（互斥锁、状态表、persist/forget 回调、策略覆盖）、`NewRegistry`、`SetPolicy`、`Restore`、`Get`、`IsOpen`、`Pass`、`Trip`、`Reset`、`Snapshot`；包内 `backoff`、`softTripAfter`、`tripAfter`、`coolFor`。

**依赖与协作**：仅依赖标准库 `sync`/`time`；`persist`/`forget` 由 server 注入以读写数据库，所有 IO 都在释放锁之后调用，不在热路径持锁。被 `Pool` 的 `order`、`Stream`、`Complete` 频繁调用。

**备注**：默认退避阶梯为 1 分钟、5 分钟、30 分钟（末级重复）；连续瞬时失败 3 次触发软熔断，确定性失败（硬）首次即触发。`SetPolicy` 可覆盖阈值（负数表示瞬时失败永不熔断）和固定冷却时长。`Pass` 清除计数并触发 forget；`Reset` 对应 UI「立即恢复」；`Trip` 返回本次是否刚刚打开断路器，供调用方只记录一次日志。`Restore` 用于启动时从库加载，不经持久化回调。

### llmrec/llmrec.go

**用途**：`Recorder` 是 `llm.Provider` 的记录装饰器，拦截每次 `Stream` 与 `Complete`：始终写入轻量用量行（`llm_usage`，支撑 token 统计，失败/中断也记录），在 `enabled` 允许或未提供时额外序列化请求体并写入完整记录行（`llm_records`，含文本、思考、停止原因、用量、错误、原始报文）。

**关键类型/函数**：`Recorder`（inner、pg、model、prof、thinkingType、reasoningEffort、enabled）、`WithTaskID`/`TaskIDFrom`、`WithWorker`/`workerFrom`、`Wrap`、`parseSession`、`Stream`、`Complete`、`thinkingText`、`recordUsage`、`record`、`serializeRequest`。

**依赖与协作**：依赖 `db` 包（`InsertLLMUsage`、`InsertLLMRecord`、`ParseExpID`）、`norma/llm` 与 `norma/transcript`（读取会话 ID）；与 `capture.go` 配合把原始报文附加到记录。

**备注**：会话标识形如 `exp<N>-<role>` 时解析出探索 ID 与 lane；任务运行时通过 `WithTaskID` 附加真实任务注册 ID（缺省回退探索 ID），`WithWorker` 可覆盖 lane（如 `judge`）。用量在 `SEMessageStart`/`SEMessageDelta` 上用 `Add` 折叠（不能覆盖，否则清空输入侧计数）。请求体序列化只写工具名而不写 schema；思考参数记录「有效 type（每请求 `req.Thinking` 优先于配置）+ 配置 effort」。写库在任务操作内同步完成，避免任务删除后异步插入复活记录。

### llmrec/capture.go

**用途**：收集一次逻辑 LLM 调用在网络上真实传输的请求体与响应字节，弥补 `Recorder` 只能看到「已归一化」请求与解码后事件流的局限，用于线上排障与重放。

**关键类型/函数**：`Capture`（互斥锁、request、attempts）、`attempt`（status、body）、`teeBody`、`NewCapture`、`CaptureFrom`、`SetRequest`、`TeeResponse`、`RawRequest`、`RawResponse`、`Attempts`、`Attempt`。

**依赖与协作**：通过 context 键挂载；由 `llmrec.Recorder` 在开启报文记录时创建，norma 的 HTTP 传输（如 `agent.quotaAwareTransport`）在拨号路径上查找并调用 `SetRequest`/`TeeResponse`。全部状态由 `Capture` 互斥锁保护，避免流读取 goroutine 与结束快照竞态。

**备注**：`SetRequest` 只保留首个尝试的请求体（重试发送相同字节）。`TeeResponse` 为每次 HTTP 尝试记录状态码并包装响应体，读时镜像字节；`RawResponse` 在单次尝试时返回原样字节可直接重放，多次尝试之间插入 `===== attempt i/n — HTTP xxx =====` 分隔行，便于诊断限流与网关失败。`Attempts` 始终携带状态码，供上游报告「HTTP 401 + 报文」。`Capture` 方法均容忍 nil 接收者，未开启记录时无害。

### mcphttp/client.go

**用途**：为远程 MCP 服务提供两种 HTTP 客户端实现，并保持与 stdio MCP 相同的 `mcp__server__tool` 工具命名。支持 MCP Streamable HTTP（2025-06-18）与旧版 SSE（2024-11-05）。

**关键类型/函数**：`Client`、`New`（Streamable HTTP）、`NewSSE`、`initialize`、`Tools`、`wrap`、`Call`、`Close`、`call`/`notify`、`roundTrip`、`legacyRoundTrip`、`readLegacySSE`、`readSSEEndpoint`、`parseSSE`、`ToolName`、`normalizeHeaders`、`readSnippet`。

**依赖与协作**：依赖 `norma/llm`、`norma/permission`、`norma/tool` 构造 `CoreTool`；与 `mcp` 包共享工具命名约定。server 侧用其连接远程 MCP 行配置（自定义请求头取自该行的 env map，如 `Authorization: Bearer …`），并可为后端任务直接 `Call` 工具。

**备注**：Streamable HTTP 通过 POST 发送 JSON-RPC，请求头 `Accept: application/json, text/event-stream` 与 `MCP-Protocol-Version`；从初始化响应头捕获 `Mcp-Session-Id`，关闭时先 DELETE。`wrap` 为工具挂 `AskUser` 权限，并将结果经 `actool.Capture` 按会话输出上限截断或溢写，避免大结果灌爆上下文；`Call` 绕过权限层并拼接文本块、`isError` 时返回错误。`insecure` 选项跳过 TLS 校验以支持自签证书。旧版 SSE 用长连 GET 读取端点公告并启动后台读循环，POST 到 `/message` 后通过 pending map 等待对应 ID 的事件，`legacyMu` 串行化调用；`parseSSE` 以空行为事件边界，仅返回匹配请求 ID 的 JSON-RPC 响应，单行缓冲上限 8MiB。全部请求默认 120 秒超时（SSE 长连不设超时）。

### notify/notify.go

**用途**：定义通知领域的常量与展示辅助：渠道类型标识（钉钉、飞书、企微、Webhook、Telegram、邮件）、事件类型（漏洞创建、状态变更）、空 kind 兜底值，以及漏洞级别序数、带 emoji 的中文标签、处置状态中文翻译和级别门槛判断。

**关键类型/函数**：`KindDingTalk`/`KindFeishu`/`KindWeCom`/`KindWebhook`/`KindTelegram`/`KindEmail`、`EventFindingCreated`/`EventFindingStatusChanged`、`InitKind`、`severityRank`、`SeverityRank`、`SeverityLabel`、`StatusLabel`、`AtLeast`。

**依赖与协作**：无外部依赖，仅本包使用，被 `filter.go`、各渠道渲染器、`event.go` 等引用。

**备注**：未知级别序数为 0，任何非空 `min_severity` 都会将其挡掉（存疑不推）；未知级别标签原样回显、不臆造；`StatusLabel` 覆盖待处理、处理中、已确认、已处理、已修复、误报、忽略、重复、风险接受等状态，未知值原样返回。文件头明确本包为只依赖标准库的叶子包，渠道实现必须无状态、凭据一律从 `cfg` 参数读取。

### notify/channel.go

**用途**：定义通知渠道适配器的统一契约与注册表，并提供把 JSONB 反序列化后的 `map[string]any` 配置转为强类型的辅助函数。

**关键类型/函数**：`Channel` 接口（`Kind`、`Validate`、`Send` 返回送达条数与错误、`DefaultRatePerMin`、`SecretKeys`、`DestinationKeys`）、`registry` 显式映射、`Get`、`ValidKind`、`Kinds`、`PermanentError`、`Permanent`、`IsPermanent`、`cfgString`/`cfgInt`/`cfgBool`/`cfgStrings`/`cfgMap`。

**依赖与协作**：仅依赖标准库；各渠道实现（dingtalk、feishu、wecom、webhook、telegram、email）注册于此，`mask.go` 通过 `Get` 查询凭据键与目的地键。

**备注**：`Send` 返回实际送达条目数是核心设计——平台长度上限会导致截断，若整批标记成功，被截条目会静默消失；调用方只标记前 kept 条，其余留待下一批。`*PermanentError` 表示重试无意义（凭据错、请求非法等），瞬时故障才由上层退避重试。`SecretKeys` 与 `DestinationKeys` 分离是安全边界：允许「只改地址、凭据沿用」会让掩码失效，见 `PrepareConfigUpdate`。注册表用显式字面量而非 `init()` 自注册，新增渠道时能在编译期暴露遗漏。配置 helper 容忍数字字符串、单字符串数组、空键等表单输入偏差。

### notify/http.go

**用途**：所有 HTTP 类渠道共用的传输层：在拨号阶段拦截本机/链路本地等敏感地址，拒绝跨主机重定向，封装 JSON 请求发送并统一分类可重试与永久错误，同时对错误中的 URL 凭据做彻底脱敏。

**关键类型/函数**：`AllowLocalTargetsEnv`、`allowLocalTargets`、`isBlockedDialIP`、`blockInternalDial`、`notifyTransport`、`httpClient`、`respBodyLimit`、`doJSON`、`snippet`、`redactRequestTarget`、`redactTransportError`、`redactURLsInText`。

**依赖与协作**：仅标准库；被 `webhook`、`dingtalk`、`feishu`、`wecom`、`telegram` 的 `Send` 使用，`email.go` 的 `emailDial` 复用 `blockInternalDial`。

**备注**：SSRF 守卫默认拒绝环回、链路本地（含云元数据 169.254.169.254）、未指定与组播地址；刻意不拦 RFC1918 私网以支持内网自建服务和 SMTP 中继；设置 `ARTEX_NOTIFY_ALLOW_LOCAL=1` 可放行本机目标（测试与本地中继依赖）。守卫在拨号时生效，可覆盖 DNS 重绑定与同主机重定向；客户端不复用渗透目标流量的全局代理，超时 15 秒，最多 5 次重定向且禁止跨主机跳转（各平台凭据常嵌在 URL 中）。`doJSON` 将网络错误与 5xx/408/429 归为可重试，其余 4xx 与本地构造/解析失败归为永久失败；响应体最多读取 8KiB 并压成单行 200 字符摘要。错误信息绝不回显完整 URL：`redactRequestTarget` 只保留 `scheme://host/…`，`redactTransportError` 展开 `*url.Error` 只取 Op、host 与底层错误，无法结构化时用 `redactURLsInText` 兜底。

### notify/mask.go

**用途**：实现渠道凭据的掩码回显、更新时配置合并，以及「目标地址变更必须重新表态凭据」的防绕过校验。

**关键类型/函数**：`MaskedPrefix`、`MaskedValue`、`IsMasked`、`MaskConfig`、`ErrDestinationChangedWithoutCredentials`、`PrepareConfigUpdate`、`rejectMaskedInContainers`、`sameConfigValue`、`isBlankConfigValue`、`MergeConfig`。

**依赖与协作**：依赖标准库 `encoding/json`；通过 `Get` 获取渠道声明的 `SecretKeys`/`DestinationKeys`；被 server 的渠道读取、更新接口调用，`MergeConfig` 也被测试与其他配置路径复用。

**备注**：掩码值形如 `__masked__:…末6位`（太短则仅前缀），仅暴露辨识尾部不泄露凭据。`MaskConfig` 对未知渠道返回空 map，避免吐回原始配置；对象型凭据字段（如 headers）整体掩码。`PrepareConfigUpdate` 先拒绝把掩码哨兵嵌在非字符串结构内部（否则会以字面量落库），再比较目的地键；掩码视为未改，地址不变则走普通合并；地址变更时要求对每个凭据键显式给新值或显式空串，缺失或回传掩码均返回 `ErrDestinationChangedWithoutCredentials`，防止只改地址把库中真凭据发往攻击者端点。`MergeConfig` 规则：掩码保留原值、空串删除键、其余覆盖、未提及键保留。`sameConfigValue` 经 JSON 序列化比较并归一化空值，修复「始终留空的可选目的地字段反复被判为地址变更」的回归。

### notify/render.go

**用途**：提供各渠道共用的文本截断、单行化、HTML 安全截断、按整条打包计数与资产展示行工具，是防止平台限长导致消息被拒或内容静默丢失的基础。

**关键类型/函数**：`ellipsis`、`TruncateBytes`、`OneLine`、`TruncateRunes`、`TruncateHTML`、`packItemCount`、`byteSize`、`runeSize`、`assetLine`、`itoa`。

**依赖与协作**：仅标准库（`strings`、`unicode/utf8`）；被 `markdown.go`、`html.go`、`telegram.go`、`feishu.go` 与 `http.go` 的 `snippet` 使用。

**备注**：`TruncateBytes` 按字节预算回退到 rune 起始位，保证 UTF-8 合法（企微 4096 字节硬上限要求）；`TruncateRunes` 按字符计数（Telegram 上限口径），两者不可混用。`TruncateHTML` 在字符截断后还会退掉未闭合的 `<` 残片与被切断的 HTML 实体残片，避免解析器拒收整条，但不做标签配平（Telegram 自动闭合）。`packItemCount` 用渠道对应的 size 口径与 render 实际文本计量，只在预算内放完整条目并至少返回 1，头部/尾部预留量与尾部文本单独扣除；调用方据返回的 kept 只标记真正送达的条目。`assetLine` 超过 limit 个资产后省略并标总数。

### notify/markdown.go

**用途**：钉钉与企业微信共用的 Markdown 消息渲染：生成标题、单条详情或批量汇总正文，对不可信内容做转义与单行化，并按字节预算整条打包汇总条目。

**关键类型/函数**：`maxAssetsShown`、`maxSummaryRunes`、`markdownReservedBytes`、`markdownEscape`、`markdownText`、`markdownTitle`、`markdownBody`、`markdownBatchIntro`、`writeItem`。

**依赖与协作**：依赖 `render.go`、`notify.go`；被 `dingtalk.go`、`wecom.go` 以及飞书、Telegram、邮件、Webhook 的标题生成复用。输出为企业微信/钉钉的 markdown 方言。

**备注**：`markdownEscape` 转义标题、链接、强调、列表、引用、删除线等元字符且先处理反斜杠；`markdownText` = 单行化 + 转义，防止模型输出或被扫描目标的标题注入可点击外链、外链图片与结构伪造。`markdownTitle` 故意不转义，作为各输出端共享的原始标题，各渠道按自身语法转义（markdown、HTML、plain_text、JSON）。`markdownBody` 返回正文与实际写入条数：单条消息即使超长也截断后照发、kept=1；汇总先渲染 `markdownBatchIntro`（时间窗、总数、实际显示数、级别分布），按整条打包后只写入可容纳条目并附平台链接，尾部截断兜底。`writeItem` 按 single 区分完整版（状态变更、类型、资产、摘要、详情回链）与汇总单行版。

### notify/html.go

**用途**：渲染邮件 HTML 正文，使用内联样式与简单结构以兼容 Outlook 及国内企业邮箱，并提供 HTML 文本与属性转义。

**关键类型/函数**：`htmlSeverityColor`、`htmlTitle`、`htmlBody`、`htmlBatchIntro`、`htmlItem`、`htmlEscape`、`htmlEscapeAttr`。

**依赖与协作**：依赖 `markdown.go` 的 `markdownTitle`、`render.go` 与 `notify.go` 的标签；被 `email.go` 的 `buildEmailMessage` 调用（不截断正文，`maxRunes=0`）。

**备注**：级别映射红/橙/黄/蓝/灰强调色，用于左侧色条和汇总分布；汇总带标题（含时间窗）与级别计数，单条显示状态变更、类型、资产、摘要与详情链接，条目内容来自模型与目标响应，全部经 `htmlEscape` 转义（`<`、`>`、`&`），URL 属性额外处理双引号（`htmlEscapeAttr`）防止提前闭合 `href`。文件头说明不用 `<style>` 与 flex/grid 的原因；`htmlBody` 尾部调用 `TruncateHTML` 兜底。

### notify/webhook.go

**用途**：通用 Webhook 渠道，允许用户自定义目标 URL、方法、请求头与 JSON 请求体模板，从而以单实现覆盖 Slack、Mattermost、Discord 或自建接收端等平台。

**关键类型/函数**：`webhookChannel`（`Kind`、`DefaultRatePerMin` 返回 0、`SecretKeys` 为 url/headers、`DestinationKeys` 为 url、`Validate`、`Send`）、`webhookDefaultTemplate`、`webhookTemplateData`、`webhookItem`、`renderWebhookBody`、`parseWebhookTemplate`、`webhookTemplateFuncs`（`json`、`jsons`）、`newWebhookTemplateData`。

**依赖与协作**：依赖 `doJSON`、`notify.go` 标签、`markdownTitle`、`cfgString`/`cfgMap`；模板使用 `text/template`，仅暴露结构体字段与两个序列化函数，不提供任何方法。

**备注**：校验要求 URL 合法（`validateHTTPURL`）、方法限于 GET/POST/PUT/PATCH、模板可解析；GET 不带请求体、不渲染模板。渲染结果必须是合法 JSON，否则永久失败，并以 `json.RawMessage` 原样发出避免二次转义；`content_type` 在 headers 之后应用以显式优先。`json` 函数使含引号或换行的漏洞标题不会破坏 JSON 结构，`jsons` 供嵌套字符串转义。通用 Webhook 不截断正文，整批条目都计为送达。修改 url 必须重新填写 headers，否则原 Authorization 头会被发往新地址。

### notify/email.go

**用途**：SMTP 邮件渠道，支持隐式 TLS（如 465）与明文建连后 STARTTLS 升级，完成认证、信封与 DATA 投递，并按 SMTP 应答码区分可重试与永久失败；同时组装 RFC 5322 的 HTML 邮件。

**关键类型/函数**：`emailDialTimeout`、`emailSessionTimeout`、`emailChannel`（`DefaultRatePerMin` 返回 60、`SecretKeys` 为 password、`DestinationKeys` 为 host/port/tls、`Validate`、`Send`）、`emailDial`、`smtpStageError`、`smtpReplyCode`、`buildEmailMessage`。

**依赖与协作**：依赖 `net/smtp`、`crypto/tls`、`mime`、`htmlBody`、`htmlTitle`、`blockInternalDial`、`Permanent`；`emailDial` 复用 HTTP 层拨号守卫，堵住 SMTP 作为 SSRF 缺口的风险。

**备注**：客户端自身无超时，故在拨号器设 10 秒建连超时、在连接上设 45 秒会话 deadline（dispatcher 单 goroutine 串行，卡死会停摆全系统）。`smtp.PlainAuth` 拒绝未加密连接发凭据，代码不绕过而是翻译为明确提示（启用 TLS / 465 / 勾选 TLS）；STARTTLS 强制 TLS12。`smtpStageError` 将 5xx 判永久、4xx（灰名单等）保留可重试，取不到码按可重试。邮件无长度硬限，正文 HTML 全量发送，整批计为送达；正文与标题均安全组装，主题用 RFC 2047 编码，正文 base64 并按 76 字符折行，避免超长行与点号转义问题。

### notify/dingtalk.go

**用途**：钉钉自定义机器人渠道，支持加签安全设置，单条带详情链接时发送 ActionCard，否则或批量时发送 markdown；对 HTTP 200 中的业务 errcode 做判定。

**关键类型/函数**：`dingTalkChannel`（`DefaultRatePerMin` 20、`SecretKeys` 为 webhook/secret、`DestinationKeys` 为 webhook、`Validate`、`Send`）、`dingTalkSignedURL`、`validateHTTPURL`。

**依赖与协作**：依赖 `doJSON`、`markdownTitle`/`markdownBody`、`redactRequestTarget`、`isBlockedDialIP`；`validateHTTPURL` 也被飞书、企微、Telegram、Webhook 复用。钉钉单机器人每分钟约 20 条且超发可能静默丢弃（仍返 200），需客户端限流。

**备注**：加签规则为待签串 `timestamp + "\n" + secret`、HMAC-SHA256 密钥为 secret、base64 后 URL 编码，毫秒时间戳；secret 为空不加签。正文限长保护 20000 字节，kept 为实际写入条数。errcode 非 0（如 301000 签名错、310000 关键词不匹配）判为永久失败；errcode 为 0 才返回 kept。`validateHTTPURL` 只允许 http/https、要求主机名、对字面 IP 做内网判断并脱敏解析错误，保存配置时即提示问题。

### notify/feishu.go

**用途**：飞书（含 Lark）自定义机器人渠道，使用交互式卡片并按级别配色，支持飞书加签。

**关键类型/函数**：`feishuChannel`（`DefaultRatePerMin` 100、`SecretKeys` 为 webhook/secret、`DestinationKeys` 为 webhook、`Validate`、`Send`）、`feishuSign`、`feishuSeverityTemplate`、`feishuMaxCardBytes`、`feishuCard`、`feishuMarkdownDiv`、`feishuButton`、`feishuItemLines`、`feishuBatchLine`。

**依赖与协作**：依赖 `doJSON`、`markdownText`/`markdownTitle`、`packItemCount`、`markdownBatchIntro`、`validateHTTPURL`；卡片正文为 `lark_md`，与 markdown 同族，同样会解析链接和强调。

**备注**：加签算法与钉钉相反：`stringToSign = timestamp + "\n" + secret` 作为 HMAC 密钥、消息为空，timestamp 为秒；写错会报 19021。签名参数 `timestamp`/`sign` 与消息同层，仅配置 secret 时出现。卡片上限按保守的 24000 字节估算，汇总按整条打包并返回 kept；头部模板按级别映射 red/orange/yellow/blue/grey（未知用灰以免与低危混淆）。业务错误藏在 HTTP 200 中，同时兼容 `code/msg` 与 `StatusCode/StatusMessage` 两套字段，非 0 判永久失败。条目字段过 `markdownText` 转义防止注入外链。

### notify/telegram.go

**用途**：Telegram Bot API 渠道，采用 HTML 解析模式渲染并转义内容，按字符预算打包汇总消息。

**关键类型/函数**：`telegramTextLimit`（4096）、`telegramChannel`（`DefaultRatePerMin` 20、`SecretKeys` 为 bot_token、`DestinationKeys` 为 base_url、`Validate`、`Send`）、`telegramEndpoint`、`telegramHTML`、`telegramReservedRunes`、`telegramBatchLine`、`telegramBatchTitle`、`telegramEscape`、`telegramEscapeAttr`。

**依赖与协作**：依赖 `doJSON`、`packItemCount`/`runeSize`/`TruncateHTML`、`markdownTitle`、`validateHTTPURL`；`base_url` 留空使用 `https://api.telegram.org`，非空用于自建反代。

**备注**：鉴权在 URL 路径 `/bot<token>/sendMessage`，无加签；选 HTML 而非 MarkdownV2 因只需转义 `& < >` 三个字符。上限按字符数计，故打包用 `runeSize`、截断用 `TruncateHTML`（不切标签与实体），并用 `telegramEscapeAttr` 保护 `href`。响应以 `ok` 判定，`error_code=429` 归为可重试限流，其余业务错误（参数、token、被封、chat 不存在）为永久失败。`telegramEndpoint` 拼接失败时不透传含 token 的原始解析错误，只回显 host。汇总标题注明总条数、实际显示与剩余条数及时间窗。

### notify/wecom.go

**用途**：企业微信群机器人渠道，投递 markdown 消息，在 4096 字节硬上限内截断并返回实际送达条数。

**关键类型/函数**：`weComMarkdownLimit`（4096）、`weComChannel`（`DefaultRatePerMin` 20、`SecretKeys`/`DestinationKeys` 均为 webhook、`Validate`、`Send`）。

**依赖与协作**：依赖 `markdownBody`、`doJSON`、`validateHTTPURL`；本文件是六个渠道中最紧凑的实现，逻辑主要复用 Markdown 渲染与通用传输层。

**备注**：企微仅通过 URL 上的 key 鉴权、不支持加签，故整条 webhook 地址即全部凭据；超长会被整条拒绝而非截断，所以必须在客户端按字节截断（`markdownBody` 传 4096 与 byteSize，中文每字 3 字节约仅千余字）。响应 `errcode=45009`（接口超限）归为可重试，提示应调低渠道限流；`93000`（key 无效）等其余错误为永久失败。

### notify/filter.go

**用途**：定义渠道过滤条件的 JSONB 契约并实现宽容解析、写时校验与事件匹配。

**关键类型/函数**：`Filter`（MinSeverity、TaskIDs、AssetIDs、VulnClassInclude、VulnClassExclude、OnStatusChange）、`ParseFilter`、`ValidMinSeverity`、`Filter.Validate`、`Match`、`intersectsInt`、`containsAnyFold`。

**依赖与协作**：依赖 `notify.go` 的 `AtLeast`/`severityRank` 与 `event.go` 的 `Snapshot`；server 在投递前对每个渠道配置的过滤器调用 `Match`，保存配置时调用 `Validate`。

**备注**：`ParseFilter` 与 `Match` 永不返回错误，畸形配置退化为零值（不过滤 = 全命中），遵循「宁可多推不可漏推」——静默漏掉高危比多推一条严重得多。判定顺序：状态变更事件仅显式开启 `on_status_change` 的渠道接收 → 级别门槛 → 任务/资产范围（非空才限制，交集命中）→ 漏洞类型关键词（大小写不敏感子串，排除优先于包含）。`Validate` 仅在写入路径拦截无效 `min_severity`（如拼写错误会导致门槛静默失效），读取路径保持宽容以兼容历史数据。

### notify/event.go

**用途**：定义通知领域载荷契约：持久化的漏洞快照、待渲染条目与一次发送的消息容器。

**关键类型/函数**：`Snapshot`（Kind、FindingID、TaskID、VulnClass、Name、Severity、Summary、AssetIDs、FromStatus、ToStatus）、`Item`（含 Assets 展示名、DetailURL、状态变更字段）、`Item.IsStatusChange`、`Item.Title`、`Message`（Items、Batch、WindowMinutes、HomeURL）。

**依赖与协作**：无外部依赖；由 db 层在漏洞事务中序列化写入 `notification_events.snapshot`，server 投递引擎反序列化后做过滤与渲染，各渠道适配器消费 `Message`/`Item`。

**备注**：载荷刻意冗余存储事发当时的漏洞字段，渲染时不回查数据库：漏洞事后改名、改级或改状态不应改写已推送内容，同时避免 fan-out 阶段联表。`Assets` 由 server 解析为域名/IP 等展示名，本包不碰数据库。`Title` 优先人工名、回退漏洞类型、再回退占位符，不输出空标题。`WindowMinutes` 显式传入而不在渲染时取当前时间，保持渲染确定性便于测试。`Batch=true` 表示汇总推送。

### sidequestion/capture.go

**用途**：在 norma 主 Agent 的实际模型调用边界捕获不可变上下文快照，并提供快照发布、`Finish` 终态补齐与按具体 Provider 绑定的模型身份记录；不拥有 agent 会话或工具执行器。

**关键类型/函数**：`Parent`（ConversationID/TaskID/ExplorationID/IntentID 及 `Key`）、`Model`（仅配置身份：ProfileID、Name、Format、Model、Identity、Streaming、WindowTokens，不含凭据/代理）、`Snapshot`（Parent、RunID、Version、CapturedAt、Model、Request）、`CloneRequest`、`WithPublisher`、`Capture`、`Attach`、`Finish`、`boundProvider`、`Bind`。

**依赖与协作**：依赖 `norma/harness` 的 `QueryDeps` 与 `norma/llm`。`Attach` 替换 `QueryDeps.CallModel/CallModelSync` 标记主循环请求并挂载捕获器；`Bind` 应包在具体 Provider 外层、路由池内层，从而记录实际选中的模型成员。发布者由 server 注入，落库到 `side_question_sessions`。

**备注**：`Parent.Key` 生成 `conv-<id>`、`task-<id>-exp-<id>-worker-i<intent>` 或 `task-<id>-exp-<id>-main`，Worker 不用可复用执行槽位命名。捕获仅在标记的调用上触发，压缩/摘要等辅助请求不会覆盖快照；请求开始、完整回复（收到 `SEMessageStop` 且无错误、未取消）与运行终态发布快照，半段流不发布；流中保存时用 `CloneRequest` 深拷贝避免共享底层内存，失败只影响可观测性不打断主流程。`Finish` 用 `llm.MessagesForAPI` 补齐后到的工具结果并保留 norma 首条 system-reminder 前缀。`Model` 只存非敏感身份信息。

### sidequestion/context.go

**用途**：旁路请求的上下文准备与一次溢出恢复：加载并分页回放历史、超出近期额度时折叠为滚动摘要、预算不足时仅压缩快照副本（按工具调用/结果成组），记录准备阶段并累计摘要与回答用量。

**关键类型/函数**：`Memory`（History、Through、SnapshotKey、SnapshotSummary、TailStart）、`ContextInfo`、`Replay`（Load/Save 回调）、`ContextOptions`、`contextBuilder`（progress、save、summarize、foldHistory、loadHistory、compactSnapshot、prepare）、`messageGroups`、`snapshotSummaryMessages`、`isContextOverflow`、`SideQuestionService.Respond`。

**依赖与协作**：依赖 `request.go` 的预算估算与组装、`service.go` 的 `Answer`；`Replay` 由 server 实现，读写会话 `memory` 并在清理/取消竞态下按世代拒绝迟到写入。摘要调用走同一 Provider 的 `Complete`，不提供工具、禁思考，并计入服务端并发、120 秒超时与用量。

**备注**：历史按 ordinal 游标分页加载、最多保留 20 组原文（`MaxRecentExchanges`），原文 token 额度不超过输入预算的 1/4 且不超过 16K；超额部分 `foldHistory` 更新滚动摘要并推进 `Through`，历史消息带上下文时间。`summarize` 按实际剩余窗口 UTF-8 安全分块（块上限 32000 字节与窗口余量取小），每次调用输出上限 2048、结果需落在 2200 token 估算内，空摘要/截断/工具调用/超预算均拒绝；单次旁路最多 12 次摘要调用，超限明确失败。`compactSnapshot` 从最近分组向前保留至多 8K 预算，截断点不拆工具对，超大单组整体摘要；若全部保留仍发生溢出则强制至少摘要首组；相同快照哈希与截断点复用缓存摘要，新快照不复用。`prepare` 超预算时继续折半折叠历史，静态部分仍超（保留 2400 余量）返回 `ErrContextBudget`。`Respond` 特殊处理 `force` 减半预算，最多重试一次，且要求估算确实下降，否则停止恢复；仅首次溢出且尚未输出文本/工具调用时触发。

### sidequestion/request.go

**用途**：定义旁路交换记录、提示指令常量、预算估算与请求组装，是 `context.go` 与 server 持久化共用的数据契约。

**关键类型/函数**：`Exchange`（ID、ClientID、Question、Answer、Status、Error、Model、SnapshotAt、Ordinal、Context 等及 `Running`）、`instruction`、`DefaultOutputTokens`（8192）、`MaxRecentExchanges`（20）、`ErrContextBudget`、`EstimateInputTokens`、`outputBudget`、`inputBudget`、`exchangeMessages`、`assemble`、`BuildRequest`。

**依赖与协作**：依赖 `norma/compaction` 的估算与 `norma/llm`；`EstimateInputTokens` 与 `assemble` 被 `context.go` 的复杂路径复用，`BuildRequest` 是简单的历史回放构建入口（最多 20 组成功问答，超预算逐条丢弃旧问答）。

**备注**：估算遵循 norma 按内容块字节、带 4/3 安全余量，再计系统提示、工具 schema（JSON 序列化后）与每条消息封装开销；`instruction` 明确旁路无工具执行能力、主任务指令仅作背景、不足时说明。输出预算默认 8192、上限 32768，且不超过主配置 `req.MaxTokens`。输入预算 = 窗口（未知用 200K）− 输出 − 安全余量（窗口 5%，128 至 8192）。`exchangeMessages` 给历史问题附加依据的上下文时间，助手回答作为历史回答角色参与回放。

### sidequestion/service.go

**用途**：提供最小化的旁路完成服务：只持有 `llm.Provider`，无 harness、工具执行器、transcript 写入器与故障转移链，完成一次流式或非流式回答并汇总文本、用量与是否出现工具调用。

**关键类型/函数**：`SideQuestionService`（Provider）、`Answer`（Text、Usage、ToolUse）、`Answer` 方法。

**依赖与协作**：依赖 `norma/llm`；由 server 注入具体 Provider（经 `Bind` 记录身份，可选择是否被 `llmrec` 计入用量）。`Respond` 在 `context.go` 中围绕本方法做准备与溢出恢复。

**备注**：流式遍历事件累积 `SETextDelta`、标记 `SEToolUseStart`、在 `SEMessageStart`/`SEMessageDelta` 折叠用量，必须收到 `SEMessageStop` 才算完成，否则返回「模型响应中断」；每次事件回调 `update` 以便 SSE 推送累计内容，并在每轮检查上下文取消。非流式直接取 `Complete` 的文本与 `ToolUses()`。空文本时：若仅有工具调用，返回固定中文提示「当前旁路提问不能执行工具操作…」（保留工具定义仅为兼容结构化上下文，工具调用无执行路径）；否则报「模型没有返回回答」。返回前统一以 `ctx.Err()` 覆盖错误。

### selfupdate/selfupdate.go

**用途**：自更新包的公共定义与路径策略：说明三次启动的升级流程，解析所有升级文件路径，读写升级标记，比较版本号并识别开发构建，以及检测容器环境。

**关键类型/函数**：`ExitRestart`（75）、`maxAttempts`（3）、`Paths`（Dir、Current、New、Sum、Old、Marker）、`ResolvePaths`、`marker`（From、To、Attempts、StagedAt）、`readMarker`、`writeMarker`、`cleanStaged`、`CompareVersions`、`parseVersion`、`InDocker`。

**依赖与协作**：仅标准和标准库；被 `bootstrap.go`、`stage.go` 与 server 的更新接口使用。启动脚本（`start.sh`/`start.bat`）只负责按退出码决定是否重启，易错逻辑全在 Go 内。

**备注**：退出码 75（`EX_TEMPFAIL`）表示「请守护进程重新拉起」而不计入崩溃退避；0 为正常停止，其余视作崩溃。路径全部挂在可执行文件所在目录而非 CWD，Windows 上 `.new`/`.old` 保留 `.exe` 后缀（先拆后缀再拼接）。`parseVersion` 只接受 `v?X.Y.Z` 纯三段式，`dev`、`git describe` 产出的带后缀版本被判不可比较，调用方据此禁用一键更新以免开发构建被正式版覆盖。`maxAttempts` 为换装后允许的启动尝试次数，超过则回滚。`InDocker` 通过 `/.dockerenv` 或 `/proc/1/cgroup` 识别容器，提示换装写容器层、重建后回退镜像版本是预期行为。

### selfupdate/bootstrap.go

**用途**：在所有监听端口与数据库操作之前运行的自举入口，处理三种局面：存在暂存件时校验并换装；只剩标记时累计尝试并在超限后回滚；都没有则正常启动。同时提供稳定确认与手动回滚。

**关键类型/函数**：`smokeEnv`、`Action`（`Continue`/`Restart`）、`State`（Pending、RolledBack、FailedStage、Detail）、`Bootstrap`、`applyStaged`、`confirmOrRollback`、`Settle`/`settle`、`SettleDelay`（30 秒）、`verifyStaged`、`smokeTest`、`swap`、`rollback`、`Rollback`、`HasBackup`、`fileSHA256`、`orUnknown`。

**依赖与协作**：依赖 `stage.go` 写入的暂存件与校验和、`selfupdate.go` 的路径与标记；被 `main` 最开头调用，`Settle` 在 HTTP 就绪后延迟调用；`/api/update/rollback` 对应 `Rollback`，前端据 `HasBackup` 显示按钮。

**备注**：`verifyStaged` 先比对 `artex.new.sha256`，再以 `-h` 冒烟（30 秒超时，带 `ARTEX_SELFUPDATE_SMOKE=1` 让子进程跳过自举），失败则清理暂存与标记并继续运行旧版。`swap` 先删旧备份（Windows rename 不覆盖），把当前改名为 `.old` 再把 `.new` 更名为当前，失败则还原旧文件。换装成功后保留标记并要求重启；新版每次启动在 `confirmOrRollback` 将 `Attempts` 加一，超过 3 次说明新版本起不来，`rollback` 把新版本改名为 `.failed` 留证并恢复 `.old`，再以退出码 75 重启；回滚本身失败则清标记按现状启动避免无限重启。`Rollback` 先冒烟验证旧备份可执行，再与当前版本互换（保留可再滚回），并清标记。`settle` 只在标记存在时删除它并记录日志。危险操作仅覆盖可执行文件这一处，由冒烟与 SHA256 两道校验把关。

### selfupdate/stage.go

**用途**：在旧版本运行期间完成更新包的下载、完整性校验、解压冒烟与暂存：按当前平台选取 Release 资产，读取并解析 `SHA256SUMS`，下载 zip 并边下边算摘要，解压出二进制冒烟后暂存为 `artex.new` 及校验文件，同时记录标记并通过回调推送阶段进度。

**关键类型/函数**：`sumsAsset`（`SHA256SUMS`）、`maxBinarySize`（512MiB）、`Phase`（idle/downloading/verifying/extracting/staged/failed）、`Progress`、`Stage`、`fetchSums`、`parseSums`、`isHexSHA256`、`download`、`get`、`extractBinary`、`checkWritable`、`progressWriter`、`humanSize`、`short`。

**依赖与协作**：依赖 `github.go` 的 `Release`/`Asset`/`AssetName`/`FindAsset`/`setUpdateAuth`/`checkURL`；`Stage` 返回后调用方优雅关闭并以 `ExitRestart` 退出，下一次启动由 `bootstrap.go` 完成换装。

**备注**：走完整 zip 而非裸二进制，因 Release 的校验清单只覆盖 zip（无需改 CI）且内含 skills 预留同步入口。临时文件放在目标目录（同文件系统原子 rename）；下载前 `checkWritable` 探测写权限，避免下载完才失败。`parseSums` 只收录首字段为 64 位十六进制的两字段行并去掉 `*` 前缀，防止说明文字被当作合法摘要。`download` 校验内容长度与摘要，失败清理临时文件；`extractBinary` 按基名匹配 `artex`/`artex.exe`，限制解压体积并拒绝空文件。暂存件单独计算 SHA256 写入 `.sha256` 供下次启动再次校验；写标记失败仅警告、不中断升级。

### selfupdate/github.go

**用途**：定义发布源与 GitHub 访问策略：固定仓库常量、只允许 HTTPS 与白名单域名的客户端、重定向约束、私有仓库令牌注入、Release 拉取与资产命名查找。

**关键类型/函数**：`Repo`（`Hinln/ARTEX`）、`GitHubTokenEnv`（`ARTEX_UPDATE_GITHUB_TOKEN`）、`latestURL`、`allowedHosts`、`Release`、`Asset`（`downloadURL`）、`setUpdateAuth`、`NewClient`、`checkURL`、`FetchLatest`、`AssetName`、`Release.FindAsset`。

**依赖与协作**：仅标准库；被 `stage.go` 与 server 的「检查更新」接口使用。`proxy` 参数来自全局代理配置，为空直连。

**备注**：仓库写死而非可配，避免更新源成为远程代码执行通道；令牌只由后端环境变量读取，`setUpdateAuth` 仅在 `https`、`api.github.com` 默认端口、无 userinfo 且路径以 `/repos/Hinln/ARTEX/releases/` 开头时附带 `Bearer`，并先删除可能已存在的 Authorization。私有仓库资产优先使用 `APIURL`（经 Release Asset API 认证下载），重定向到对象存储时使用签名 URL，`CheckRedirect` 每次重新调用 `setUpdateAuth` 而不会转发令牌。`NewClient` 强制 TLS 校验（不复用默认 Transport）、设 15 秒握手超时与 30 分钟总超时，`CheckRedirect` 校验每一跳域名与 https 并限制最多 10 次；`checkURL` 域名白名单含 `api.github.com`、`github.com`、`objects.githubusercontent.com`、`release-assets.githubusercontent.com`、`raw.githubusercontent.com`。`FetchLatest` 区分 401/403/429/404 给出中文诊断提示，`AssetName` 生成 `artex-<无v版本>-<os>-<arch>.zip` 与构建脚本一致。

## 测试文件与文档一览

| 文件 | 用途 |
| --- | --- |
| llmpool/pool_test.go | 覆盖池的核心行为：402 无额度触发切换、硬/软失败熔断时机与恢复、退避阶梯增长、已输出后不切换、取消不切换、按状态分类、窗口不足跳过、全部熔断仍探测链首、链耗尽错误、同 Rank 轮转与链首固定、单成员直通、空链返回 nil、过期窗口关闭。 |
| llmpool/health_policy_test.go | 验证 `SetPolicy` 覆盖软熔断阈值与固定冷却时长、负数关闭瞬时熔断、零值保持内置默认。 |
| llmrec/llmrec_test.go | 验证显式任务 ID 优先、会话解析回退到探索 ID、`Complete` 原子应答透传，以及消费者取消时用量只记录一次且归属正确。 |
| llmrec/capture_test.go | 验证 `CaptureFrom` 对 nil/缺失与 nil 接收者的容忍、单次尝试原样保留字节、重试多次以标题行拼接、未发生 HTTP 时为空。 |
| mcphttp/client_sse_test.go | 用本地假 SSE 服务验证旧版传输的端点发现、初始化握手、响应经事件流匹配以及工具调用返回文本。 |
| notify/channels_test.go | 覆盖六渠道构造与行为：钉钉 ActionCard/回退 markdown/业务错误永久化、企微 CJK 字节截断与限流分类、飞书卡片结构与加签、Telegram HTML 转义与错误分类、Webhook 默认/自定义模板与非法 JSON 拒绝、Webhook 配置预校验、邮件消息格式与结构注入转义、各渠道缺失字段报错、SMTP 应答分级、注册表覆盖全部 kind、`PermanentError` 解包。 |
| notify/email_test.go | 以本地假 SMTP 服务器验证完整投递、无认证投递、4xx/5xx 应答分级、明文连接拒发凭据、缺失字段校验、配置类型容错，并包含过滤写入校验用例。 |
| notify/filter_test.go | 验证畸形/缺字段过滤配置退化为匹配全部、级别门槛、任务与资产范围、类型包含/排除关键词、状态变更需显式开启。 |
| notify/http_test.go | 验证 `doJSON` 对 2xx/4xx/408/429/5xx/网络错误的可重试与永久分类、错误包含响应摘要、摘要单行化限长、超长响应被限读。 |
| notify/mask_test.go | 验证掩码只露尾部、短凭据无提示、仅掩码凭据键且不改输入、未知渠道返回空、合并的三条规则、目的地变更守卫阻断「换地址留凭据」与容器内嵌掩码、合法编辑与端口类型容错、空目的地反复保存不误报、每种渠道都声明凭据键和目的地键。 |
| notify/pack_test.go | 验证 Markdown 按整条打包与 kept 计数、超限时至少保留一条、单条返回 1、Telegram 按字符口径打包、飞书卡片 kept、Webhook/邮件全部条目计为送达、不可信内容转义、反斜杠优先转义、Telegram 标题不含 Markdown 反斜杠。 |
| notify/redact_test.go | 不变量测试：任何渠道错误文本（含永久失败路径）不得泄露凭据、地址脱敏只留 scheme 与 host、传输错误剥 URL、文本兜底脱敏、跨主机重定向拒绝、同主机重定向允许。 |
| notify/render_test.go | 验证 UTF-8 字节截断在多种中英混排切点合法、零值不限长、省略号预算、按字符截断、单行化折叠空白、HTML 截断不切标签与实体、资产行省略、级别/状态标签文案。 |
| notify/sign_test.go | 以 OpenSSL 独立算出的基准值对照钉钉与飞书签名、证明两家算法不同、无 secret 不改 URL，以及 `validateHTTPURL` 的协议/主机/内网校验。 |
| notify/ssrf_test.go | 验证默认拒绝环回与启用 `ARTEX_NOTIFY_ALLOW_LOCAL` 后放行（HTTP 拨号与 SMTP 两条路径）、阻断 IP 集合判定、保存时拒绝字面私密目标、URL 错误不泄露凭据；含 `TestMain` 管理环境变量。 |
| notify/webhook_template_test.go | 锁定 Webhook 模板能力边界：上下文无导出方法、FuncMap 仅最小集合、无法访问模板外数据、渲染失败为永久错误、输出只能是 JSON。 |
| sidequestion/context_test.go | 验证 20 组回放边界与重启、预算按内容而非 JSON 字符估算、长回复与快照压缩有界、仅一次溢出恢复且失败也计用量、摘要失败/取消不推进游标、摘要调用上限与静态预算、小窗口下二十条长回复、无缩减时不重复回答。 |
| sidequestion/sidequestion_test.go | 验证检查点深拷贝与发布边界（请求开始/完整回复/终态，排除半段流与摘要）、实际选中池成员身份、请求压缩与工具配对及预算、服务无工具与失败时用量、主旁路并行与双向取消隔离。 |
| sidequestion/README.md | `/btw` 使用入口与实现边界（不改 norma、不接工具执行）、流程图、快照发布时机、并发与超时约束、持久化/恢复/归档策略、HTTP 契约与 SSE 规则、参考实现链接。 |
| sidequestion/CONTEXT_BUDGET.md | 上下文预算修复说明：Grok CLI 与 OpenCode 参考核对、输出/输入预算与安全余量、历史回放与滚动摘要、快照副本压缩规则、摘要分块与调用上限、一次溢出恢复、持久化字段与界面阶段、验证记录与命令。 |
| sidequestion/VALIDATION.md | 2026-09-10 验证记录：工程检查表与测试用例映射、可复现命令、既有回归失败说明、浏览器操作检查、真实模型流式/非流式对话结果与用量限制、Qwen 审查结论与范围说明。 |
| sidequestion/validation-2026-09-10.json | 上述验证的原始过程数据：环境备注、模型可用性探测、流式断言与旁路问题/回答快照、非流式结果、Qwen 审查原文；文件声明不含 API 凭据。 |
| selfupdate/github_test.go | 验证私有 Release 的元数据、校验清单与下载流程、令牌只发送到 Release API 不随重定向外泄、公开 Release 无令牌下载、401/403/404/429 等认证与限流错误提示。 |
| selfupdate/selfupdate_test.go | 验证版本比较与开发构建不可比较、路径命名（含扩展名）、暂存件篡改与不可执行拒绝、换装成功与失败保留当前版本、旧备份覆盖、连续失败计数后回滚、手动回滚可逆、SHA256SUMS 解析、zip 内嵌二进制提取与缺失处理、非 GitHub 地址拒绝、资产名与构建脚本一致、`Settle` 清标记与无标记空操作。 |
