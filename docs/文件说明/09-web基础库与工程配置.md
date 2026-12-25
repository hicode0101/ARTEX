# web 基础库、状态与工程配置文件说明

本文档覆盖 `web/` 下除 `src/app/**`、`src/components/**` 与 `src/app/globals.css` 之外的全部文件：`src/lib/**`、`src/hooks/**`、`src/stores/**`、`src/styles/**`、`src/config/**`、`src/navigation/**`、`src/scripts/**`、`src/proxy*.ts`、`web/` 根工程配置文件，以及 `web/media/`、`web/public/` 静态资源。所有行数均由 PowerShell 脚本统计（`package-lock.json` 为 11121 行），内容均来自逐个文件实际阅读。

---

## 目录职责概述

| 目录/文件 | 角色 |
| --- | --- |
| `src/lib/api.ts` | 唯一后端 HTTP 客户端：`fetch("/api"+path)` 封装、401 跳登录、错误规范化、SSE 地址构造、全量业务接口 `api.*`（扁平对象，按注释分域）、Mock 短路入口 |
| `src/lib/types.ts` | 全站领域类型总表（1600 余行）：任务/资产/发现/探索图/活动/流量/审批/LLM/Agent 等，与 Go 后端 JSON 字段一一对应 |
| `src/lib/mock/*` | 纯前端 Mock 数据集（`data.ts`）、路由处理器（`handler.ts`）、开关（`enabled.ts`），用于无后端演示 |
| `src/lib/preferences/*` + `src/styles/presets/*` + `src/stores/preferences/*` + `src/scripts/theme-boot.tsx` | 主题/字体/布局偏好：配置表 → Cookie 持久化 → 首屏内联脚本防闪烁 → Zustand 运行时状态 → CSS 变量预设 |
| `src/lib/fonts/registry.ts` | 字体注册表（本地 Geist 字体离线回退方案），输出 CSS 变量与可选字体列表 |
| `src/lib/{status,auth,utils,company-scope,chat-mentions,chat-send-mode,side-questions,sort-preference,task-assets,activity-merge}.ts` | 领域无关的基础工具：状态色语义、Token 读写、样式合并、企业资产范围解析校验、@ 提及语法、发送键位偏好、旁路提问 API、排序偏好、资产标签、活动合并 |
| `src/hooks/*` | React Hooks：当前用户、断点判断（`useIsMobile` / `useIsLg`）、旁路提问（`useSideQuestions`，含轮询 + SSE） |
| `src/navigation/sidebar/sidebar-items.ts` | 侧边栏导航树（功能/系统两个分组、21 个入口） |
| `src/scripts/*` | 构建/启动期脚本：`theme-boot.tsx`（`<head>` 内联防闪烁脚本）、`generate-theme-presets.ts`（扫描 CSS 预设生成 `theme.ts` 选项） |
| `src/styles/flag-icons/flags.css` | 265 个国家的内联 SVG 国旗背景类（`flag:XX`） |
| `src/config/app-config.ts` | 应用名、版本（读 `package.json`）、版权与 meta 信息 |
| `src/proxy.ts` | Next.js 16 请求代理（原 middleware）：基于 `artex_token` Cookie 的登录守卫与已登录重定向；`proxy.disabled.ts` 为模板占位 |
| `web/` 根配置 | Next 构建（开发反代/静态导出/Mock 三态）、TypeScript、Biome、PostCSS/Tailwind v4、shadcn、Husky pre-commit、lint-staged |

### Mock 模式如何启用

- 开关定义在 `src/lib/mock/enabled.ts`：`export const MOCK = process.env.NEXT_PUBLIC_MOCK === "1"`（`NEXT_PUBLIC_` 前缀才会被打包进浏览器端）。
- 设置 `NEXT_PUBLIC_MOCK=1` 后同时影响四处：
  1. `api.ts` 的 `http()` 在发请求前直接调用 `mockHandle()`，不触网；`sseUrl()` 仍会拼接 token（Mock 下 SSE 页面基本不依赖推送）；`report()`、`chatUpload()`、`workspaceUpload/Download()`、`interceptGetToolConfig/SetToolConfig` 等直接 `fetch` 的方法内部也各自判断 `MOCK` 返回假数据。
  2. `auth.ts`：`getToken()` 在无 token 时返回 `"mock-demo"`，路由守卫放行；`proxy.ts` 顶部 `NEXT_PUBLIC_MOCK === "1"` 时直接 `NextResponse.next()`。
  3. `next.config.mjs`：Mock 分支不配置 `/api` 反代并关闭图片优化（Vercel Demo 用）。
  4. 页面层局部判断：如 `system/logs`、`tasks/detail/sessions-tab` 读取 `MOCK` 来决定是否提示"演示模式"。
- 生产/开发均为真实后端：开发时由 `next.config.mjs` 的 `rewrites()` 把 `/api/:path*` 反代到 `AUTOPENTEST_API ?? http://localhost:8787`；静态导出（`NEXT_EXPORT=1`）时由 Go 后端同源托管静态文件并提供 `/api`。
- 注意 Mock 只在浏览器运行：`api.ts` 的 `http` 是客户端调用路径；服务端组件不经过它。

---

## 文件清单速查

| 文件 | 行数 | 一句话用途 |
| --- | ---: | --- |
| `src/lib/activity-merge.ts` | 10 | 按 `seq` 合并并排序活动流，去重防止历史与实时回放重复计入 token |
| `src/lib/activity-merge.test.mjs` | 54 | `node:test` 单测：重叠分页、乱序、重复结果不重复计数、不可变性 |
| `src/lib/api.ts` | 1316 | 后端 HTTP 客户端、SSE 地址构造与全部 `api.*` 业务接口定义 |
| `src/lib/auth.ts` | 46 | `artex_token` 的 localStorage + Cookie 读写，解析 JWT payload 展示当前用户 |
| `src/lib/chat-mentions.ts` | 62 | 对话 @ 提及语法：触发检测、分类关键词搜索、token 生成与解析 |
| `src/lib/chat-mentions.test.mjs` | 31 | `node:test` 单测：中文/邮箱触发边界、分类搜索、token 往返 |
| `src/lib/chat-send-mode.ts` | 65 | 发送键位偏好（Enter / Ctrl+Enter）的 localStorage 订阅与按键判定 |
| `src/lib/company-scope.ts` | 204 | 企业资产范围（domain/ip/cidr/icp/keyword）文本解析、分类、校验与归一化 |
| `src/lib/cookie.client.ts` | 24 | 浏览器端 Cookie 读写删工具 |
| `src/lib/local-storage.client.ts` | 19 | 带异常兜底的 localStorage 读写 |
| `src/lib/side-questions.ts` | 64 | 旁路提问（`/btw`）类型定义与 `sideAPI`（历史/提问/清空/取消）以及命令判定 |
| `src/lib/sort-preference.ts` | 47 | `useStoredSortPreference`：表格排序偏好的 localStorage 持久化 Hook |
| `src/lib/status.ts` | 128 | 状态 → 中文标签 + 色调映射（意图/任务/严重度/发现/引擎/目标/审计/节点/投递） |
| `src/lib/task-assets.ts` | 29 | 新资产类型与任务资产来源的中文标签映射 |
| `src/lib/types.ts` | 1612 | 全站领域 TypeScript 类型定义 |
| `src/lib/utils.ts` | 111 | `cn()`、Radix 弹层误关判定、剪贴板降级复制、姓名缩写、货币格式化 |
| `src/lib/fonts/registry.ts` | 57 | 字体注册表（离线用 Geist 本地字体占位），导出 `fontRegistry/fontVars/fontOptions` |
| `src/lib/mock/data.ts` | 4223 | Mock 静态数据集：任务、企业、资产、漏洞、探索图、活动、流量、Agent、LLM、拦截等 |
| `src/lib/mock/enabled.ts` | 3 | `MOCK` 常量（`NEXT_PUBLIC_MOCK === "1"`） |
| `src/lib/mock/handler.ts` | 2493 | Mock 路由：按 `(method, path)` 返回内存态演示数据，未命中返回安全默认值 |
| `src/lib/preferences/layout-utils.ts` | 24 | 把布局偏好写到 `<html>` 的 `data-*` 属性 |
| `src/lib/preferences/layout.ts` | 32 | 侧边栏变体/折叠方式/内容宽度/导航栏样式的选项与类型 |
| `src/lib/preferences/preferences-config.ts` | 90 | 偏好键、默认值、持久化方式（Cookie/localStorage）配置表 |
| `src/lib/preferences/preferences-storage.ts` | 27 | `persistPreference`：按配置表写入 Cookie 或 localStorage |
| `src/lib/preferences/theme-utils.ts` | 42 | 主题模式解析、DOM 应用与系统主题订阅 |
| `src/lib/preferences/theme.ts` | 52 | 主题模式选项与 `THEME_PRESET_OPTIONS`（由脚本生成的区块） |
| `src/hooks/use-current-user.ts` | 18 | 客户端读取当前用户，SSR 首帧回退 `ARTEX` 占位 |
| `src/hooks/use-lg.ts` | 19 | `useIsLg()`：≥1024px 判断 |
| `src/hooks/use-mobile.ts` | 19 | `useIsMobile()`：<768px 判断 |
| `src/hooks/use-side-questions.ts` | 250 | 旁路提问完整状态机：加载分页、轮询、SSE、提交/重试/清空/中止 |
| `src/stores/preferences/preferences-provider.tsx` | 120 | `PreferencesStoreProvider` / `usePreferencesStore`：Zustand 上下文、DOM 读取、主题订阅 |
| `src/stores/preferences/preferences-store.ts` | 49 | vanilla Zustand store 工厂与 `PreferencesState` 定义 |
| `src/styles/flag-icons/flags.css` | 1068 | `flag:XX` 类 → 内联 SVG 国旗（265 个地区） |
| `src/styles/presets/brutalist.css` | 89 | 主题预设 Brutalist：亮/暗两套 OKLCH 变量与硬阴影 |
| `src/styles/presets/soft-pop.css` | 89 | 主题预设 Soft Pop：圆角 1rem、紫青橙配色 |
| `src/styles/presets/tangerine.css` | 89 | 主题预设 Tangerine：橙色主色、浅灰背景 |
| `src/config/app-config.ts` | 13 | 应用名称 `ARTEX`、版本、版权年份、meta 标题与描述 |
| `src/navigation/sidebar/sidebar-items.ts` | 98 | 侧边栏导航配置（分组、标题、路由、图标） |
| `src/scripts/generate-theme-presets.ts` | 131 | ts-node 脚本：扫描 presets CSS 与 globals.css 生成 `THEME_PRESET_OPTIONS` 并回写 `theme.ts` |
| `src/scripts/theme-boot.tsx` | 113 | 首屏内联脚本：在 hydration 前按持久化偏好设置 `data-*` 与 `.dark`，避免闪烁 |
| `src/proxy.ts` | 30 | Next.js 16 Proxy：Cookie 登录守卫、登录/初始化页重定向、Mock 直通 |
| `src/proxy.disabled.ts` | 25 | 代理模板（未启用）；重命名为 `proxy.ts` 可启用 |
| `package.json` | 82 | 前端工程元数据、脚本、依赖与 lint-staged 配置 |
| `package-lock.json` | 11121 | npm 锁文件（lockfileVersion 3），固定依赖树 |
| `next.config.mjs` | 42 | Next 配置：Turbopack 根、React Compiler、静态导出 / Mock / 开发反代三态 |
| `tsconfig.json` | 27 | TypeScript 配置（strict、bundler 解析、`@/*` 路径别名） |
| `tsconfig.scripts.json` | 8 | 供 `ts-node` 运行 `src/scripts` 的 CommonJS 扩展配置 |
| `biome.json` | 130 | Biome 2.5.1 格式化/检查/导入排序规则 |
| `components.json` | 25 | shadcn 配置（radix-nova 风格、Tailwind v4 无 config、lucide 图标） |
| `postcss.config.mjs` | 8 | PostCSS 仅启用 `@tailwindcss/postcss` |
| `.gitignore` | 37 | 忽略 node_modules、.next、out、env、tsbuildinfo 等 |
| `.husky/pre-commit` | 3 | 提交前：重新生成主题预设、暂存 `theme.ts`、运行 lint-staged |
| `LICENSE` | 21 | MIT 许可证（上游模板版权 2024 Mohammed Arham Khan） |
| `web/media/dashboard.png` | — | 文档/仓库用仪表盘截图（约 1.2 MB） |
| `web/public/logo.png` | — | 应用 Logo 位图（登录/初始化/侧边栏用 `/logo.png`，约 480 KB） |
| `web/public/logo.svg` | — | 应用 Logo 矢量版（约 62 KB） |

---

## 逐文件说明

### src/lib/api.ts

**用途**：ARTEX 前端唯一的业务接口层。所有页面通过 `api.*` 调用 Go 后端；同时内置 Mock 短路，使同一套调用代码在 `NEXT_PUBLIC_MOCK=1` 时走 `mockHandle`。

**关键导出/实现**：
- `http<T>(path, init)`：统一 `fetch('/api' + path)`，自动附带 `Authorization: Bearer`（token 直接读 `localStorage["artex_token"]`）、JSON `Content-Type`；401 时清 token、清 Cookie 并 `window.location.href="/login"`；非 2xx 解析后端 `{error}` 文案抛出；204 返回 `undefined`。开头 `if (MOCK) return mockHandle(...)`。
- `sseUrl(path)`：SSE 地址构造。开发环境直连 `协议//hostname:8787`（避开 Next `/api` rewrite 对流的缓冲），生产走同源相对路径；可用 `NEXT_PUBLIC_SSE_BASE` 覆盖；token 以 `?token=` 附加（EventSource 不能带自定义头）。
- 内部私有辅助：`get/post/put/patch/del` 动词包装；`arr()` 把 Go 的 `null` 切片兜成 `[]`；`tq(task)` 拼 `task` 查询参数；`findingFilterParams()` 统一发现筛选序列化（列表/分组/资产树/导出共用）；`interceptPageQuery()`；`mockReport()` 返回演示用 Markdown 报告。
- `api` 对象（扁平结构，内部用 `// ---- xxx ----` 注释分域，共 258 个启用的方法属性）：
  - `health`：后端健康检查与版本号。
  - `auth`：`authStatus / login / initPassword / changePassword`。
  - `tasks`：`tasks / task / createTask / updateTask / renameTask / pinTask`；分类 CRUD 与批量改分类（`taskCategories / createTaskCategory / renameTaskCategory / deleteTaskCategory / updateTaskCategory / updateTasksCategory`）；模板 CRUD（`taskTemplates / createTaskTemplate / updateTaskTemplate / deleteTaskTemplate`）；`updateTaskLLMProfiles`；`deleteTask`（含删除选项）、`controlTask / controlTasksBatch`（暂停/恢复）；冷归档 `taskArchives / taskArchive / archiveTask / archiveTasks / restoreTaskArchive / restoreTaskArchives / deleteTaskArchive / deleteTaskArchives`；意图控制 `controlIntent / sendWorkerMessage / rerunIntent / rerunBlocked / taskLLMResolution`；`setActive`。
  - 统计与目标：`stats / taskCoverage / taskCoverageGraph / usageStats / taskGoals / addGoal / updateGoal / deleteGoal`；约束 `taskConstraints / addConstraint / updateConstraint / deleteConstraint`；任务级拦截规则 `taskInterceptRules / create|update|delete|toggleTaskInterceptRule`；任务范围 `taskScope / addTaskScope / deleteTaskScope / taskAssetRefs`。
  - `workspace`：`workspaceList / workspaceRead / workspaceWrite / workspaceMkdir / workspaceDelete / workspaceUpload / workspaceDownload`（上传用 FormData，下载用 blob 触发浏览器保存）。
  - `assets`：`assets / searchAssets`（DSL 查询 + limit/offset 服务端分页）、`assetCounts / deleteAssets / taskAssets / searchTaskAssets / attachTaskAssets / registerTaskAssetScopes / detachTaskAsset / taskIntentAssets`。
  - `companies`：`companies / createCompany / addCompanyScope / updateCompanyScope / deleteCompany`（企业 + 资产范围）。
  - `exploration/findings`：`frontier / findings / findingsPage / findingGroups / findingAssetTree / findingStats / exportFindings / getFinding`；流量证据 `findingTraffic / bindFindingTraffic / editFindingTraffic / removeFindingTraffic / orderFindingTraffic / findingTrafficDetail / findingTrafficBody / downloadFindingTrafficBody`；`findingLineage / setFindingStatus / setFindingSeverity / updateFinding / deleteFinding`；复测 `findingRetests / activeFindingRetests / startFindingRetest / deepenFinding`。
  - 探索与活动：`intents / intentsPage / tokenStats / tokenDaily / conversationTokens / explorationGraph / explorationNodes`（分页播报板）、`activity / activityDetail / activityHistory`（反向分页历史，返回 `snapshotCursor` 与实时 SSE 衔接）、`mainSessions / newMainSession`。
  - `traffic / audit / report`：`audit / traffic / trafficExchange / trafficHosts / trafficDeleteHost / trafficDeleteHosts / trafficDeleteAll / report`。
  - `settings / notify`：`settings / setSettings / testWebSearch`；`notifyMeta / notifyChannels / notifyCreateChannel / notifyUpdateChannel / notifyDeleteChannel / notifyTestChannel / notifyDeliveries / notifyRetryDelivery`。
  - `chat / conversations`：`chatMentions / chat / chatStatus / chatUpload / stopChat / gc`；会话 `conversations / createConversation / updateConversation / renameConversation / pinConversation / updateConversationProfile / deleteConversation / deleteConversations / conversationMessages / conversationHistory / conversationMsgDetail / sendConversationMessage / stopConversation`。
  - `LLM`：`getLLM / setLLM / testLLM / llmProfiles / saveLLMProfile / deleteLLMProfile / activateLLMProfile / llmPool / resetLLMPool / llmRetryPolicy / saveLLMRetryPolicy / fetchLLMModels`；录制 `llmRecords / llmRecordDetail / llmTasks / llmRecordsDeleteTask / tokensByModel`。
  - `agents / tools / mcp / skills`：`agents / getAgent / createAgent / updateAgent / deleteAgent`；Prompt 管理 `saveAgentPrompt / resetAgentPrompt / saveAgentWrapup / resetAgentWrapup / saveAgentTaskTimeoutWrapup / resetAgentTaskTimeoutWrapup / agentPromptVersions / agentVariables / previewAgentPrompt`；触发器 `agentTriggers / createTrigger / updateTrigger / deleteTrigger`；`saveAgentConfig / getAgentVisibility / setAgentVisibility`；`tools / saveTool / resetTool / createCustomTool / updateCustomTool / deleteCustomTool / testCustomTool / detectPython`；`mcpServers / saveMcpServer / deleteMcpServer / mcpTools / refreshMcpServer`；范围同步 `ssStatus / ssDatasource / ssProjects / ssTasks / ssSync`；`skills / createSkill / uploadSkill / deleteSkill / updateSkillMeta / createSkillDir / skillFiles / readSkillFile / writeSkillFile / deleteSkillPath / skillUsage / missingSkills`；可见性 `resourceVisibility / toggleVisibility / skillVisibility / toggleSkillVisibility`。
  - `intercept`：规则 `interceptRules / createInterceptRule / updateInterceptRule / deleteInterceptRule / toggleInterceptRule`；资产拦截 `assetInterceptRules / createAssetInterceptRule / updateAssetInterceptRule / deleteAssetInterceptRule / toggleAssetInterceptRule`；审批 `interceptPending / interceptGetOne / interceptDecide / interceptExecution / interceptDetail / interceptHistory / interceptHistoryPage / interceptTask / interceptTaskPage`；工具拦截范围 `interceptGetToolConfig / interceptSetToolConfig`；模型兜底审批 `interceptGetJudgeConfig / interceptSetJudgeConfig / interceptJudgeUsage`。
  - `commands / update`：`commands / commandStats`；`checkUpdate / applyUpdate / rollbackUpdate`。

**协作**：被几乎全部页面与 Hook 引用；依赖 `lib/types.ts` 的类型、`lib/chat-mentions.ts` 的 `ChatMention`、`lib/mock/enabled.ts` 与 `lib/mock/handler.ts`；`sseUrl` 被 `use-side-questions.ts` 及页面内 EventSource 订阅复用。

### src/lib/types.ts

**用途**：全站领域模型类型总表，注释标明源自功能规格第 7 节"关键数据形状"，并与后端 Go handler 的 JSON 结构逐字段对齐（含大量中文行内注释解释字段语义与边界）。

**关键导出/实现**：
- 任务域：`TaskStatus / EngineMode / Task / TaskCategory / TaskTemplate / DeleteTaskOptions / DeleteTaskResult / TaskArchiveState / TaskArchiveTokenStats / TaskArchive / TaskArchivePage / ArchiveBatchItem / BatchCategoryItem / BatchControlItem`。
- 资产域：`AssetType / NodeState / AssetNode / AssetRel / Edge / TaskAssetRef / TaskAssetItem / TaskAssetView`；新统一模型 `NewAssetType / Asset / IntentAsset / TaskAssetMutation / TaskAssetScopeMutation`；覆盖度图 `CoverageGraphNode / CoverageGraphEdge / CoverageGraphData / CoverageAssetRef / CoverageAssetRefs`；工作空间 `WorkspaceEntry / WorkspaceListing / WorkspaceFile`；范围 `TaskScopeRow / CompanyScopeKind / CompanyScopeRule / CompanyScopeMutation / ScopeRow / Company`。
- 探索图与发现：`ExploreKind / GoalState / IntentState / FindingState / HintState / ExploreRel / TaskNode / ExplorationNodePage / ExplorationNodeQuery / TaskGoal / ConstraintKind / TaskConstraint`；`Severity / FindingStatus / FindingAsset / Finding / FindingsPage / FindingGroup / FindingGroupsPage / FindingDeepenResponse / FindingStats / FindingTaskOption / FindingQuery`；按资产聚合 `FindingAssetKind / FindingAssetNode / FindingAssetTree / FINDING_UNASSIGNED_ASSET`；流量证据 `TrafficEvidenceRole / TrafficEvidenceRef / TrafficEvidenceSnapshot / FindingTrafficBinding / FindingTraffic / EvidenceBodyPreview / FindingTrafficDetail`。
- 活动与会话：`ActivityKind / ChatAttachment / Activity / LLMAuditProfile / LLMTransition / TaskLLMResolution / TaskLLMResolutions / AgentTrigger / ActiveFindingRetest / FindingRetest / Conversation / LogLine / SessionRole / SessionStatus / Session`。
- Token 计量：`DailyTokenBucket / TokenUsage / SessionTokenUsage / TokenTotal / ProfileUsage / ProfileDayUsage / UsageStats / ModelTokenStat / ConvTokenSummary / TokenTotal`。
- 安全与流量：`AuditEntry / Audit / TrafficExchange / TrafficResp / TrafficDetail / TrafficHost`。
- 设置与通知：`Settings / NotificationFilter / NotificationChannel / NotificationKind / NotificationMeta / NotificationDelivery`。
- LLM 与 Agent：`LLMProfile / LLMRetryRule / LLMRetryOverride / LLMRetryPolicy / LLMPoolMember / LLMPoolStatus`；`Agent / PromptVar / PromptVersion / AgentDetail`；`MCPServer / MCPTool / SkillItem / SkillCall / MissingSkill / Tool / Stats`。
- 拦截与审批：`InterceptAction / InterceptMatchTarget / InterceptMatchType / InterceptRule`；`AssetInterceptKind / AssetInterceptAction / AssetInterceptRuleInput / AssetInterceptRule / InterceptPending / JudgeConfig / JudgeDayUsage / JudgeUsage / InterceptApprovalFilter / InterceptApprovalRow`；`InterceptReviewInput / InterceptAudit / InterceptDetail / InterceptExecution`。
- 其他：范围同步 `SSProject / SSTask`；命令与录制 `CommandRecord / ToolStat / LLMRecordItem / LLMRecordDetail / LLMTask`；一键更新 `UpdateCheck / UpdateProgress`。

**协作**：被 `api.ts` 导入 97 个类型作为返回值/入参约束；`mock/data.ts` 用其声明数据集类型；所有页面/组件消费这些字段。修改后端字段时需同步此文件与 `mock/data.ts`。

### src/lib/mock/enabled.ts

**用途**：Mock 总开关。导出 `MOCK = process.env.NEXT_PUBLIC_MOCK === "1"`，注释说明构建期注入的公开变量只有 `NEXT_PUBLIC_` 前缀可在浏览器读取，Vercel 上设置即整站走 Mock 无需后端。

**关键导出/实现**：`MOCK`（布尔常量）。

**协作**：`api.ts`、`auth.ts`、`proxy.ts`、`next.config.mjs` 及 `system/logs`、`sessions-tab` 等页面读取；运行期不可变（构建期字面量）。

### src/lib/mock/data.ts

**用途**：Mock 模式的全部静态演示数据，文件 4223 行。顶部注释说明数据面向 Vercel 演示，字段形状跟踪 `api.ts + types.ts` 的当前后端契约，所有数据自洽（同一家虚构企业 Acme、少量任务、发现、探索图、会话活动、流量、Agent 等），使演示环境每个页面都有内容。

**关键导出/实现**（注释 `// ── 分段 ──` 组织）：
- 任务：`ACTIVE_TASK = "t-acme-web"`、`tasks`（4 个任务，含运行中/排队/完成等状态与 token 统计）、`taskCategories`、`taskTemplates`、`getTask(id)`、`stats(...)` 统计计算函数。
- 企业与资产：`companies`（1 家 Acme）、`assets`（26 条统一资产，覆盖 root_domain/ip/subdomain/app/service/endpoint）、`assetCounts`（按类型计数派生）。
- 发现：`findings`（17 个漏洞，含严重度、状态、资产绑定、摘要）。
- 探索图：`explorationGraph`（43 个节点 + 边，含 task/begin/goal/intent/fact/finding/hint/digest）、`intents`（过滤出的意图节点）、`frontier`（待探索前沿）。
- 活动流：`activity`（143 条带 `seq` 的执行步骤，覆盖主代理/规划/worker 工具调用与结果）、`activityForTask()`。
- Token：`tokenWorkers / tokenSessions / tokenTotal / dailyTokens`（30 天伪随机桶）、`convTokens`。
- 流量与审计：`traffic`（`TrafficResp`，含 `exchanges` 与统计）、`trafficHosts`、`trafficDetail`、`audit`。
- LLM 与智能体：`llmProfiles`（2 个）、`llmConfig`、`llmPool`（轮询池状态）；`agents`、`agentDetail(key)`（按 key 拼装详情/变量/Prompt 版本/可见性）；`mcpServers`、`mcpToolsById`；`skills / skillCalls / missingSkills`；`tools`；`settings`。
- 拦截与审批：`interceptRules`（2 条）、`interceptPending`、`interceptHistory`（4 条）、`interceptDetails`（按 id 的完整审计快照）。
- 对话与界面数据：`conversations`（3 个会话）、`conversationMessages`（按会话 id 的消息活动）；`coverage / coverageGraph`（资产覆盖度与覆盖图数据）、`nodeAssetsFor(nodeId)`、`assetRefsFor(assetId)`。
- 文件与记录：`workspaceList(path) / workspaceRead(path)`（演示文件树与文件内容）；`commandRecords`（工具执行历史）、`llmRecords`（录制条目）、`llmTasks`（按任务计数）、`llmRecordDetail(id, records)`。

**协作**：仅被 `mock/handler.ts` 以 `import * as D from "./data"` 引用；`handler.ts` 启动时 `structuredClone` 出可变副本，不污染此模块的导出常量（保证测试/HMR 初始化确定性）。字段修改需与 `types.ts` 保持一致。

### src/lib/mock/handler.ts

**用途**：Mock 路由器，2493 行。把 `(method, path)` 映射到 `mock/data.ts` 的静态数据并维护内存态变更；未命中的请求返回安全默认，保证任意页面在演示模式不崩。只在 `NEXT_PUBLIC_MOCK=1` 时经 `api.ts` 的 `http()` 短路进入。

**关键导出/实现**：
- `mockHandle<T>(method, rawPath, body)`：推进复测状态 → `await delay()`（约 120ms 模拟延迟）→ 拆 path/query/segments、解析 JSON body → 交给 `route()`。
- `route()` 采用线性 `if` 匹配，按注释分域模拟：
  - 对话提及：`GET /chat/mentions` 聚合漏洞/企业/资产候选、按 kind/q 过滤、cursor 分页。
  - 认证：`/auth/status`、`/auth/login`、`/auth/init`、`/auth/change-password`。
  - 任务冷归档：`GET /task-archives`（分页/搜索/状态过滤）、归档详情/恢复/删除、批量恢复/删除、`POST /tasks/{id}/archive`、`POST /tasks/archive/batch`（按依赖拓扑排序，先归档被依赖任务）、`/tasks/{id}/control` 与 `/tasks/control/batch`、`DELETE /tasks/{id}`。
  - 任务：`GET/POST/PATCH /tasks`（创建时校验企业与分类、带入企业资产、`active` 切换、`t-new-N` 命名）、分类 CRUD 与批量改分类、模板 CRUD、`/active`、`PUT /tasks/{id}/llm`、`/tasks/{id}/llm/resolution`、意图控制 `/tasks/{id}/intents/{id}/control` 与 `/messages`、任务范围 `scope` 增删查、任务资产挂载/卸载/`asset-refs`/`intent-assets`、覆盖度 `coverage` 与 `coverage-graph`、`chat/status`、`chat/stop`。
  - 统计与 Token：`/stats`、`/tokens/usage`（365 天聚合伪随机）、`/tokens/daily`、`/tokens/conversations`、`/llm/records/by-model`。
  - 工作空间：`/workspace/list`、`/workspace/read`（写操作落入兜底 `{ok:true}`）。
  - 资产：`GET /assets`（type/task_id/dsl 过滤与分页，内置 DSL 匹配函数 `mockAssetMatchesDSL`）、`DELETE /assets`、`/assets/counts`。
  - 企业：`GET/POST/DELETE /companies`、`POST /companies/{id}/scope`（用 `company-scope.ts` 校验/归一化规则，返回错误与告警）。
  - 探索：`/exploration/frontier`、`findings`（分页/筛选/分组/资产树/统计/详情/改状态与严重度/删除/deepen/复测列表与启动/关联流量 CRUD）、`intents`、`tokens`、`graph`、`nodes`、`activity` 与 `activity/history`、`activity/{id}`。
  - 流量/审计/设置：`/traffic*`、`/audit`、`/settings`（GET/PUT 合并）、`/settings/web-search/test`、`/settings/python/detect`。
  - 对话：`/chat`（返回固定演示回复）、`/gc`、`/chat` 提及以外的上传走兜底。
  - 命令与录制：`/commands`、`/commands/stats`、`/llm/records`（GET/DELETE）、`/llm/records/{id}`、`/llm/records/tasks`。
  - LLM：`/llm`、`/llm/test`、`/llm/profiles*`、`/llm/pool`、`/llm/pool/reset`、`/llm/retry-policy`（兜底写入）。
  - Agent/工具/MCP/技能：`/agents*`（列表/创建/详情/Prompt 版本/触发器/变量/可见性/预览）、`/tools*`、`/mcp*`、`/sync/scopesentry/*`（空数据）、`/skills*`（文件读写、用量、缺失）、`/visibility`。
  - 拦截：`/intercept/rules`、`/intercept/pending*`、`/intercept/history`、`/intercept/task/*`、`/intercept/tool-config`、`/intercept/judge`、`/intercept/judge/usage`。
  - 旁路提问：`.../side-questions` GET 返回空历史、POST 抛"演示模式不支持旁路提问"（显式命中，避免被兜底误判为集合返回 `[]`）。
  - 兜底：写操作（POST/PUT/PATCH/DELETE）返回 `{ok:true}`；读操作路径像集合则 `[]`，否则 `{}`。
- 运行期内存态：`mockTasks / mockFindings / mockCompanies / mockAssets / mockIntents / mockActivity / mockTaskCategories / mockTaskTemplates / mockConversations / mockLLMRecords / mockIntercept*` 等均由 `structuredClone` 产生；另有任务归档、任务资产来源、任务范围、会话消息、复测消息、finding 流量绑定（含 5 条预置种子与 8 份固定请求/响应正文）等私有状态与辅助函数（`mockBuildSnapshot`、`mockTrafficSummary`、`mockAssetForTask`、`mockApplyAssetScope`、`mockRoleResolution`、`controlMockIntent` 等）。

**协作**：被 `api.ts` 导入；依赖 `mock/data.ts`、`lib/company-scope.ts`（范围校验）与 `lib/types.ts`；返回结构需与 `api.ts` 的解构/兜底逻辑（`arr()`、字段改名）保持一致。

### src/lib/company-scope.ts

**用途**：企业资产范围（用户以多行文本录入的 domain/ip/cidr/icp/keyword 规则）的解析、分类、校验与归一化纯函数库，供资产/企业/任务范围表单与 Mock 复用，无任何 React 依赖。

**关键导出/实现**：
- 常量与类型：`MAX_COMPANY_SCOPE_VALUE_LENGTH = 1024`、`COMPANY_SCOPE_KINDS`（集合）、`isCompanyScopeKind()`、`CompanyScopeTextIssue`、`ParsedCompanyScopeText`。
- 内部校验原语：`isIPv4 / isIPv6 / ipVersion / looksLikeIPAddress / domainHostname`（借助 `new URL` 支持带协议、`//` 前缀、尾部点与方括号 IP）。
- `companyScopeRuleError(rule)`：按 kind 校验并返回中文错误——空值、超长、域名（去空白、合法 hostname、标签长度/连字符/字符集、总长 ≤253、不允许 IP 冒充域名）、IP、CIDR（IPv4 `/16–/32`、IPv6 `/32–/128`）。
- `classifyCompanyScopeLine(raw, line, preservedRule?)`：单行自动判类。优先保留服务端已有规则类型（`preservedRule`）；否则按 `/` 且左侧像 IP 判 cidr → 合法 IP 判 ip → 像 IP 但非法报错 → 含 `://` 或含点的单 token 判 domain（hostname 实为 IP 时改判 ip）→ 含 `icp|备案` 判 icp → 其余 keyword。
- `parseCompanyScopeText(value, { preservedRules? })`：按行切分、跳过空行、用 `preservedRules` 队列按值匹配保留原类型，返回 `{rules, errors}` 且保留原始行号。
- `normalizeCompanyScopeValue(rule)`：domain 取 hostname、icp 去空白转小写、keyword 压缩空白转小写、其余转小写，用于去重比较。

**协作**：被 `function/assets/page.tsx`、`tasks/detail/_tabs/assets-tab.tsx` 调用；被 `mock/handler.ts` 用于模拟企业范围校验；类型 `CompanyScopeKind / CompanyScopeRule` 来自 `lib/types.ts`。

### src/lib/auth.ts

**用途**：前端登录态的本地存储封装。token 同时写 localStorage 与 Cookie（Cookie 供 `proxy.ts` 服务端读取做重定向），并提供仅用于展示的 JWT payload 解析。

**关键导出/实现**：`TOKEN_KEY = "artex_token"`；`CurrentUser` 接口；`auth.getToken()`（无 token 且 Mock 时返回 `"mock-demo"`）、`setToken()`（写 localStorage + 7 天 Cookie，`SameSite=Lax`）、`clearToken()`、`getCurrentUser()`（拆 JWT 三段、base64url→base64、取 `sub` 作为用户名，固定 `id:"1"`、`role:"operator"`，不验签）。

**协作**：`app/(auth)/login`、`setup` 页调用 `setToken`；`main` 布局与 `nav-user`、`account-switcher` 读 `getCurrentUser`；`use-current-user.ts` 包装为 Hook。

### src/lib/activity-merge.ts

**用途**：合并历史分页与实时推送的活动流。注释指出两类响应可能重叠或乱序到达，已持久化活动的 `seq` 即身份标识，回放不得产生重复行或重复 token 计数。

**关键导出/实现**：`mergeActivities(current, incoming)`：以 `Map<seq, Activity>` 收集（后到覆盖先到，旧响应不会覆盖更新的同 seq 条目），最后按 `seq` 升序返回新数组，不修改入参。

**协作**：被 `chat/page.tsx` 等活动流页面调用；单测见 `activity-merge.test.mjs`。

### src/lib/activity-merge.test.mjs

**用途**：`node:test` + `node:assert/strict` 单元测试，直接导入 `.ts` 源（依赖 Node 原生类型剥离能力）。

**关键导出/实现**：4 个用例——重叠轮询 197/198 与 198/199 合并后按 seq 排序且幂等；迟到响应与较旧页交错仍保留新消息；重复/回放的 result 活动不重复累计 `input_tokens`；冻结的入参不被修改且不同 seq 保留。

**协作**：仅测试 `activity-merge.ts`；`package.json` 未定义 test 脚本，需手工 `node --test` 运行。

### src/lib/chat-mentions.ts

**用途**：对话输入框 `@` 提及的语法实现：识别触发位置、按中文标签/英文别名解析分类与关键词、生成与反解可读 token。

**关键导出/实现**：
- `mentionKinds`（9 类：漏洞 finding、资产 asset、企业 company、接口 api/endpoint、IP、应用 app、域名 root_domain、子域名 subdomain、服务 service）与 `MentionKind`、`ChatMention`。
- `activeMention(value, caret)`：从光标前找最近的 `@`，若前一个字符是 `\w.+/-` 则视为邮箱不触发；query 内含换行/`[`/`]`/`@` 或超 220 字符则不触发；返回 `{start, end, query}`。
- `mentionSearch(query)`：先尝试"分类别名 + 空格"前缀（支持中文标签与英文 alias），命中返回 `{kind, query: 剩余关键词}`；否则返回按前缀匹配的 `categories` 供菜单展示。
- `mentionToken(item)`：生成 `@[标签#id 标题]` 形式的 token，标题方括号转全角、压缩空白、截断 100 字。
- `selectedMentions(value)`：正则反解已选 token，返回 `{token, label: "标签 #id · 标题", start}`。

**协作**：被对话/会话输入组件与 `api.chatMentions` 使用；单测见 `chat-mentions.test.mjs`。

### src/lib/chat-mentions.test.mjs

**用途**：`node:test` 单元测试 `chat-mentions.ts` 的触发、搜索与往返序列化。

**关键导出/实现**：用例覆盖邮箱不触发、已选 token 内不二次触发、中文 `@漏洞` 与换行截断；分类数与中文别名/IP/接口关键词检索；`mentionToken` → `selectedMentions` 往返后删除单个引用的切片逻辑。

**协作**：仅测试 `chat-mentions.ts`。

### src/lib/chat-send-mode.ts

**用途**：会话输入框"发送/换行"键位的纯前端偏好（`enter` 或 `ctrl-enter`）。文件注释记录背景：0.3.2 把 Ctrl+Enter 发送改为 Enter 发送（issue #39），此模块把旧键位保留为可选项；只落 localStorage，不入库、不随账号同步。

**关键导出/实现**：
- 类型/常量：`ChatSendMode`、`CHAT_SEND_MODE_KEY = "artex_chat_send_mode"`、`DEFAULT_CHAT_SEND_MODE = "enter"`、`CHAT_SEND_MODE_OPTIONS`（带中文说明文案）。
- 订阅机制：模块级 `listeners` 集合 + `window.addEventListener("storage")` 处理跨标签页变更，`setChatSendMode()` 写 localStorage 后手动 `emit` 以通知同页订阅者；`getSnapshot()` 返回字符串字面量保证 `useSyncExternalStore` 比较稳定；`getServerSnapshot()` 返回默认值避免 SSR 水合不一致。
- `useChatSendMode()`：返回当前模式；`shouldSubmitOnKey(e, mode)`：非 Enter 或输入法合成中（`isComposing`/`keyCode 229`）一律放行不提交；`enter` 模式排除 Shift，`ctrl-enter` 模式接受 Ctrl 或 Meta。

**协作**：`chat/page.tsx`、`tasks/detail/_tabs/sessions-tab.tsx` 用它控制发送；`system/settings` 页面用 `setChatSendMode` 与选项文案；依赖 `local-storage.client.ts`。

### src/lib/side-questions.ts

**用途**：旁路提问（"by the way"，`/btw` 命令）的后端 API 封装与类型，对应后端 `${parent}/side-questions` 系列接口（`parent` 为任务/会话路径前缀）。

**关键导出/实现**：类型 `SideModel`、`SideExchange`（含 `status: running/completed/failed/cancelled/interrupted`、`model`、`snapshot_at`、`sequence` 与上下文压缩进度 `context`）、`SideHistory`（`items / current / next_cursor / snapshot`）；内部 `request<T>()` 复用 `api.ts` 的 `http`（去掉路径开头的 `/api` 以匹配 `http` 的拼接口径）；`sideAPI.history(parent, before=0)` 强制归一化响应（`items` 非数组时置空，注释说明否则会在 React render 阶段抛错导致整页进错误边界）、`ask(parent, question, client_request_id)`、`clear(parent)`、`cancel(id)`；`isBtwCommand(text)` 判断 `/btw`（允许后跟空白或结尾）。

**协作**：被 `use-side-questions.ts` 使用；`isBtwCommand` 被 `chat/page.tsx`、`sessions-tab.tsx` 用于拦截命令输入。

### src/lib/sort-preference.ts

**用途**：表格排序偏好（字段 + 升/降序）的 localStorage 持久化 Hook，首次加载后读取并校验值是否仍在允许字段内，随后变化时写回。

**关键导出/实现**：`SortDirection`、`SortPreference<Field>`、`useStoredSortPreference(key, fields, defaultField, defaultDirection)`：内部 `preference/hydrated` 两段状态；`useEffect` 读取 JSON 并校验 `field ∈ fields` 与 `direction ∈ asc|desc`，非法数据静默忽略保留默认；`hydrated` 后同步写回。

**协作**：`function/tasks/page.tsx`、`function/traffic/page.tsx`、`tasks/detail/_tabs/findings-tab.tsx` 使用；依赖 `local-storage.client.ts`。

### src/lib/status.ts

**用途**：全站统一的状态 → 中文标签 + 颜色语义表（文件注释称对应规格 §8.3：意图/覆盖/任务/严重度各有一套一致配色），避免各页面各写颜色。

**关键导出/实现**：
- `Tone`（`neutral/blue/green/amber/red/rose/violet/slate`）、`toneClasses`（徽章背景+文字+边框 Tailwind 类，`rose` 为实心高强调表示"严重"）、`toneDot`（状态圆点类）。
- 9 张状态映射表：`intent`（open 待领/running 执行中/paused/done/blocked 执行出错/exhausted 预算耗尽/stopped/deleted）、`task`（created/queued/running/paused/done/failed/timeout）、`severity`（critical 严重/high 高危/medium 中危/low 低危）、`finding`（pending/in_progress/confirmed/resolved/fixed/false_positive/ignored/duplicate/risk_accepted）、`engine`（exploring/paused/stalled/idle）、`goal`（open/met/abandoned）、`audit`（allow/block）、`node`（observed/confirmed/tombstoned）、`delivery`（pending/sending/sent/failed/skipped）。
- `StatusDomain` 与 `statusMeta(domain, key)`：未知 key 回退 `{label: key, tone: "neutral"}`。

**协作**：发现列表/详情、任务播报、通知投递列表等页面广泛使用；`Tone/toneClasses/toneDot` 直接用于徽章组件。

### src/lib/task-assets.ts

**用途**：任务资产相关的中文标签字典。

**关键导出/实现**：`ASSET_TYPE_LABELS`（app 应用/endpoint 接口/ip/root_domain 根域名/service/subdomain）；`TASK_ASSET_SOURCE_LABELS`（agent→Agent 发现、anchor→黑板锚点、api→资产 API、company→企业关联、legacy→历史关联、manual→人工加入、system→系统关联、task→任务初始化）；`taskAssetTypeLabel(type)` 与 `taskAssetSourceLabel(source)`（未知来源原样返回）。

**协作**：`tasks/detail/_tabs/assets-tab.tsx`、`broadcast-tab.tsx`、`sessions-tab.tsx` 用于展示资产类型与来源。

### src/lib/utils.ts

**用途**：通用工具集：类名合并、Radix 弹层与抽屉的关闭判定辅助、兼容 HTTP 环境的剪贴板复制、姓名缩写、货币格式化。

**关键导出/实现**：
- `cn(...inputs)`：`clsx` + `tailwind-merge`。
- 模块加载时在 `document` 上注册 capture 阶段 `pointerdown` 监听，记录"此刻是否有 Radix 弹层打开"（查询 `[data-slot='select-*'][data-state='open']`、`[role='listbox'][data-state='open']`、`[data-radix-popper-content-wrapper]` 等）；`radixOverlayWasOpenAtPointerDown()` 供 Sheet/Dialog 的 `onInteractOutside` 判定——弹层开着时点遮罩只收弹层不收抽屉（注释详细解释冒泡时序问题）。
- `copyText(text)`：安全上下文用 `navigator.clipboard.writeText`，失败或非 HTTPS 时降级为临时 textarea + `execCommand("copy")`，返回是否成功。
- `getInitials(str)`（按空格切词取首字母大写，空串返回 `?`）；`formatCurrency(amount, opts)`（`Intl.NumberFormat`，默认 USD/en-US，支持 `noDecimals`）。

**协作**：`cn` 被全站所有页面与 UI 组件引用；`copyText` 用于报告标签页复制；`radixOverlayWasOpenAtPointerDown` 供抽屉组件使用（`components/side-question-workspace` 等）。

### src/lib/fonts/registry.ts

**用途**：字体注册表。顶部注释明确这是"离线构建回退"的临时实现：用 `next/font/local` 从 `node_modules/geist` 加载 Geist 本地可变字体，为 Inter/Noto Sans/Roboto 等 18 个字体名统一提供 `--font-*` CSS 变量，避免构建时访问 Google Fonts；注释提示构建后可恢复 `registry.ts.bak`。

**关键导出/实现**：`fontRegistry`（18 项：geist、inter、notoSans、nunitoSans、figtree、roboto、raleway、dmSans、publicSans、outfit、geistMono、geistPixelSquare 复用 `geist/font/pixel`、jetBrainsMono、notoSerif、robotoSlab、merriweather、lora、playfairDisplay，每项含 `{label, font}`）；`FontKey` 类型；`fontVars`（全部 variable 类名拼接，供 `<body className>` 挂载）；`fontOptions`（`{key, label, variable}` 列表供字体选择器渲染）。

**协作**：`app/layout.tsx` 用 `fontVars`；`preferences-provider.tsx` 用 `fontRegistry` 校验 `FONT_VALUES`；`layout-controls.tsx` 用 `fontOptions` 与 `FontKey` 渲染字体下拉。

### src/lib/cookie.client.ts

**用途**：浏览器端 Cookie 工具，文件注释说明服务端更新由 Server Actions 负责。因需兼容广泛浏览器仍使用 `document.cookie`（带 biome-ignore 注释）。

**关键导出/实现**：`setClientCookie(key, value, days=7)`（写 `expires` 与 `path=/`）、`getClientCookie(key)`（按 `; ` 分割查找）、`deleteClientCookie(key)`（过期置 1970）。

**协作**：`preferences-storage.ts` 用它持久化偏好；`app/(main)/layout.tsx` 用 `getClientCookie` 读取侧边栏等布局偏好；`auth.ts` 独立写同名 Cookie（不走此模块）。

### src/lib/local-storage.client.ts

**用途**：带异常兜底的 localStorage 封装，避免隐私模式/配额异常导致页面崩溃。

**关键导出/实现**：`setLocalStorageValue(key, value)`（写失败时仅非生产环境 `console.error`）；`getLocalStorageValue(key)`（异常返回 `null`）。

**协作**：`chat-send-mode.ts`、`sort-preference.ts`、`preferences-storage.ts` 及 `chat/tasks/findings` 页面的临时 UI 状态持久化使用。

### src/lib/preferences/layout.ts

**用途**：布局类偏好的可选值与类型定义，供设置面板、初始化校验与运行时应用共用。

**关键导出/实现**：`SIDEBAR_VARIANT_OPTIONS`（sidebar/inset/floating）及 `_VALUES`、`SidebarVariant`；`SIDEBAR_COLLAPSIBLE_OPTIONS`（icon/offcanvas）及类型；`CONTENT_LAYOUT_OPTIONS`（centered/full-width）及类型；`NAVBAR_STYLE_OPTIONS`（sticky/scroll）及类型。

**协作**：`preferences-config.ts`、`preferences-provider.tsx`、`main/layout.tsx`、`layout-controls.tsx` 均引用其值数组做合法性校验与渲染。

### src/lib/preferences/theme.ts

**用途**：主题模式与主题预设的选项清单。上半部分手写模式选项，下半部分 `// --- generated:themePresets:start/end ---` 区块由 `scripts/generate-theme-presets.ts` 自动生成并回写，勿手工编辑。

**关键导出/实现**：`THEME_MODE_OPTIONS`（Light/Dark/System）、`THEME_MODE_VALUES`、`ThemeMode`、`ResolvedThemeMode = "light" | "dark"`；`THEME_PRESET_OPTIONS`（default/brutalist/soft-pop/tangerine，每项含 `label/value/primary.light/primary.dark` 的 OKLCH 主色用于色点预览）、`THEME_PRESET_VALUES`、`ThemePreset`。

**协作**：被 `theme-boot.tsx`、`preferences-config.ts`、`preferences-provider.tsx`、`theme-utils.ts`、`layout-controls.tsx` 引用；Husky pre-commit 会在每次提交前重新生成该文件的生成区块并 `git add`。

### src/lib/preferences/preferences-config.ts

**用途**：偏好系统的配置中枢——定义所有偏好键、值类型、默认值、持久化方式，并强制布局关键键不能用 localStorage（注释：`sidebar_variant`/`sidebar_collapsible` 影响 SSR 首屏渲染，必须服务端可读）。

**关键导出/实现**：`PreferencePersistence`（none/client-cookie/server-cookie/localStorage）；`PreferenceValueMap`（7 个键：theme_mode、theme_preset、font、content_layout、navbar_style、sidebar_variant、sidebar_collapsible）与 `PreferenceKey`；`LAYOUT_CRITICAL_KEYS`、`LayoutCriticalKey`、`NonCriticalKey`；类型层约束 `PreferencePersistenceConfig`；`PREFERENCE_DEFAULTS`（light / default / geist / full-width / sticky / floating / icon）；`PREFERENCE_PERSISTENCE`（当前 7 键均为 `client-cookie`）。

**协作**：`theme-boot.tsx`（序列化到内联脚本）、`preferences-storage.ts`、`preferences-store.ts`、`preferences-provider.tsx`、`app/layout.tsx`（初始 props）、`layout-controls.tsx` 均读取此配置；新增偏好需同时改默认值与持久化表。

### src/lib/preferences/preferences-storage.ts

**用途**：按配置表把单个偏好写入持久化介质的统一入口。

**关键导出/实现**：`persistPreference(key, value)`（async）：查 `PREFERENCE_PERSISTENCE[key]`；`none` 不保存；`server-cookie` 因静态导出无 Node 服务端而退化为 `setClientCookie`（注释说明写入语义等价）；`client-cookie` 写 Cookie；`localStorage` 写 localStorage。

**协作**：`layout-controls.tsx`、`theme-switcher.tsx` 在用户改动偏好时调用；依赖 `cookie.client.ts`、`local-storage.client.ts`、`preferences-config.ts`。

### src/lib/preferences/theme-utils.ts

**用途**：主题模式解析与 DOM 应用、系统深浅色监听。

**关键导出/实现**：`resolveThemeMode(mode)`（`system` 用 `matchMedia("(prefers-color-scheme: dark)")` 解析）；`applyThemeMode(mode)`（写 `data-theme-mode`、切换 `.dark`、设置 `color-scheme`，并在一次动画帧内加 `disable-transitions` 类避免切换时过渡抖动）；`applyThemePreset(value)`（写 `data-theme-preset`）；`subscribeToSystemTheme(onChange)`（监听系统配色变化，返回取消函数）。

**协作**：`preferences-provider.tsx` 在 store 变化时调用；`layout-controls.tsx`/`theme-switcher.tsx` 选择主题时调用 `applyThemePreset`/`applyThemeMode`。

### src/lib/preferences/layout-utils.ts

**用途**：把布局类偏好写到根元素 `data-*` 属性，实际 CSS 由 `globals.css` 与预设样式消费。

**关键导出/实现**：`applyContentLayout(value)`（`data-content-layout`）、`applyNavbarStyle(value)`（`data-navbar-style`）、`applySidebarVariant(value)`（`data-sidebar-variant`）、`applySidebarCollapsible(value)`（`data-sidebar-collapsible`）、`applyFont(value)`（`data-font`），均操作 `document.documentElement`。

**协作**：`layout-controls.tsx` 修改偏好后立即调用；首屏值由 `theme-boot.tsx` 与 `app/layout.tsx` 设置。

### src/hooks/use-side-questions.ts

**用途**：旁路提问（`/btw`）面板的完整客户端状态机与数据编排，250 行。管理打开状态、历史分页、草稿、忙碌/加载/错误、游标，并把轮询、SSE 与提交/重试/清空/取消整合为一个 Hook。

**关键导出/实现**：
- `newSideRequestID()`：优先 `crypto.randomUUID`，非安全上下文降级为 `btw-时间戳-随机串`（保证重试幂等键可用）。
- `merge(old, incoming)`：按 `id` 合并、同 id 仅接受 `sequence` 更大或相等的版本，最后按 `ordinal` 排序。
- `useSideQuestions(parent: string | null)` 内部机制：
  - 以 `stateParent` 区分"父级已切换尚未重置"的中间态，此时对外返回空值并 `loading=true`，防止跨任务串数据。
  - `epoch` 引用计数作为请求版本号：`parent` 变化、`load` 返回、`clear` 时递增，丢弃过期响应。
  - `parent` 变化时重置全部状态并拉取首屏 `sideAPI.history`；面板打开期间每 2 秒轮询 `load()` 合并增量，`nextCursor` 支持向上加载更早页面。
  - `restoreFailedDraft()`：当已接收的提问变为 `failed/interrupted` 时把原问题回填草稿框，`accepted`/`retry` 引用保留幂等 `client_request_id` 以便同问题重试复用。
  - SSE：存在 `running` 条目时对 `sseUrl("/api/side-questions/{id}/events")` 建立 `EventSource`，`snapshot` 事件合并条目并在非 running 时关闭，`cleared` 事件清空条目并关闭；`streamEpoch` 用于清空后强制重连。
  - `ask(question)`：防重入（`submitting`/已有 running），乐观回填草稿并 `setOpen(true)`，POST 成功后合并、清空草稿并触发 `load()`；失败保留错误信息。
  - `handleCommand(text, clear)`：识别 `/btw ...`，打开面板、清空输入框，有内容则立即 `ask`，返回是否已处理。
  - `clear()`：递增 `epoch`、调用 `sideAPI.clear(parent)`、清空列表与游标，失败时 `toast.error`，最后重连 SSE 并重载。
  - `stop()`：取消当前 running 条目（`sideAPI.cancel`），失败 toast。
- 返回值：`open/setOpen/items/snapshot/draft/setDraft/busy/loading/error/running/nextCursor/load/ask/handleCommand/clear/stop/enabled`；导出类型 `SideQuestions = ReturnType<typeof useSideQuestions>`。

**协作**：被 `chat/page.tsx`、`tasks/detail/_tabs/sessions-tab.tsx` 调用，结果交给 `components/side-question-workspace.tsx` 渲染；依赖 `lib/side-questions.ts` 与 `api.sseUrl`。

### src/hooks/use-current-user.ts

**用途**：客户端获取当前登录用户展示信息。

**关键导出/实现**：`FALLBACK`（`ARTEX/artex/operator` 占位）；`useCurrentUser()`：`useState(FALLBACK)` + `useEffect` 中调用 `auth.getCurrentUser()`，有结果则替换，保证 SSR 首帧稳定。

**协作**：`app-sidebar.tsx`、`main-content.tsx` 使用；依赖 `lib/auth.ts`。

### src/hooks/use-lg.ts

**用途**：判断视口宽度是否达到 `lg` 断点（1024px）。

**关键导出/实现**：`useIsLg()`：`matchMedia("(min-width: 1024px)")` + `change` 监听，初始 `undefined` 统一通过 `!!isLg` 返回布尔（首帧为 false）。

**协作**：与 shadcn 侧边栏/布局组件配合做响应式切换。

### src/hooks/use-mobile.ts

**用途**：判断是否为移动端视口（<768px）。

**关键导出/实现**：`useIsMobile()`：`matchMedia("(max-width: 767px)")` + `change` 监听与 `innerWidth` 判定，返回布尔。

**协作**：`components/ui/sidebar.tsx` 与 `components/side-question-workspace.tsx` 使用。

### src/stores/preferences/preferences-store.ts

**用途**：偏好状态的 vanilla Zustand store 工厂（不依赖 React，便于在 Provider 中用 Context 隔离实例）。

**关键导出/实现**：`PreferencesState` 类型（`themeMode / resolvedThemeMode / themePreset / font / contentLayout / navbarStyle / sidebarVariant / sidebarCollapsible` 八个值，对应 8 个 setter，以及 `isSynced / setIsSynced`）；`createPreferencesStore(init?)`：用 `PREFERENCE_DEFAULTS` 回填缺省项，`resolvedThemeMode` 默认 `light`，`isSynced` 默认 `false`。

**协作**：被 `preferences-provider.tsx` 实例化；`layout-controls.tsx`、`theme-switcher.tsx`、`app-sidebar.tsx` 通过 Provider 导出的 Hook 读写。

### src/stores/preferences/preferences-provider.tsx

**用途**：偏好状态的 React 接入层。用 Context 提供每个客户端独立的 store 实例，负责把"服务端默认值 → DOM 实际值 → 运行时状态 → 主题副作用"串起来。

**关键导出/实现**：
- `PreferencesStoreProvider`：接收 `themeMode/themePreset/font/contentLayout/navbarStyle` 初始 props（由 `app/layout.tsx` 以 `PREFERENCE_DEFAULTS` 传入），`useState` 惰性创建 store。
- 首帧 `useEffect`：`readDomState()` 读取 `<html>` 上的 `data-*` 与 `.dark` 类（经 `getSafeValue` 与各选项白名单校验），作为权威初值写回 store 并置 `isSynced=true`；注释/实现保证 `theme-boot` 内联脚本已先行应用真实偏好，这里只是收编。
- 主题副作用 `useEffect`：定义 `applyFromMode(mode)`：调用 `applyThemeMode` 并在 `system` 模式下订阅系统主题变化；用 `store.subscribe` 监听 `themeMode` 变化重新应用；卸载时清理订阅。
- `usePreferencesStore(selector)`：读取 Context 中的 store（缺失时抛 `Missing PreferencesStoreProvider`）并用 zustand `useStore` 选择切片。

**协作**：`app/layout.tsx` 包裹全站；`app-sidebar.tsx`（`sidebarVariant/sidebarCollapsible/isSynced`）、`layout-controls.tsx`、`theme-switcher.tsx` 消费；依赖 `preferences-store.ts`、`preferences-config.ts`、`layout.ts`、`theme.ts`、`theme-utils.ts`、`fonts/registry.ts`。注意侧边栏当前值由 `main/layout.tsx` 用 Cookie 在服务端渲染时读取并套用到 `<aside>`，Provider 只同步客户端状态。

### src/scripts/theme-boot.tsx

**用途**：首屏防闪烁内联脚本组件。注释说明它读取用户偏好（主题模式、预设、内容布局、导航栏样式等）并尽早作用于 `<html>`，在 hydration 前完成，使 RootLayout 保持静态且无主题/布局闪动。

**关键导出/实现**：`ThemeBootScript`（无 props 的服务端组件）：把 `PREFERENCE_PERSISTENCE` 与 `PREFERENCE_DEFAULTS` 序列化为 JS 常量，拼出一段 IIFE 字符串并渲染 `<script dangerouslySetInnerHTML>`（带 biome 忽略注释）。脚本逻辑：`readPreference(key)` 按持久化模式读 localStorage 或 Cookie，缺失/非法回退默认值；`theme_mode` 做白名单校验并对 `system` 解析 `prefers-color-scheme`；随后一次性设置 `.dark` 类、`data-theme-mode / data-theme-preset / data-font / data-content-layout / data-navbar-style / data-sidebar-variant / data-sidebar-collapsible` 与 `style.colorScheme`；整体 try/catch，异常仅 `console.warn`。

**协作**：`app/layout.tsx` 在 `<head>` 中渲染；与 `preferences-config.ts`（数据源）、`preferences-provider.tsx`（hydrate 后接手）、`layout-utils.ts`/`theme-utils.ts`（运行时同样写这些属性）配套。

### src/scripts/generate-theme-presets.ts

**用途**：ts-node 运行的代码生成脚本（`npm run generate:presets`，Husky pre-commit 自动执行）。扫描 `src/styles/presets/*.css`，提取 `label:`、`value:` 注释与 light/dark 的 `--primary`，再把 `globals.css` 中的默认主题主色作为 `default` 预设，拼接为 `THEME_PRESET_OPTIONS` 区块注入 `src/lib/preferences/theme.ts`。

**关键导出/实现**：无导出（脚本入口）。流程：校验预设目录存在 → 遍历 CSS 用正则提取字段（缺字段回退文件名并告警）→ 读取 `globals.css`（`/app/globals.css`）匹配 `:root { --primary }` 与 `.dark { --primary }` → `presets.unshift(default)` → 生成 `THEME_PRESET_OPTIONS/VALUES/ThemePreset` 文本 → 用正则替换 `theme.ts` 中 `generated:themePresets` 标记区间 → 通过 `@biomejs/biome` 的 `format --stdin-file-path` 格式化；内容无变化则打印提示，否则写回；任何异常退出码 1。

**协作**：被 `package.json` 的 `generate:presets` 与 `.husky/pre-commit` 调用；输出文件 `lib/preferences/theme.ts`；与 `styles/presets/*.css` 的注释规范强耦合（新增预设须写 `label:` 与 `value:` 且保证 `--primary` 可被正则匹配）。

### src/styles/presets/brutalist.css

**用途**：主题预设 `brutalist` 的 CSS 变量覆盖。顶部注释 `label: Brutalist` / `value: brutalist` 供生成脚本读取；`:root[data-theme-preset="brutalist"]` 与 `.dark:root[...]` 两套选择器分别定义亮/暗变量。

**关键导出/实现**：`--radius: 0px`、高饱和红/黄/蓝配色、`--primary: oklch(0.6489 0.237 26.9728)`（暗色 `0.7044 0.1872 23.1858`）、黑边框与 4px 硬阴影 `--shadow-*` 系列；覆盖 card/popover/secondary/muted/accent/destructive/border/input/ring/chart-1..5/sidebar-* 全部 token。

**协作**：由 `src/app/globals.css` `@import` 引入；生效取决于根元素 `data-theme-preset` 属性（`theme-boot.tsx`/`applyThemePreset` 设置）；被 `generate-theme-presets.ts` 解析主色。

### src/styles/presets/soft-pop.css

**用途**：主题预设 `soft-pop`（Soft Pop）的亮/暗 CSS 变量覆盖，注释 `label: Soft Pop` / `value: soft-pop`。

**关键导出/实现**：`--radius: 1rem`（大圆角）、紫色主色 `--primary: oklch(0.5106 0.2301 276.9656)`（暗色 `0.6801 0.1583 276.9349`）、青色 secondary、橙色 accent、浅绿调背景 `--background: oklch(0.9789 0.0082 121.6272)`，以及对应暗色一套变量与柔和阴影。

**协作**：同 brutalist，由 `globals.css` 引入并被生成脚本读取。

### src/styles/presets/tangerine.css

**用途**：主题预设 `tangerine`（Tangerine）的亮/暗 CSS 变量覆盖，注释 `label: Tangerine` / `value: tangerine`。

**关键导出/实现**：`--radius: 0.625rem`、橙色主色 `--primary: oklch(0.64 0.17 36.44)`（亮暗同值）、浅灰蓝背景 `--background: oklch(0.94 0 236.5)`、灰蓝侧边栏 `--sidebar` 与常规柔和阴影；`.dark` 块给出暗色变量。

**协作**：同 brutalist，由 `globals.css` 引入并被生成脚本读取。

### src/styles/flag-icons/flags.css

**用途**：国旗图标样式表，1068 行。首条规则为 `[class*=" flag:"] / [class^="flag:"]` 设置行内块、等比 3:2 尺寸（高度取 CSS 变量 `--CountryFlagIcon-height`，默认 1em）；其后每个类形如 `.flag\:CN { background-image: url("data:image/svg+xml,...") }`，把国旗以 URL 编码 SVG 内联为背景图。

**关键导出/实现**：共 265 个地区类（`flag:AC` 起步、`flag:ZW` 结束，按 ISO 两位码排列），零外部请求依赖。当前在 `src` 源码中未检索到引用（`globals.css` 也未 import），属于备用样式资源；若页面使用 `flag:XX` 类名需在样式入口手动 `@import`。

**协作**：无直接代码引用；与 `public/` 静态资源同属视觉资源层。

### src/config/app-config.ts

**用途**：应用级静态元信息，供布局 meta 与侧边栏展示。

**关键导出/实现**：导入 `package.json` 取 `version`，计算当前年份后导出 `APP_CONFIG = { name: "ARTEX", version, copyright: "© <year>, ARTEX.", meta: { title: "ARTEX — 自主渗透测试控制台", description: "LLM 驱动的自主渗透测试系统控制台" } }`。

**协作**：`app/layout.tsx` 用于 `metadata.title/description`；`app-sidebar.tsx` 用于名称/版本/版权展示。`resolveJsonModule` 支持 JSON 导入（见 `tsconfig.json`）。

### src/navigation/sidebar/sidebar-items.ts

**用途**：侧边栏导航的唯一数据源，声明两个分组、共 21 个页面入口；类型支持二级子菜单、徽章、禁用与新窗口打开。

**关键导出/实现**：类型 `NavBadge`、`NavSubItem`、`NavMainLinkItem / NavMainParentItem / NavMainItem`、`NavGroup`；`sidebarItems`：
- 分组 1 "功能"：dashboard 仪表盘 `/dashboard`、chat 对话 `/chat`、tasks 任务 `/function/tasks`、findings 发现 `/function/findings`、traffic 流量 `/function/traffic`、commands 工具执行 `/function/commands`、llm-records LLM 录制 `/function/llm-records`、assets 资产 `/function/assets`、sync 资产同步 `/function/sync`、workspace 工作空间 `/function/workspace`。
- 分组 2 "系统"：llm、agents、mcp、skills、tools、notify 通知推送、intercept 拦截规则、asset-intercept 资产拦截、approvals 审批记录、logs 日志、settings 系统配置（路径均在 `/system/*`）。
- 图标全部来自 `lucide-react`（LayoutDashboard、MessageSquare、Target、Bug、Activity、Terminal、Radio、Network、FolderSync、FolderOpen、Brain、Bot、Plug、Sparkles、Wrench、BellRing、ShieldAlert、Ban、ClipboardList、ScrollText、Settings2）。

**协作**：`app-sidebar.tsx`、`nav-main.tsx`、`search-dialog.tsx` 消费该结构做渲染与命令面板搜索。

### src/proxy.ts

**用途**：Next.js 16 的 Proxy（原 middleware，文件用 `proxy` 导出名）实现登录守卫。

**关键导出/实现**：`AUTH_PAGES = ["/login", "/setup"]`；`proxy(request)`：`NEXT_PUBLIC_MOCK === "1"` 时直接放行；读取 Cookie `artex_token`；无 token 且访问非登录/初始化页 → 重定向 `/login`；有 token 且访问登录/初始化页 → 重定向 `/function/tasks`；否则放行。`config.matcher` 排除 `_next/static`、`_next/image`、`favicon.ico`、`api/` 以及常见图片/字体后缀，避免无谓执行。

**协作**：依赖 `auth.ts` 写入的同名 Cookie；运行时在 Node/Edge 中间层读取 `process.env.NEXT_PUBLIC_MOCK`（静态导出时不会运行，静态导出场景依赖客户端/后端兜底）。

### src/proxy.disabled.ts

**用途**：Next 脚手架自带的代理模板文件，当前未启用（文件名带 `.disabled`），注释说明重命名为 `proxy.ts` 即可启用。

**关键导出/实现**：`proxy(_req)` 仅 `NextResponse.next()`（示例注释展示了登录后重定向到 dashboard 的写法）；`config.matcher = "/:path*"` 匹配全部路由。

**协作**：无；保留作参考。真正生效的是 `src/proxy.ts`。

### package.json

**用途**：`artex-web` 工程清单（v2.2.0，private）。

**关键导出/实现**：
- `scripts`：`dev`（next dev）、`build`（next build）、`build:static`（`NEXT_EXPORT=1 next build` 产出静态目录）、`start`（next start）、`lint`（biome lint）、`format`（biome format --write）、`check`（biome check）、`check:fix`（biome check --write）、`prepare`（husky 安装钩子）、`generate:presets`（ts-node 跑主题预设生成脚本，使用 `tsconfig.scripts.json`）。无 test 脚本（`.test.mjs` 需 `node --test` 手动执行）。
- `lint-staged`：对 `*.{js,ts,jsx,tsx}` 执行 `biome check --write --no-errors-on-unmatched`。
- `dependencies` 要点：Next 16.2 + React 19.2；状态 zustand 5；数据/表单 zod 4、react-hook-form、@tanstack/react-table；图可视化 @antv/g6、@antv/graphin、@xyflow/react、recharts、d3-geo + topojson-client（地图）；UI 基座 radix-ui、@base-ui/react、shadcn、lucide-react、sonner、vaul、cmdk、embla-carousel-react、react-day-picker、@fullcalendar/react、react-resizable-panels、class-variance-authority、clsx、tailwind-merge；日期 date-fns、temporal-polyfill；Markdown react-markdown + remark-gfm；拖拽 @dnd-kit/*；图标 simple-icons、geist 字体；next-themes。
- `devDependencies` 要点：@biomejs/biome 2.5.1、tailwindcss 4 / @tailwindcss/postcss、tw-animate-css、typescript 5.9、ts-node、babel-plugin-react-compiler、husky 9、lint-staged 16、@types/*。

**协作**：被 `app-config.ts`（版本号）、`next.config.mjs`（运行环境）、Husky 与 CI 读取；依赖变更需同步 `package-lock.json`。

### package-lock.json

**用途**：npm 依赖锁文件，`lockfileVersion: 3`，与 `package.json` 同版本（artex-web 2.2.0），固定全部直接与传递依赖的解析版本与完整性哈希。

**关键导出/实现**：纯生成文件，包含根包依赖声明与 `node_modules/*` 条目；勿手工编辑，通过 `npm install` 更新。

**协作**：保证团队/构建环境依赖一致；`next.config.mjs` 特别设置了 `turbopack.root` 以避免父目录 lockfile 干扰根推断。

### next.config.mjs

**用途**：Next.js 构建与运行配置，按环境变量分三种形态：静态导出、Mock 演示、开发反代。

**关键导出/实现**：
- 顶部读取 `NEXT_EXPORT === "1"` 与 `NEXT_PUBLIC_MOCK === "1"`。
- 公共项：`turbopack.root` 固定为 `web/`；`reactCompiler: true`；`allowedDevOrigins: ["*.*.*.*"]`（放开局域网任意 IPv4 访问 dev/HMR，注释说明 Next 禁止裸 `*`）；`compiler.removeConsole` 在生产移除 console。
- 三态条件配置：`isExport` → `output: "export"`、`images.unoptimized`、`trailingSlash: true`（每个路由生成 `<route>/index.html`，可放进 nginx/Go 静态目录）；否则 `isMock` → 仅关闭图片优化；否则（开发）→ `rewrites()` 把 `/api/:path*` 反代到 `AUTOPENTEST_API ?? "http://localhost:8787"`。
- 注释还说明了静态导出产物为 `web/out`，以及开发时不设 `NEXT_EXPORT` 以保留反代与热更新。

**协作**：`package.json` 的 `build:static` 注入 `NEXT_EXPORT`；后端地址由部署环境变量 `AUTOPENTEST_API` 控制；SSE 在开发环境绕开此 rewrite（见 `api.ts` 的 `sseUrl`）。

### tsconfig.json

**用途**：TypeScript 编译/类型检查配置，供 Next 与编辑器使用。

**关键导出/实现**：`target: ES2017`、`lib: [dom, dom.iterable, esnext]`、`allowJs`、`skipLibCheck`、`strict`、`noEmit`、`esModuleInterop`、`module: esnext`、`moduleResolution: bundler`、`resolveJsonModule`（支持 `app-config.ts` 导入 `package.json`）、`isolatedModules`、`jsx: react-jsx`、`incremental`；`plugins: [{ name: "next" }]`；`paths: { "@/*": ["./src/*"] }`；`include` 含 `next-env.d.ts` 与 `.next/types`、`.next/dev/types`；排除 `node_modules`。

**协作**：全工程路径别名 `@/` 的来源；`tsconfig.scripts.json` 继承之。

### tsconfig.scripts.json

**用途**：`ts-node` 运行 `src/scripts/*.ts` 时使用的专用配置，避免与 Next 的 ESNext 模块解析冲突。

**关键导出/实现**：`extends: "./tsconfig.json"`，覆盖 `module: "CommonJS"`、`moduleResolution: "node"`，`include: ["src/scripts/**/*.ts"]`（`theme-boot.tsx` 不在其中，仅 `generate-theme-presets.ts` 使用）。

**协作**：`package.json` 的 `generate:presets` 通过 `-P tsconfig.scripts.json` 引用。

### biome.json

**用途**：Biome 2.5.1 的统一格式化、静态检查与导入排序配置，替代 ESLint + Prettier。

**关键导出/实现**：启用 gitignore 感知；`assist.actions.source.organizeImports` 按 react → next → 第三方包 → `@/` 别名 → 相对路径分组并插入空行；`files.includes` 忽略 `.github`、`.husky`、`node_modules`、`.next`、`dist`、`out`、`src/components/ui`、`src/components/calendar`（生成/外部组件不检查）；formatter 2 空格、LF、行长 120、双引号、尾逗号 all、分号 always；linter 用 recommended 预设并强化：`noUndeclaredVariables / noNestedComponentDefinitions / noUndeclaredDependencies / noFloatingPromises / noMisusedPromises / noImportCycles / useNullishCoalescing / noParameterAssign / useFilenamingConvention` 为 error，`useSortedClasses` 为 on，`noImgElement / noNestedTernary / noArrayIndexKey` 为 warn，`noUnknownAtRules` 与 `noImportantStyles` 关闭；启用 next 与 react 领域规则；CSS 解析器开启 `tailwindDirectives`。

**协作**：`npm run lint/format/check`、lint-staged 与 pre-commit 均调用；`theme-boot.tsx`、`cookie.client.ts` 等文件中的 `biome-ignore` 注释针对此配置。

### components.json

**用途**：shadcn CLI 配置，决定后续添加 UI 组件的风格与路径。

**关键导出/实现**：`$schema` 指向 shadcn schema；`style: "radix-nova"`、`rsc: true`、`tsx: true`；Tailwind 无 config 文件（v4 CSS-first），`css: "src/app/globals.css"`、`baseColor: "neutral"`、`cssVariables: true`、无前缀；`iconLibrary: "lucide"`；`rtl: false`；别名 `components → @/components`、`ui → @/components/ui`、`utils → @/lib/utils`、`lib → @/lib`、`hooks → @/hooks`；`menuColor: default`、`menuAccent: subtle`、`registries` 为空。

**协作**：新增 `components/ui/*` 时由 shadcn CLI 读取；与 `biome.json` 中忽略 `src/components/ui` 相呼应。

### postcss.config.mjs

**用途**：PostCSS 配置，唯一插件为 Tailwind CSS v4 的 `@tailwindcss/postcss`。

**关键导出/实现**：默认导出 `{ plugins: { "@tailwindcss/postcss": {} } }`；Tailwind v4 无需 `tailwind.config`，主题与内容扫描由 `globals.css` 的 `@import "tailwindcss"` 与 `@theme inline` 驱动。

**协作**：Next 构建自动加载；与 `components.json` 的 `tailwind.config: ""` 一致。

### .gitignore

**用途**：`web/` 子工程的 Git 忽略清单。

**关键导出/实现**：忽略 `/node_modules`、`.pnp*`、`/coverage`、`/.next/`、`/out/`（静态导出产物）、`/build`、`.DS_Store`、`*.pem`、`*.sh`、npm/yarn 调试日志、`.env*.local`、`.vercel`、`*.tsbuildinfo`、`next-env.d.ts`。

**协作**：Biome 的 `vcs.useIgnoreFile` 也读取它；仓库根另有自己的 `.gitignore`。

### .husky/pre-commit

**用途**：Git pre-commit 钩子脚本（3 行，无 shebang，由 husky 9 执行）。

**关键导出/实现**：依次运行 `npm run generate:presets`（重新扫描 CSS 预设生成 `theme.ts`）、`git add src/lib/preferences/theme.ts`（把生成结果纳入本次提交）、`npm exec -- lint-staged`（对暂存的前端文件跑 `biome check --write`）。

**协作**：依赖 `package.json` 的 `prepare: husky` 安装；脚本源码中的注释提到 generate 步骤原本由 Husky pre-push 自动化。

### LICENSE

**用途**：MIT 许可证全文。

**关键导出/实现**：标准 MIT 文本，版权声明为 `Copyright (c) 2024 Mohammed Arham Khan`（源自上游前端模板作者），允许使用、复制、修改、合并、发布等，附带免责声明。

**协作**：随仓库分发；说明前端模板的许可来源。

### media/dashboard.png

**用途**：`web/media/dashboard.png` 是仪表盘界面截图（约 1.2 MB PNG），用于仓库/文档展示产品外观；`web/src` 与 `README.md` 当前均未直接引用它（README 引用的是根目录 `screenshots/dashboard.png`），属于媒体素材归档。

**协作**：与 `public/` 不同，`media/` 不会被打包进 Next 产物。

### public/logo.png

**用途**：应用 Logo 位图（约 480 KB），通过 `/logo.png` 绝对路径访问。被登录页（`app/(auth)/login/page.tsx`，以 `brightness-0 invert` 反白展示）、初始化页（`app/(auth)/setup/page.tsx`）和侧边栏（`app-sidebar.tsx`，40×40）引用。

**协作**：置于 `public/` 下由 Next 静态托管；`next.config.mjs` 在导出/Mock 模式关闭图片优化，故以 `<img>` 直接引用。

### public/logo.svg

**用途**：应用 Logo 矢量版（约 62 KB SVG），供需要无损缩放的场景或外部文档使用；当前源码中未见直接引用，与 `logo.png` 同源。

**协作**：`public/` 静态资源；`proxy.ts` 的 matcher 排除 `svg` 后缀，不经登录守卫。

---

## 工程配置说明

### package.json（脚本与依赖要点）

- 开发/生产命令：`npm run dev`（开发，含 `/api` 反代与 HMR）；`npm run build`（常规构建）；`npm run build:static`（`NEXT_EXPORT=1 next build`，产物 `web/out`，供 nginx 或 Go 后端同源托管）；`npm start`（Node 运行构建产物）。
- 质量命令：`lint` / `format` / `check` / `check:fix` 均走 Biome；`generate:presets` 走 ts-node（`tsconfig.scripts.json`，CommonJS）。
- 安装钩子：`prepare: husky` 在 `npm install` 后启用 `.husky/pre-commit`；`lint-staged` 只对暂存的 js/ts/jsx/tsx 执行 `biome check --write`。
- 核心依赖格局：Next 16 App Router + React 19（启用 React Compiler）+ Tailwind v4 + shadcn/Radix；状态仅用 zustand（无 Redux/React Query，数据获取全部通过 `api.*` 手动调用）；图表与图形使用 G2/G6/Graphin/xyflow/recharts/d3-geo；无独立测试框架，单测依赖 Node 自带 `node:test`。

### next.config.mjs

- 三态由环境变量驱动：`NEXT_EXPORT=1` → `output: "export"` + `images.unoptimized` + `trailingSlash`，产出纯静态 `out/`（无 Node 运行时，故偏好持久化退化为客户端 Cookie）；`NEXT_PUBLIC_MOCK=1` → 同样关闭图片优化但不配置 `/api` 反代（Vercel 演示）；二者皆否则为开发模式，`/api/:path*` rewrite 到 `AUTOPENTEST_API`（默认 `http://localhost:8787`）。
- 公共项：`turbopack.root` 限定工程根；`reactCompiler: true`；`allowedDevOrigins: ["*.*.*.*"]` 允许局域网任意 IPv4 访问 HMR；生产移除 `console`。
- 与 `api.ts` 的约定：普通请求走 `/api` 前缀（依赖此 rewrite 或同源后端）；SSE 开发期直连 8787，避免 Next 反代缓冲流。

### tsconfig.json / tsconfig.scripts.json

- `strict` + `moduleResolution: bundler`，路径别名 `@/* → src/*`，`resolveJsonModule` 支持读取 `package.json`；`noEmit`（Next 负责编译，tsc 仅类型检查）；include 纳入 `.next/types` 与 `.next/dev/types`。
- `tsconfig.scripts.json` 仅服务 ts-node：CommonJS 模块 + node 解析，include 限定 `src/scripts/**/*.ts`。

### biome.json

- 格式化：2 空格、LF、120 列、双引号、分号、尾逗号 all；导入分组顺序 react → next → 依赖 → `@/` → 相对路径。
- 检查：recommended + next/react 领域规则，额外把未声明变量/依赖、浮空 Promise、导入环、`noParameterAssign`、`useFilenamingConvention`、`noCommonJs` 等设为 error；对 `components/ui`、`components/calendar` 与构建产物目录整体忽略；CSS 支持 Tailwind 指令。

### postcss.config.mjs

- 仅 `@tailwindcss/postcss`（Tailwind v4）；无 `tailwind.config.js`，主题变量与预设由 `src/app/globals.css` 的 `@import "tailwindcss"`、`@theme inline` 及 `@import "../styles/presets/*.css"` 定义。

### components.json

- shadcn 风格 `radix-nova`、RSC + TSX、无 Tailwind 配置文件、`baseColor: neutral`、启用 CSS 变量、图标库 lucide；别名指向 `@/components`、`@/components/ui`、`@/lib/utils`、`@/lib`、`@/hooks`。新增 UI 组件时按此路径落盘。

### Husky 与 lint-staged

- `.husky/pre-commit` 三步：`generate:presets` 刷新主题元数据 → `git add src/lib/preferences/theme.ts` → `lint-staged` 修复暂存文件格式与可自动修复的 lint 问题。
- 意味着修改 `src/styles/presets/*.css` 后提交会自动同步 `theme.ts`；若本地未执行 `npm install`（未安装 husky 钩子）则需手动 `npm run generate:presets`。

### 构建期与运行期环境变量一览

| 变量 | 读取方 | 作用 |
| --- | --- | --- |
| `NEXT_EXPORT=1` | `next.config.mjs` | 静态导出到 `web/out`，关闭图片优化与 `/api` 反代 |
| `NEXT_PUBLIC_MOCK=1` | `next.config.mjs`、`mock/enabled.ts`、`auth.ts`、`proxy.ts`、部分页面 | 整站 Mock 演示：HTTP 短路到 `mockHandle`、免登录 |
| `AUTOPENTEST_API` | `next.config.mjs` | 开发期 `/api` 反代目标，默认 `http://localhost:8787` |
| `NEXT_PUBLIC_SSE_BASE` | `api.ts` 的 `sseUrl` | 覆盖 SSE 基地址（设为空串强制同源） |
| `NODE_ENV` | `next.config.mjs`、`api.ts`、`local-storage.client.ts` | 生产移除 console、SSE 默认基地址、错误日志开关 |
