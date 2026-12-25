# web 页面与业务组件文件说明

> 范围：`web/src/app/**`（全部页面、布局、样式）与 `web/src/components/**`（`ui/` 之外的业务组件，含 `components/calendar`）。  
> 前端技术栈：Next.js 16 App Router + React 19 + TypeScript + Tailwind CSS v4 + shadcn/ui（部分组件换用 `@base-ui/react` / `radix-ui`）+ Zustand（偏好设置）+ Recharts + `@xyflow/react`（探索图）+ `@antv/g6`（资产覆盖图）+ `@dnd-kit/core`（任务分类拖拽）。  
> 全部页面均为 `"use client"`，通过 `output: "export"` 静态导出后经 `go:embed` 内嵌进 Go 二进制；客户端写死请求 `/api/*`（见 `web/src/lib/api.ts`），`/function/tasks/detail`、`/function/findings/detail`、`/system/agents/detail` 等详情页用查询参数（`?id=`、`?key=`）传参，因此均包在 `<React.Suspense>` 中以配合 `useSearchParams`。

---

## 目录职责概述

### 1. 路由分组（App Router）

| 分组/文件 | 作用 |
| --- | --- |
| `app/layout.tsx` | 根布局：`<html>` 上挂主题/布局偏好 `data-*` 属性、注入 `ThemeBootScript` 防闪烁、挂 `TooltipProvider`、`PreferencesStoreProvider`（Zustand）与 `Toaster`（sonner），引入 `globals.css`。 |
| `app/globals.css` | Tailwind v4 入口 + shadcn 主题变量（浅色/深色 oklch 色板、chart 色、sidebar 色）+ 3 套主题预设 + 字体切换工具类 + 打印样式（`[data-print-root]` 只打印报告纸面）。 |
| `app/not-found.tsx` | 404 页，引导回 `/function/tasks`。 |
| `app/(auth)/layout.tsx` | 认证分组布局，纯透传 `children`。 |
| `app/(auth)/login/page.tsx`、`setup/page.tsx` | 登录页（含《使用须知》弹窗）与首次初始化密码页。 |
| `app/(external)/page.tsx` | 根路径 `/`，`redirect("/function/tasks")`。 |
| `app/(main)/layout.tsx` | 主界面外壳：客户端登录守卫（无 token 跳 `/login`）、读取 cookie 偏好、`SidebarProvider` + `AppSidebar` + `SidebarInset` + `MainContent`。 |
| `app/(main)/_components/**` | 主壳私有组件：顶栏内容、更新提示徽标、整套侧边栏（导航、搜索、账号、主题、布局设置等）。 |
| `app/(main)/chat`、`dashboard` | 对话页与总览仪表盘。 |
| `app/(main)/function/**` | “功能”域：任务（列表 + 详情 10 个 Tab）、发现（列表/详情/资产树/表格）、资产、资产同步、工作空间、工具执行记录、LLM 录制、流量。列表页由 `MainContent` 套全局顶栏，任务详情页被识别为 full-bleed 自带头部。 |
| `app/(main)/system/**` | “系统”域：LLM 配置与重试策略、Agent 管理/编辑、MCP、Skill、工具、通知推送、拦截规则与模型判定、资产拦截、审批记录、日志、系统配置（含版本更新）。 |
| `app/(main)/function/*/_components`、`_tabs`、`system/*/_components` | 仅被所属页面引用的私有子组件（Next.js 下划线前缀目录不参与路由）。 |

### 2. 静态导出带来的约定

- 认证不再依赖 Next middleware：`(main)/layout.tsx` 用 `auth.getToken()`（localStorage）做客户端守卫；`proxy.ts`/cookie 只做兜底重定向，守卫清除 token 时同步清 cookie，避免 `/login` 与主界面互相弹跳。
- 所有列表/详情交互完全客户端化：数据通过 `web/src/lib/api.ts` 的 `api.*` 函数（`fetch` + JWT Bearer）拉取；实时流用 `EventSource`（`sseUrl()`：任务会话、系统日志、更新进度）。
- 列表页普遍采用轮询（2s–20s 不等）而非 WebSocket；表格分页、筛选偏好部分持久化在 localStorage（`sort-preference.ts`、`local-storage.client.ts`）。

### 3. 页面与业务组件的分工

- **页面（`app/**/page.tsx`）**：负责路由落地、数据加载/轮询、筛选与分页状态、页面级弹窗/抽屉编排；体量大的页面把子功能拆到 `_components` / `_tabs`。
- **业务组件（`components/*.tsx`）**：跨页面复用的交互单元，例如对话/任务共用的 `transcript`（活动流渲染）、`mention-textarea`（@ 提及）、`side-question-workspace`（/btw 旁路提问）、`exploration-graph`（探索链路图）、`approval-records`（审批记录/审批 Tab）、`agent-editor`（Agent 编辑器）、`task-template-controls`（任务模板）、`finding-*`（漏洞复测/流量证据）、`traffic-*`（流量证据查看/挑选）。
- **通用 UI（`components/ui/**`）**：shadcn 风格原子组件；本仓库自研/非 shadcn 的若干件（`sortable-head`、`spinner`、`combobox`、`empty`、`field`、`item`、`input-group`、`native-select`、`message`/`bubble`/`attachment`/`marker`/`message-scroller`、`kbd`、`direction`）在文末单列简表。

---

## 路由与页面对照表

> 静态导出开启 `trailingSlash`，实际构建产物带尾斜杠；下表按源码路径书写。

| 路由路径 | 页面文件（`web/src/` 下） | 主要功能 | 主要依赖的 API / 组件 |
| --- | --- | --- | --- |
| `/` | `app/(external)/page.tsx` | 重定向到 `/function/tasks` | `next/navigation.redirect` |
| `/login` | `app/(auth)/login/page.tsx` | 密码登录、已登录自动跳转、未初始化跳 `/setup`、强制滚动阅读《使用须知》并勾选同意 | `api.authStatus`、`api.login`、`auth`、`Dialog`/`Checkbox` |
| `/setup` | `app/(auth)/setup/page.tsx` | 首次初始化密码（两次确认、≥8 位）；后端不可用时关闭入口防覆盖 | `api.authStatus`、`api.initPassword`、`auth` |
| `/chat` | `app/(main)/chat/page.tsx` | 多 Agent 对话：左栏按 Agent 分组的会话列表（置顶/重命名/多选删除/运行中标记）、草稿态新建会话、对话视图（实时轮询、附件上传、@ 提及、旁路提问、Todo 弹层、审批定位、LLM 配置切换） | `api.conversations*`、`api.sendConversationMessage`、`api.conversationMessages/History`、`api.chatUpload`、`api.chatMentions`、`api.llmProfiles`、`Transcript`、`MentionTextarea`、`SideQuestionWorkspace`、`ApprovalExecutionFocus` |
| `/dashboard` | `app/(main)/dashboard/page.tsx` | 全局总览：任务/漏洞/资产/流量/Token/待审批等 KPI、每日 Token 柱状图（Recharts）、按 LLM 配置分桶的用量、活动流、系统状态 | `api.tasks`(5s)、`api.findings`、`api.stats`、`api.activity`、`api.tokenStats`、`api.usageStats`、`api.traffic`、`api.assetCounts`、`api.interceptPending` 等 |
| `/function/tasks` | `app/(main)/function/tasks/page.tsx` | 任务列表：当前/已归档 Tab、搜索/状态/分类筛选、排序、固定/重命名/暂停恢复/归档/删除（单删与批删、多种清理选项）、拖拽分类管理、任务模板、并发设置、新建任务抽屉（上传文件、来源任务、关联企业、LLM 链、任务级拦截规则、高级参数） | `api.tasks`(10s)、`api.controlTask(sBatch)`、`api.deleteTask`、`api.pinTask`、`api.renameTask`、`api.taskCategories*`、`api.createTask`、`api.chatUpload`、`api.taskArchives*`、`TaskTemplateControls`、`TaskLLMProfileChain`、`AssetInterceptRulesEditor`、`@dnd-kit/core` |
| `/function/tasks/detail?id=` | `app/(main)/function/tasks/detail/page.tsx` | 任务详情外壳：标题/目标、任务 LLM 配置链 Popover、暂停/恢复、归档、10 个 Tab（会话/总览/探索链路/播报板/发现/复测/测试资产/资产覆盖图/拦截审批/报告），拦截审批 Tab 带待审数角标 | `api.task`、`api.stats`、`api.controlTask`、`api.archiveTask`、`api.updateTaskLLMProfiles`、`api.interceptTask`、`_tabs/*` |
| `/function/findings` | `app/(main)/function/findings/page.tsx` | 发现列表：平铺/按任务分组/按资产树三种视图，严重等级/状态/漏洞类型/任务/排序/全文筛选，统计卡，展开行看报告并内联编辑、改状态、复测、深化、删除，批量勾选导出（md/zip/csv/json × 当前筛选/全部/已选） | `api.findingsPage`、`api.findingGroups`、`api.findingAssetTree`、`api.findingStats`、`api.activeFindingRetests`、`api.updateFinding`、`api.exportFindings`、`FindingsTable`、`AssetTree`、`FindingRetestDialog` |
| `/function/findings/detail?id=&context_task=` | `app/(main)/function/findings/detail/page.tsx` | 漏洞详情：概览（摘要、复测面板、证据/PoC、流量证据面板、Markdown 详细报告、状态侧栏可改严重等级/处理状态）与链路图 Tab | `api.getFinding`、`api.setFindingSeverity/Status`、`FindingRetestPanel`、`FindingTrafficPanel`、`FindingLineageView` |
| `/function/assets` | `app/(main)/function/assets/page.tsx` | 全局资产：企业/根域名/IP/子域名/应用/服务/接口 Tab，DSL 搜索、分页、资产卡片、批量删除；企业新增/SweetScope 范围编辑/追加/删除 | `api.companies`、`api.assetCounts`、`api.assets`、`api.searchAssets`、`api.deleteAssets`、`api.createCompany/updateCompanyScope/addCompanyScope/deleteCompany`、`AssetDslSearch`、`ScopeTextEditor` |
| `/function/sync` | `app/(main)/function/sync/page.tsx` | 资产同步（ScopeSentry）：数据源状态卡（URL/API Key/启用）、按项目或任务维度勾选并选择资产类型执行同步 | `api.ssStatus`、`api.ssDatasource`、`api.ssProjects`、`api.ssTasks`、`api.ssSync` |
| `/function/workspace` | `app/(main)/function/workspace/page.tsx` | 工作空间文件管理：面包屑目录浏览、文件编辑抽屉（保存/下载）、新建文件夹、上传、删除 | `api.workspaceList/Read/Write/Mkdir/Delete/Upload/Download` |
| `/function/commands` | `app/(main)/function/commands/page.tsx` | 工具执行记录：分页/搜索/任务筛选表格、右滑详情 Sheet、工具调用次数统计弹窗 | `api.commands`、`api.commandStats` |
| `/function/llm-records` | `app/(main)/function/llm-records/page.tsx` | LLM 请求录制：录制开关、会话/模型筛选列表、Burp 式左右分栏详情（归一化视图 / HTTP 原文视图）、按任务清空 | `api.llmRecords`、`api.llmRecordDetail`、`api.setSettings({llm_record})`、`api.llmTasks`、`api.llmRecordsDeleteTask` |
| `/function/traffic` | `app/(main)/function/traffic/page.tsx` | 流量台：按 host/方法/关键词/响应体/路径/状态类/大小筛选，服务端排序，分页自动刷新（仅首页），请求响应详情 Sheet，勾选流量关联到漏洞，按宿主/筛选/全部删除 | `api.traffic`、`api.trafficExchange`、`api.trafficHosts`、`api.trafficDeleteHost(s)/All`、`HttpCodeBlock`、`SortableHead`、`LinkTrafficDialog` |
| `/system/llm` | `app/(main)/system/llm/page.tsx` | LLM 配置卡片（健康/熔断状态）、新增/编辑配置抽屉（OpenAI/Anthropic/Responses 格式、思考/推理强度、输出上限字段等）、模型拉取测试、轮询池抽屉、重试策略 Tab | `api.llmProfiles`、`api.saveLLMProfile/deleteLLMProfile/activateLLMProfile`、`api.llmPool/resetLLMPool`、`api.fetchLLMModels`、`api.testLLM`、`_components/retry` |
| `/system/agents` | `app/(main)/system/agents/page.tsx` | Agent 网格卡片（内置/自定义/停用角标、MCP/Skill/工具计数），新建 Agent 弹窗，点击打开抽屉内 `AgentEditor`，自定义 Agent 删除 | `api.agents`、`api.createAgent`、`api.deleteAgent`、`AgentEditor` |
| `/system/agents/detail?key=` | `app/(main)/system/agents/detail/page.tsx` | Agent 编辑深链页，整页复用 `AgentEditor` | `AgentEditor`、`useSearchParams` |
| `/system/mcp` | `app/(main)/system/mcp/page.tsx` | MCP 服务器管理：列表/新增/编辑抽屉（stdio/http/sse、args、env、TLS insecure）、工具列表与刷新、启停、按 Agent 可见性 | `api.mcpServers`、`api.saveMcpServer`、`api.deleteMcpServer`、`api.mcpTools`、`api.refreshMcpServer`、`api.resourceVisibility`、`api.toggleVisibility` |
| `/system/skills` | `app/(main)/system/skills/page.tsx` | Skill 库：文件树浏览/新建/删除/上传 zip、文件内容编辑、基础信息与调用统计、MCP 绑定、Agent 可见性、缺失 Skill 提示 | `api.skills`、`api.createSkill`、`api.uploadSkill`、`api.deleteSkill`、`api.skillFiles/readSkillFile/writeSkillFile/deleteSkillPath`、`api.skillUsage`、`api.missingSkills`、`api.skillVisibility/toggleSkillVisibility` |
| `/system/tools` | `app/(main)/system/tools/page.tsx` | 工具管理：系统工具/自定义工具两 Tab；系统工具抽屉编辑描述/参数 schema/绑定 Agent/启用；自定义工具（脚本/模板/HTTP）新建、编辑、删除与试运行 | `api.tools`、`api.saveTool`、`api.resetTool`、`api.createCustomTool/updateCustomTool/deleteCustomTool/testCustomTool`、`api.agents` |
| `/system/notify` | `app/(main)/system/notify/page.tsx` | 通知推送：全局开关与去抖/摘要间隔、渠道（钉钉/飞书/企微/Webhook/Telegram/邮件）增删改测、过滤条件（最低级别/漏洞类型/任务/资产/状态变化）、投递记录与重发 | `api.notifyMeta`、`api.notifyChannels/Create/Update/Delete/TestChannel`、`api.notifyDeliveries`、`api.notifyRetryDelivery`、`_components/*` |
| `/system/intercept` | `app/(main)/system/intercept/page.tsx` | 拦截规则：规则 CRUD（匹配目标 tool_name/tool_input、string/regex、动作 allow/deny/ask、超时策略）、模型判定（Judge）配置与用量统计、启用拦截工具范围 | `api.interceptRules*`、`api.interceptGetJudgeConfig/SetJudgeConfig/JudgeUsage`、`api.interceptGetToolConfig/SetToolConfig`、`api.tools`、`api.llmProfiles` |
| `/system/intercept/assets` | `app/(main)/system/intercept/assets/page.tsx` | 资产拦截规则：精确/模糊域名、IP、URL 与 CIDR 的拦截/允许规则列表、抽屉表单、启停 | `api.assetInterceptRules`、`api.createAssetInterceptRule/update/delete/toggle` |
| `/system/intercept/approvals` | `app/(main)/system/intercept/approvals/page.tsx` | 全局审批记录页，直接渲染 `ApprovalRecords` | `ApprovalRecords` |
| `/system/logs` | `app/(main)/system/logs/page.tsx` | 系统日志：SSE 实时尾随、级别/文本过滤、暂停/清空、向上加载历史 | `sseUrl("/api/logs/stream")`、`fetch("/api/logs/history")` |
| `/system/settings` | `app/(main)/system/settings/page.tsx` | 系统配置：流量捕获、Agent 自动绑定流量、全局代理、操作约束注入范围、实验功能（noa 压缩）、Web 搜索（后端/Key/代理/测试）、Python 解释器、工作并发、发送键位、版本与更新卡片 | `api.settings`、`api.setSettings`、`api.testWebSearch`、`api.detectPython`、`UpdateCard` |
| 任意未匹配路径 | `app/not-found.tsx` | 404 提示并返回任务页 | `next/link` |

---

## 文件清单速查

> 行数由 `Get-ChildItem … | Get-Content … .Count` 统计（含空行；`icon.png` 为二进制资源，行数无实际意义）。

### app/**

| 文件 | 行数 | 一句话用途 |
| --- | ---: | --- |
| `app/favicon.ico` | 4 | 站点 favicon（Next 资源）。 |
| `app/icon.png` | 2486 | 站点图标/应用标识（静态资源）。 |
| `app/globals.css` | 284 | Tailwind v4 与主题变量、字体、打印样式全局表。 |
| `app/layout.tsx` | 55 | 根布局：主题属性、Provider、Toaster。 |
| `app/not-found.tsx` | 17 | 404 页面。 |
| `app/(auth)/layout.tsx` | 5 | 认证分组透传布局。 |
| `app/(auth)/login/page.tsx` | 313 | 登录页（含使用须知弹窗）。 |
| `app/(auth)/setup/page.tsx` | 128 | 首次初始化密码页。 |
| `app/(external)/page.tsx` | 6 | 根路径重定向到任务列表。 |
| `app/(main)/layout.tsx` | 86 | 主界面外壳与客户端登录守卫。 |
| `app/(main)/chat/page.tsx` | 1569 | 多 Agent 对话页。 |
| `app/(main)/dashboard/page.tsx` | 1211 | 全局总览仪表盘。 |
| `app/(main)/function/assets/page.tsx` | 1216 | 全局资产页（企业/各类资产/范围管理）。 |
| `app/(main)/function/commands/page.tsx` | 392 | 工具执行记录页。 |
| `app/(main)/function/findings/page.tsx` | 1263 | 发现列表页（三视图/导出/复测深化）。 |
| `app/(main)/function/findings/detail/lineage.tsx` | 51 | 漏洞链路图视图（包装 ExplorationGraph）。 |
| `app/(main)/function/findings/detail/page.tsx` | 344 | 漏洞详情页（概览 + 链路图）。 |
| `app/(main)/function/findings/_components/asset-tree.tsx` | 380 | 发现页左侧资产树（折叠/搜索/路径）。 |
| `app/(main)/function/findings/_components/findings-table.tsx` | 454 | 发现表格（勾选/展开/内联编辑/操作）。 |
| `app/(main)/function/llm-records/page.tsx` | 580 | LLM 录制查看页。 |
| `app/(main)/function/sync/page.tsx` | 486 | 资产同步（ScopeSentry）页。 |
| `app/(main)/function/tasks/page.tsx` | 3417 | 任务列表页（含分类管理、模板、归档、新建）。 |
| `app/(main)/function/tasks/detail/page.tsx` | 462 | 任务详情外壳（头部控制 + 10 Tab）。 |
| `app/(main)/function/tasks/detail/_tabs/assets-tab.tsx` | 707 | 任务「测试资产」Tab。 |
| `app/(main)/function/tasks/detail/_tabs/broadcast-tab.tsx` | 734 | 任务「播报板」Tab（探索节点时间线）。 |
| `app/(main)/function/tasks/detail/_tabs/coverage-graph-tab.tsx` | 721 | 任务「资产覆盖图」Tab（G6 图谱）。 |
| `app/(main)/function/tasks/detail/_tabs/findings-tab.tsx` | 223 | 任务「发现」Tab。 |
| `app/(main)/function/tasks/detail/_tabs/graph-tab.tsx` | 55 | 任务「探索链路」Tab。 |
| `app/(main)/function/tasks/detail/_tabs/intercept-tab.tsx` | 7 | 任务「拦截审批」Tab。 |
| `app/(main)/function/tasks/detail/_tabs/overview-tab.tsx` | 1322 | 任务「总览」Tab（目标/约束/范围/用量/意图/拦截规则）。 |
| `app/(main)/function/tasks/detail/_tabs/report-tab.tsx` | 90 | 任务「报告」Tab（Markdown）。 |
| `app/(main)/function/tasks/detail/_tabs/retests-tab.tsx` | 168 | 任务「复测」Tab。 |
| `app/(main)/function/tasks/detail/_tabs/sessions-tab.tsx` | 2205 | 任务「会话」Tab（主 Agent/规划/Worker 控制台）。 |
| `app/(main)/function/traffic/page.tsx` | 830 | 流量台页。 |
| `app/(main)/function/workspace/page.tsx` | 364 | 工作空间文件管理页。 |
| `app/(main)/system/agents/page.tsx` | 283 | Agent 列表抽屉编辑页。 |
| `app/(main)/system/agents/detail/page.tsx` | 47 | Agent 编辑深链页。 |
| `app/(main)/system/intercept/page.tsx` | 985 | 拦截规则与模型判定配置页。 |
| `app/(main)/system/intercept/approvals/page.tsx` | 9 | 审批记录页（包装 ApprovalRecords）。 |
| `app/(main)/system/intercept/assets/page.tsx` | 352 | 资产拦截规则页。 |
| `app/(main)/system/llm/page.tsx` | 990 | LLM 配置与轮询页。 |
| `app/(main)/system/llm/_components/retry.tsx` | 339 | LLM 五层重试策略字段与面板。 |
| `app/(main)/system/logs/page.tsx` | 232 | 系统日志实时流页。 |
| `app/(main)/system/mcp/page.tsx` | 482 | MCP 服务器管理页。 |
| `app/(main)/system/notify/page.tsx` | 605 | 通知推送配置页。 |
| `app/(main)/system/notify/_components/channel-fields.ts` | 181 | 渠道字段表与配置值解析工具。 |
| `app/(main)/system/notify/_components/channel-form.tsx` | 153 | 渠道配置控件渲染与过滤摘要。 |
| `app/(main)/system/notify/_components/delivery-list.tsx` | 184 | 通知投递记录表。 |
| `app/(main)/system/notify/_components/stat-tile.tsx` | 21 | 统计磁贴与积压时长格式化。 |
| `app/(main)/system/settings/page.tsx` | 713 | 系统配置页。 |
| `app/(main)/system/settings/_components/update-card.tsx` | 314 | 版本检查与在线更新卡片。 |
| `app/(main)/system/skills/page.tsx` | 1127 | Skill 库管理与文件编辑页。 |
| `app/(main)/system/tools/page.tsx` | 843 | 工具管理页（系统/自定义）。 |
| `app/(main)/_components/main-content.tsx` | 83 | 全局顶栏 + 内容容器。 |
| `app/(main)/_components/update-badge.tsx` | 58 | 顶栏「新版本」徽标。 |
| `app/(main)/_components/sidebar/account-switcher.tsx` | 94 | 顶栏头像账号菜单（改密/登出）。 |
| `app/(main)/_components/sidebar/app-sidebar.tsx` | 64 | 侧边栏整体装配。 |
| `app/(main)/_components/sidebar/change-password-dialog.tsx` | 119 | 修改密码弹窗。 |
| `app/(main)/_components/sidebar/layout-controls.tsx` | 265 | 布局/主题/字体偏好 Popover。 |
| `app/(main)/_components/sidebar/nav-documents.tsx` | 83 | 侧边栏文档分组（模板遗留，未启用）。 |
| `app/(main)/_components/sidebar/nav-main.tsx` | 326 | 主导航渲染（分组/折叠/角标/待审轮询）。 |
| `app/(main)/_components/sidebar/nav-secondary.tsx` | 43 | 次级导航分组（模板遗留，未启用）。 |
| `app/(main)/_components/sidebar/nav-user.tsx` | 95 | 侧边栏底部用户菜单。 |
| `app/(main)/_components/sidebar/search-dialog.tsx` | 157 | ⌘J 命令面板式页面搜索。 |
| `app/(main)/_components/sidebar/sidebar-support-card.tsx` | 29 | 侧边栏底部支持卡片（当前未挂载）。 |
| `app/(main)/_components/sidebar/theme-switcher.tsx` | 35 | 顶栏主题循环切换按钮。 |

### components/（`ui/` 之外）

| 文件 | 行数 | 一句话用途 |
| --- | ---: | --- |
| `components/agent-editor.tsx` | 1159 | Agent 多 Tab 编辑器（提示词/收尾/MCP/Skill/Tools/触发器）。 |
| `components/approval-execution-focus.tsx` | 138 | 审批定位 hooks 与状态条（把 `?approval=` 解析到转写中的工具调用）。 |
| `components/approval-records.tsx` | 910 | 审批记录/待审队列表格与详情（含允许/拒绝、模型复核上下文）。 |
| `components/asset-dsl-search.tsx` | 383 | 资产 DSL 搜索框（字段/操作符补全提示）。 |
| `components/asset-intercept-rules-editor.tsx` | 103 | 资产拦截/允许规则受控多行编辑区。 |
| `components/copy-button.tsx` | 67 | 统一复制按钮（带成功态与降级）。 |
| `components/date-range-picker.tsx` | 60 | 日期范围选择器（模板遗留，未使用）。 |
| `components/exploration-graph.tsx` | 662 | 探索链路图（React Flow 画布、自动分层布局、节点详情）。 |
| `components/finding-retest-dialog.tsx` | 92 | 发起漏洞复测弹窗。 |
| `components/finding-retest-panel.tsx` | 187 | 漏洞复测记录面板（轮询、查看会话、发起复测）。 |
| `components/finding-traffic-panel.tsx` | 285 | 漏洞流量证据面板（绑定/编辑角色备注/排序/移除/预览）。 |
| `components/http-code-block.tsx` | 216 | HTTP 报文语法高亮展示块（请求行/头/JSON/HTML、换行、复制）。 |
| `components/link-traffic-dialog.tsx` | 163 | 选择漏洞并把勾选流量绑定过去。 |
| `components/markdown.tsx` | 59 | Markdown 渲染（react-markdown + GFM + Tailwind 样式）。 |
| `components/mention-textarea.tsx` | 353 | 支持 `@` 提及检索与选择的输入框。 |
| `components/scope-text-editor.tsx` | 78 | 企业资产范围文本编辑（自动识别域名/IP/CIDR/ICP/关键词）。 |
| `components/side-question-workspace.tsx` | 265 | 旁路提问（/btw）按钮、侧栏/抽屉与输入区。 |
| `components/simple-icon.tsx` | 30 | simple-icons SVG 图标渲染。 |
| `components/status-badge.tsx` | 40 | 状态/严重等级徽标与色调圆点。 |
| `components/table-pagination.tsx` | 125 | 表格分页条（页大小、总数、省略号页码）。 |
| `components/task-llm-profile-chain.tsx` | 223 | 任务 LLM 配置链编辑器（有序多选、当前项、备用标记）。 |
| `components/task-template-controls.tsx` | 537 | 任务模板选择/另存为/管理抽屉。 |
| `components/todo-popover.tsx` | 85 | 最近 TodoWrite 清单 Popover。 |
| `components/traffic-evidence-viewer.tsx` | 181 | 漏洞流量证据弹窗（请求/响应、分段加载、下载）。 |
| `components/traffic-picker-dialog.tsx` | 277 | 为漏洞挑选流量并绑定。 |
| `components/transcript.tsx` | 775 | 对话/任务活动转写渲染器（分组、工具块、审批卡片、懒加载详情）。 |
| `components/calendar/event-calendar-views.tsx` | 497 | FullCalendar 样式配置（模板遗留，未使用）。 |

---

## 逐文件说明

### 一、应用骨架与全局资源

#### `app/layout.tsx`

- **用途**：根 Server 布局，输出 `html[data-theme-mode|data-theme-preset|data-content-layout|data-navbar-style|data-sidebar-variant|data-sidebar-collapsible|data-font]`，通过 `ThemeBootScript` 在加载时套用偏好避免闪烁；正文包 `TooltipProvider` → `PreferencesStoreProvider` → `children` + `Toaster`。
- **关键实现**：从 `PREFERENCE_DEFAULTS` 取默认值，`fontVars` 注入多字体变量；`metadata` 来自 `config/app-config`；`suppressHydrationWarning` 容忍主题脚本改属性。
- **协作**：所有页面位于其下；偏好读写由 `stores/preferences/preferences-provider` 与 `scripts/theme-boot` 完成。

#### `app/globals.css`

- **用途**：全站样式入口。`@import "tailwindcss"`、`tw-animate-css`、`shadcn/tailwind.css` 与三套 `styles/presets/*.css`（brutalist / soft-pop / tangerine，通过 `data-theme-preset` 覆盖变量）。
- **关键实现**：`@theme inline` 把 `--color-*`、`--radius-*` 映射到 Tailwind；`:root`/`.dark` 定义 oklch 色板（含 chart-1..5、sidebar 系列）；`@layer utilities` 在非 default 预设下接管 `shadow-*`，并用 `html[data-font="…"] body` 切换 `--font-sans`；打印样式隐藏 `body` 其他子节点，只显示 `[data-print-root]` 内的 Letter 纸面（`[data-print-paper]`），用于报告打印。
- **协作**：`app/layout.tsx` 唯一导入；主题预设切换见 `sidebar/layout-controls.tsx`。

#### `app/not-found.tsx`

- **用途**：静态导出下的 404 页面，居中提示「Page not found.」并提供「Go back home」按钮跳 `/function/tasks`。
- **关键实现**：客户端组件，`Link replace prefetch={false}` + `Button outline`。
- **协作**：Next.js 路由未命中时自动渲染，不经过 `(main)` 布局。

#### `app/favicon.ico` / `app/icon.png`

- **用途**：Next.js App Router 约定的站点图标与 `metadata.icons` 自动资源；`favicon.ico` 供浏览器标签，`icon.png` 供现代浏览器/桌面快捷方式。本轮未读二进制内容，仅确认存在（`icon.png` 行数为按文本读取的伪统计）。
- **协作**：由 `app/layout.tsx` 的 metadata 机制隐式引用；侧边栏与登录页另有 `/logo.png`（`web/public`）展示。

---

### 二、认证页

#### `app/(auth)/layout.tsx`

- **用途**：认证分组布局，直接返回 `children`，不套侧边栏或顶栏。
- **关键实现**：5 行的 Server 组件。
- **协作**：包裹 `/login`、`/setup`；登录成功后页面用 `window.location.replace("/function/tasks")` 离开该分组。

#### `app/(auth)/login/page.tsx`

- **用途**：登录页。左侧品牌面板（`/logo.png` 反白 + 圆环装饰），右侧表单：固定用户名 `ARTEX`、密码、勾选同意《使用须知》后可提交。弹窗内 8 章条款须滚动到底部（或内容不足一屏）才允许点「我已阅读并同意全部条款」，自动勾选。已登录（localStorage 有 token）则同步 cookie 后硬跳任务页；未初始化（`authStatus().initialized=false`）跳 `/setup`；探测失败提示无法连接后端。
- **关键实现**：`api.authStatus()`、`api.login("ARTEX", password)`、`auth.setToken/getToken`；滚动判定 `scrollTop + clientHeight >= scrollHeight - 8`；`Dialog`/`Checkbox`/`Input`。
- **协作**：被 `(main)/layout.tsx` 守卫与 `nav-user`/`account-switcher` 登出逻辑跳回；token 存储见 `lib/auth.ts`。

#### `app/(auth)/setup/page.tsx`

- **用途**：首次部署初始化密码页：新密码 + 确认，校验两次一致且长度 ≥8，成功后写入 token 并进入任务页；若实例已初始化则跳 `/login`。查询初始化状态失败时显示「无法确认初始化状态」并禁用表单，避免覆盖已有密码，仅提供「重试」刷新。
- **关键实现**：`api.authStatus()`、`api.initPassword(password)`、`auth.setToken`、`router.replace`；与登录页相同的左右分栏视觉。
- **协作**：登录页 `initialized=false` 时跳入；后端接口为 `/auth/status`、`/auth/init`。

---

### 三、主布局与侧边栏

#### `app/(main)/layout.tsx`

- **用途**：主界面外壳与静态导出下的客户端登录守卫。挂载时若 `auth.getToken()` 不存在则 `auth.clearToken()`（同时清 cookie）并 `window.location.href="/login"`；未确认前返回 `null`，避免受保护 UI 与 API 调用闪现。
- **关键实现**：`readPref()` 从 cookie 读 `sidebar_variant`/`sidebar_collapsible`（静态预渲染时退回默认）；`SidebarProvider` 读取 `sidebar_state` 决定默认展开，`--sidebar-width: calc(var(--spacing) * 68)`；`SidebarInset` 根据 `data-content-layout=centered` 居中限宽；内部渲染 `AppSidebar` 与 `MainContent`。
- **协作**：`auth`（`lib/auth`）、`getClientCookie`、`PREFERENCES` 系列常量、`AppSidebar`、`MainContent`。

#### `app/(main)/_components/main-content.tsx`

- **用途**：全局顶栏与内容区。判断当前路径若匹配 `/function/tasks/<id>`（去尾斜杠后以 `/function/tasks/` 开头）则视为 full-bleed，仅渲染 `children`（任务详情自带头部与内边距）；其余页面渲染 header（`SidebarTrigger`、`SearchDialog`、版本号、`UpdateBadge`、`LayoutControls`、`ThemeSwitcher`、`AccountSwitcher`）+ 带 `p-4 md:p-6` 的内容容器。
- **关键实现**：`api.health()` 取版本（去掉前缀 v）显示在顶栏；`data-navbar-style=sticky` 时 header 吸顶毛玻璃；`has-data-[content-padding=false]:p-0` 允许页面关闭内边距。
- **协作**：`useCurrentUser`、`sidebar/*` 五个子组件。

#### `app/(main)/_components/update-badge.tsx`

- **用途**：顶栏「新版本」胶囊提示。挂载时调用 `api.checkUpdate()`，若 `has_update` 显示带 ping 动效的徽标，点击跳 `/system/settings` 的版本更新卡片；失败静默（GitHub 限流/断网不在顶栏报错）。
- **关键实现**：`latest.replace(/^v(?=\d)/,"")` 规范化版本；小屏只显示「新版本」。
- **协作**：`api.checkUpdate`（后端 30 分钟缓存）；设置页 `UpdateCard` 共用同一接口（可强制刷新）。

#### `app/(main)/_components/sidebar/app-sidebar.tsx`

- **用途**：侧边栏装配。头部为 logo + 应用名（链接到 `/function/tasks`）；内容用 `NavMain` 渲染 `sidebarItems`；底部 `NavUser`。`NavDocuments`、`NavSecondary`、`SidebarSupportCard` 已注释/未挂载。
- **关键实现**：从 `usePreferencesStore` 读 `sidebarVariant/sidebarCollapsible`，仅在 `isSynced` 后覆盖 props，避免首屏与 cookie 冲突。
- **协作**：`navigation/sidebar/sidebar-items.ts` 定义菜单；`hooks/use-current-user.ts` 提供当前用户。

#### `app/(main)/_components/sidebar/nav-main.tsx`

- **用途**：主导航渲染。按导航组输出 `SidebarGroup`；单项为链接（`NavLinkItem`），父项在展开态用 `Collapsible` 子菜单、侧栏折叠成图标时改用右侧 `DropdownMenu`；折叠时无图标项用首字 `CollapsedIconFallback`。`approvals` 项额外渲染 `InterceptPendingBadge`。
- **关键实现**：`InterceptPendingBadge` 每 5s 轮询 `api.interceptPending()`，非零显示琥珀色数字角标（>99 显示 99+）；路径比较前 `decodeURIComponent` 以匹配中文路由；高亮判定子项用 `startsWith`，叶子用全等。
- **协作**：`NavGroup/NavMainItem` 类型来自 `sidebar-items`；`useSidebar` 判定折叠态；API 为 `/intercept/pending`。

#### `app/(main)/_components/sidebar/nav-user.tsx`

- **用途**：侧边栏底部用户菜单：头像、用户名/邮箱，下拉含「修改密码」（打开 `ChangePasswordDialog`）与「退出登录」（清 token 后硬跳 `/login`）。
- **关键实现**：`auth.clearToken()`；`getInitials` 生成头像占位；移动端菜单向下弹出。
- **协作**：`ChangePasswordDialog`；`useCurrentUser` 提供 `{name,email,avatar}`。

#### `app/(main)/_components/sidebar/account-switcher.tsx`

- **用途**：顶栏右侧头像下拉，展示传入用户列表（当前仅一个）并支持切换高亮、修改密码、退出登录。
- **关键实现**：本地 `activeUser` 状态（单用户场景等价展示）；`auth.clearToken()` 后 `window.location.href="/login"`。
- **协作**：与 `nav-user` 功能重叠但位于顶栏；共用 `ChangePasswordDialog`。

#### `app/(main)/_components/sidebar/change-password-dialog.tsx`

- **用途**：修改密码弹窗：当前密码、新密码、确认新密码；校验非空与两次一致后调用 `api.changePassword`，成功 toast 并关闭；关闭时清空输入。
- **关键实现**：`Dialog` + 受控表单；`toast.error/success`。
- **协作**：被 `nav-user`、`account-switcher` 复用；后端 `/auth/password`。

#### `app/(main)/_components/sidebar/layout-controls.tsx`

- **用途**：外观偏好设置 Popover：主题预设、字体、主题模式（亮/暗/跟随系统）、页面布局（居中/全宽）、导航栏行为（吸顶/滚动）、侧栏样式（inset/sidebar/floating）、侧栏折叠方式（icon/offcanvas），以及「恢复默认」。
- **关键实现**：每项变更调用对应 `apply*` 修改 `html` 的 `data-*`、写入 Zustand store，并通过 `persistPreference` 落 cookie/localStorage；`THEME_PRESET_OPTIONS` 在选项里显示主色圆点。
- **协作**：`lib/preferences/*`、`lib/fonts/registry`、`stores/preferences/preferences-provider`；`app/layout.tsx` 首屏按同一套属性渲染。

#### `app/(main)/_components/sidebar/theme-switcher.tsx`

- **用途**：顶栏一键循环切换主题模式（light → dark → system），并用 CSS 变体按 `html[data-theme-mode]` 与 `.dark` 显示对应图标（Monitor/Sun/Moon）。
- **关键实现**：`setThemeMode` + `persistPreference("theme_mode", …)`。
- **协作**：偏好 store 与 `layout-controls` 共享状态。

#### `app/(main)/_components/sidebar/search-dialog.tsx`

- **用途**：顶栏「Search ⌘J」入口与命令面板：把 `sidebarItems` 拍平为可搜索项（含子项），按组分隔渲染；`Ctrl/⌘+J` 开关；`newTab` 项新窗口打开；草稿区只列未禁用且非 coming-soon 项。
- **关键实现**：`CommandDialog`/`Command` 组件；`router.push` 跳转；快捷键监听在 `document`。
- **协作**：`navigation/sidebar/sidebar-items.ts`。

#### `app/(main)/_components/sidebar/nav-documents.tsx`

- **用途**：侧边栏「Documents」分组示例组件（含 Open/Share/Delete 下拉菜单），来自 UI 模板，当前 `app-sidebar.tsx` 中已注释未启用。
- **关键实现**：`SidebarGroup` + `DropdownMenu`，`showOnHover` 操作按钮。
- **协作**：仅被 `app-sidebar.tsx`（注释行）提及；无业务 API。

#### `app/(main)/_components/sidebar/nav-secondary.tsx`

- **用途**：次级导航分组渲染器（图标 + 链接列表），模板遗留组件，当前未被引用。
- **关键实现**：`SidebarGroup/SidebarMenu`，接收 `items` 与 `SidebarGroup` 其余 props。
- **协作**：无实际调用方。

#### `app/(main)/_components/sidebar/sidebar-support-card.tsx`

- **用途**：侧边栏底部「Looking for something more?」支持卡（X 平台链接），模板遗留；`app-sidebar.tsx` 仅导入未渲染。
- **关键实现**：`Card` + `SimpleIcon`（simple-icons 的 X 图标）。
- **协作**：唯一使用 `components/simple-icon.tsx` 的位置。

---

### 四、对话页（`/chat`）

#### `app/(main)/chat/page.tsx`

- **用途**：顶层多 Agent 对话页。左侧栏：顶部「新建对话」、多选模式（全选/批量删除）、置顶区 + 按 Agent 分组（`AgentGroupHeader` 可折叠，记忆在 localStorage `artex.chat.collapsed-agents`，显示运行中数量与未读、行内重命名、置顶、删除）。右侧：未选会话时 `DraftChat`（Agent 选择器、空态、共享 `Composer`，首次发送才 `createConversation` 并 `sendConversationMessage`；先选附件也会懒创建会话并把文本/附件交接给 `ChatView`）；已选会话时 `ChatView`（头部 Agent + 实时徽标 + token/耗时，滚动贴底转写，轮询 `conversationMessages` 拉新步骤、向上滚动 `conversationHistory` 预取旧页并保持位置，`chatUpload("session","conv-<id>")` 上传附件，1s 状态轮询，停止运行，LLM 配置 Popover `LLMProfileRow`，/btw 旁路提问，Todo 弹层，审批定位）。
- **关键实现**：大量 `React.useCallback`/`useRef` 游标（`cursorRef`/`earliestRef`）；`mergeActivities`（`lib/activity-merge`）合并增量；`useChatSendMode`/`shouldSubmitOnKey` 按系统设置决定 Enter/⌘Enter 发送；`isBtwCommand` 拦截 `/btw` 走旁路；URL `?c=<id>` 恢复与回写选中会话（`replaceState`）；API：`conversations`、`createConversation`、`updateConversationProfile`、`pinConversation`、`renameConversation`、`deleteConversation(s)`、`sendConversationMessage`、`stopConversation`、`chatStatus`、`chatMentions`、`conversationMsgDetail`。
- **协作**：`Transcript`、`MentionTextarea`、`SideQuestionWorkspace`/`useSideQuestions`、`TodoPopover`、`ApprovalExecutionFocus`/`useApprovalFocus`/`useApprovalHistory`、`chat-mentions.ts`、`side-questions.ts`；会话来源包含自定义 Agent 与助理型内置 Agent（`role=assistant`），隐藏 goals/planner/mainagent/worker 等编排型内置 Agent。

---

### 五、仪表盘（`/dashboard`）

#### `app/(main)/dashboard/page.tsx`

- **用途**：系统总览。分三类节奏刷新：任务列表每 5s 独立拉取（签名比对避免无变化重渲染）；快速集合（任务外：findings、stats、settings、interceptPending、activity 近 30 条、tokenStats、conversationTokens、usageStats）批量拉取；慢速集合每 15s（traffic 50 条、assetCounts、agents、mcpServers、skills、tools、llmProfiles）。页面展示：任务按状态/漏洞按严重级计数、待审批、活动流、最新发现、资产类型分布条、流量状态码分布与最近请求、系统状态（流量捕获/激活模式/LLM 配置/待审批提示）、Token 总览（新旧账本口径、缓存命中率）、按 LLM 配置切换的每日 Token 柱状图（Recharts `BarChart`，支持全部/单配置与天数范围）。
- **关键实现**：`ChartContainer`/`ChartTooltip`；衍生数据用 `useMemo` 汇总；旧新账本按 `activity` 的 `task.tokens` 与 `llm_usage` 聚合后映射到 profile，未匹配归默认桶；`StatusBadge`、`Progress`、`Badge`。
- **协作**：消费 `api.tasks/findings/stats/settings/interceptPending/activity/tokenStats/conversationTokens/usageStats/traffic/assetCounts/agents/mcpServers/skills/tools/llmProfiles`；跳转链接到任务、发现、流量、系统配置等页。

---

### 六、功能域：任务

#### `app/(main)/function/tasks/page.tsx`

- **用途**：任务列表（最大页面）。Tab「当前任务 / 已归档」。当前任务：顶部工具条（搜索、状态/分类筛选、排序、刷新、新建、分类管理、模板控制、并发设置），表格列含勾选、固定、名称（行内重命名 `TaskNameEditor`）、状态、分类、进度、Token、运行时长（每秒 tick）、操作（暂停/恢复、归档、删除、详情链接）。支持基于 `@dnd-kit/core` 的分类拖拽管理抽屉（`CategoryManagementSheet`，拖任务到分类改归类）、批量操作（批量暂停/恢复、批量改分类 `MoveTasksCategoryDialog`、批量删除 `BulkDeleteTasksDialog` 逐条执行并显示进度）。归档 Tab 渲染 `TaskArchivesPanel`：分页/搜索/状态筛选、还原、删除、查看压缩详情。新建任务抽屉 `CreateTaskSheet`：名称、分类（可新建）、描述（支持上传文件并把绝对路径追加到「【上传文件（绝对路径）】」清单）、目标、模板套用、来源任务（≤8）、关联企业、LLM 配置链、任务级资产拦截规则、高级参数（任务超时、planner 心跳 ≥10 分钟、直接下发首个意图、资产覆盖度开关）。`ConcurrencySettingsDialog` 读写 `workers`。
- **关键实现**：10s 轮询并以序列化签名去重；筛选/排序偏好持久化（`TASK_FILTER_PREFERENCE_KEY`、`useStoredSortPreference`）；`TaskRow` memo；删除对话框共用 `DeleteOptionFields`（按需清理资产/发现/流量等）；API：`tasks`、`createTask`、`renameTask`、`pinTask`、`controlTask`、`controlTasksBatch`、`deleteTask`、`setActive`、`taskCategories/createTaskCategory/renameTaskCategory/deleteTaskCategory/updateTaskCategory/updateTasksCategory`、`archiveTask(s)`、`taskArchives/taskArchive/restoreTaskArchive(s)/deleteTaskArchive(s)`、`chatUpload("staging",…)`、`setSettings`。
- **协作**：`TaskTemplateControls`、`TaskLLMProfileChain`、`AssetInterceptRulesEditor`、`StatusBadge`、`TablePagination`、`Combobox`（多选来源/企业/LLM 配置）。

#### `app/(main)/function/tasks/detail/page.tsx`

- **用途**：任务详情外壳。`?id=` 取任务，`Promise.all([api.task, api.stats])` 加载并轮询。头部：返回、任务名/ID、`TaskLLMControl`（Popover 内嵌 `TaskLLMProfileChain`，保存 `updateTaskLLMProfiles`，支持链耗尽提示与恢复阻塞意图的 toast）、引擎/终态徽标、归档（带不可归档原因 Tooltip 与确认框）、暂停/恢复按钮；目标行；10 个 Tab：会话、总览、探索链路、播报板、发现、复测、测试资产、资产覆盖图、拦截审批（带待审数角标，轮询 `interceptTask`）、报告。会话默认 Tab。
- **关键实现**：`taskProfileIDs()` 兼容单/多配置字段；`useSearchParams` 需 `Suspense` 包裹；`api.controlTask(id,"pause"|"resume")`、`api.archiveTask`。
- **协作**：`_tabs/*` 全部 10 个、`StatusBadge`、`TaskLLMProfileChain`。

#### `app/(main)/function/tasks/detail/_tabs/sessions-tab.tsx`

- **用途**：任务会话控制台（最大 Tab）。左侧会话列表：主 Agent 会话段（支持「新建会话」生成新 segment，旧段只读可回看）、Planner 会话、各 Worker（由意图派生，分页加载、可暂停/恢复/取消/软删/硬删、带待审拦截警示图标与资产徽标）；移动端默认折叠。右侧转写区：主 Agent 为人类↔主 Agent 对话台（`Composer` 是输入区，`@` 提及、附件上传到任务目录、发送/停止、Todo 弹层、旁路提问、审批定位焦点、模型/Token/耗时元信息）；Planner/Worker 显示各自步骤流；向上滚动加载更早分页。
- **关键实现**：可靠性模型——每个 UI 会话（`main:<seg> | plan | intent:<id>`）各自反向分页缓存（`PAGE=200`、内存上限 4000），单一任务级 SSE 从首屏快照游标 `since` 起尾随全部 Agent 活动并按 `session_key` 分发，历史与 SSE 通过 `mergeBySeq` 按 seq 去重合并；1s 轮询 `chatStatus`、`tokenStats`、`interceptTask`；`useSideQuestions('/api/tasks/<id>')`；`activityDetail(seq)` 懒加载详情供 `Transcript`；`controlIntent`、`newMainSession`、`stopChat`、`sendWorkerMessage`（限 4000 字）、`chatUpload("task",…)`。含 `MOCK` 演示分支（无 SSE 时按会话分桶快照）。
- **协作**：`Transcript`、`MentionTextarea`、`SideQuestionWorkspace`、`TodoPopover`、`ApprovalExecutionFocus`、`api.activity/activityHistory/activityDetail`、SSE `/api/tasks/<id>/stream`（`sseUrl`）。

#### `app/(main)/function/tasks/detail/_tabs/overview-tab.tsx`

- **用途**：任务总览。轮询 `task/stats/intents/findings` 及独立 `taskCoverage`（无资产库时 503 不影响其他卡）。卡片区块：任务描述与目标；目标管理（增/改/删，带漏洞类型）；操作约束（deny/require 类型增删改）；资产测试覆盖度（分母/已测/百分比、按类型明细）；LLM Token 用量（`tokensByModel`，按模型汇总与缓存命中率）；测试范围（`taskScope` 增删，来源自动/Agent/手动）；心跳（`stats` 中 planner 心跳）；进行中意图与需关注（blocked）意图（可单条/全部重跑 `rerunIntent`/`rerunBlocked`，3s 轮询刷新）；最近发现；底部统计卡（待领意图/确认发现/意图总数）与 `TaskInterceptRulesCard`（任务级资产拦截/允许规则增删改、行内编辑、开关）。
- **关键实现**：`StatCard`、`StatusBadge`、`cacheHitRate()`；`api.addGoal/updateGoal/deleteGoal`、`api.addConstraint/updateConstraint/deleteConstraint`、`api.addTaskScope/deleteTaskScope`、`api.taskInterceptRules/createTaskInterceptRule/updateTaskInterceptRule/deleteTaskInterceptRule/toggleTaskInterceptRule`、`api.taskCoverage`。
- **协作**：与 `page.tsx` 的 `TaskLLMProfileChain` 无直接耦合；数据接口与 `findings` 页共享 `Finding` 类型。

#### `app/(main)/function/tasks/detail/_tabs/broadcast-tab.tsx`

- **用途**：播报板——把探索图谱节点（goal/intent/fact/finding/hint/digest，含起点 `fact+origin`）按时间线分页展示，按天分组，支持类型多选筛选、关键词防抖搜索、升/降序、每页 20/50/100、直播暂停。行内展示类型芯片、状态徽标、来源 Worker、时间、摘要，来源/目标节点与涉及资产列表；悬停关联节点弹出 `HoverCard` 卡片；首页降序为「直播位」，8s 轮询，新到节点打「新」标记，非直播位仅累计未读数并可「回到最新」。
- **关键实现**：`api.explorationNodes(taskId, {page,size,kinds,q,order})` 返回 `items/edges/refs/assets/total`；`KIND_META`/`STATE_META`/`REL_LABEL` 展示元数据；`summaryOf()` 从 payload 解析摘要字段；未读基线 `baselineRef`。
- **协作**：与 `GraphTab`、`CoverageGraphTab` 共用 `TaskNode`/`Edge` 类型；`StatusBadge`、`taskAssetTypeLabel`。

#### `app/(main)/function/tasks/detail/_tabs/coverage-graph-tab.tsx`

- **用途**：任务资产覆盖图谱。用 AntV G6 画资产层级力导向图（公司→根域名→子域名/IP→服务/App→端点），节点按「已测高亮/未测灰/范围外虚线」着色，同父同类型子节点超过 20 个折叠成「⋯」折叠节点并可逐批展开（`FOLD_LIMIT/FOLD_STEP`）；点击资产节点打开右侧 `AssetSheet`（属性、覆盖引用 `api.taskAssetRefs`），点击折叠节点打开 `FoldSheet`（隐藏列表、展示更多、跳转）；右侧/底部含图例与说明。「资产覆盖度」关闭时仍显示资产图但不显示测试进度、不抹平 tested 状态。
- **关键实现**：G6 动态 import（规避 SSR window）；`computeVisible()` 级联折叠；lucide 图标路径内嵌为 SVG data URI 作节点 `iconSrc`；结构签名比对后 `applyData` 更新，不重建；`api.taskCoverageGraph(taskId)`；`@antv/g6`。
- **协作**：仅被 `tasks/detail/page.tsx` 渲染（传入 `coverageEnabled`）；与 `assets-tab` 共享资产类型语义。

#### `app/(main)/function/tasks/detail/_tabs/assets-tab.tsx`

- **用途**：任务「测试资产」。类型 Tab（根域名/IP/子域名/应用/服务/接口，带计数）、DSL 搜索（`AssetDslSearch`，400ms 防抖）、分页与页大小、10s 轮询刷新；卡片/表格展示资产字段（方法、状态码、标题、来源任务 `SourceCell` 等）；「添加资产」抽屉（`AddTaskAssetsSheet`：可粘贴企业范围文本经 `registerTaskAssetScopes` 登记并关联，或从已有资产挑选附加），「移出任务」确认（`detachTaskAsset`）。
- **关键实现**：`api.taskAssets/searchTaskAssets`（服务端固定 task_id）、`api.assetCounts(taskId)`、`registerTaskAssetScopes`；请求序号防过期响应；`ScopeTextEditor`、`parseCompanyScopeText`。
- **协作**：与全局 `function/assets` 页视觉与 DSL 字段保持一致；`taskAssetSourceLabel` 生成来源标签。

#### `app/(main)/function/tasks/detail/_tabs/findings-tab.tsx`

- **用途**：任务「发现」。3s 轮询 `api.findings(taskId)`，过滤本任务或继承（`inherited`）的发现，按发现时间（可切换升/降序，偏好存 `artex_task_findings_sort`）排列；每行可展开查看证据/PoC、严重等级/状态徽标、流量证据条数、资产标签、状态下拉（非继承且已持久化才可改，乐观更新失败回滚）、跳详情（继承项带 `context_task`）。
- **关键实现**：`useStoredSortPreference`、`api.setFindingStatus`、`statusMeta`。
- **协作**：与全局发现页共用 `Finding` 结构与详情路由。

#### `app/(main)/function/tasks/detail/_tabs/graph-tab.tsx`

- **用途**：任务「探索链路」。20s 轮询 `api.explorationGraph(taskId)`，对节点关键字段与边做签名比对，无变化不 setState，避免轮询打断拖拽；交给 `ExplorationGraph` 渲染（高 72vh）。
- **关键实现**：`sigRef` 去重；`Card` 包裹无内边距。
- **协作**：`components/exploration-graph.tsx`；与漏洞详情 `lineage.tsx` 复用同一画布。

#### `app/(main)/function/tasks/detail/_tabs/intercept-tab.tsx`

- **用途**：任务「拦截审批」Tab，仅一行：`<ApprovalRecords key={taskId} taskId={taskId} />`，把审批视图限定在当前任务。
- **关键实现**：以 `key` 强制切换任务时重置分页与筛选。
- **协作**：`components/approval-records.tsx`。

#### `app/(main)/function/tasks/detail/_tabs/report-tab.tsx`

- **用途**：任务「报告」。调用 `api.report(taskId)` 取 Markdown 渗透测试报告，`Markdown` 渲染在可滚动框；支持「复制」按钮（`copyText`，带对勾反馈与 toast）；加载/空态占位。
- **关键实现**：`api.report`；`copyText`（`lib/utils`）。
- **协作**：`components/markdown.tsx`。

#### `app/(main)/function/tasks/detail/_tabs/retests-tab.tsx`

- **用途**：任务「复测」。左侧按页（20 条/页）列出本任务漏洞（含无图节点者），3s 轮询 `api.findingsPage({task, page, pageSize, sort:"time"})`，显示严重等级/状态并可切换选中；右侧显示选中漏洞摘要、详情链接及 `FindingRetestPanel`（完成后刷新列表）；空态/错误提示与重试。
- **关键实现**：`FindingRetestPanel`、`StatusBadge`、`Empty`、`Skeleton`；`refreshVersion` 触发重新加载。
- **协作**：`components/finding-retest-panel.tsx`。

---

### 七、功能域：发现

#### `app/(main)/function/findings/page.tsx`

- **用途**：发现总览。顶部统计卡（全部/待处理/严重/高危/中危/低危）与导出按钮；筛选条（搜索、严重等级、状态、漏洞类型、任务、排序按严重级/时间）；视图 Tab：`flat` 平铺表（默认，`findingsPage` 分页 10/20/50）、`grouped` 按任务分组（`findingGroups`，各组独立分页与展开）、`asset` 左侧 `AssetTree` + 右侧该子树下发现列表（`findingAssetTree` 一次性快照，不参与轮询）。行内操作：展开看 Markdown 报告（按需渲染缓存）、内联改名称/类型/严重级并保存（`updateFinding`）、改状态（`setFindingStatus` 乐观更新）、复测（`FindingRetestDialog`）、深化（弹窗填描述调用 `deepenFinding`）、删除（确认后 `deleteFinding`）。3s 轮询 `activeFindingRetests` 给进行中复测打标；勾选后导出弹窗（范围：当前筛选/全部/已选；格式：单文件 md、zip、csv、json → `exportFindings` 触发下载）。偏好（视图/筛选/页大小）持久化在 `artex_finding_list_preferences`。
- **关键实现**：`filterFingerprint` 变更时重置各视图分页与展开；5s 轮询当前视图；`findingStats` 聚合独立于当前页；`FindingsTable`、`AssetTree`、`assetPathOf`、`TablePagination`、`StatusBadge`、`Spinner`。
- **协作**：`_components/findings-table.tsx`、`_components/asset-tree.tsx`、`components/finding-retest-dialog.tsx`；详情跳转 `/function/findings/detail?id=`。

#### `app/(main)/function/findings/_components/findings-table.tsx`

- **用途**：发现表格（平铺/分组/资产视图共用）。导出常量 `SEVERITIES`、`FINDING_STATUSES`、`UNASSIGNED_TASK`、`findingRowKey`（优先 `finding:<id>`，否则 `node:<task>:<id>` 防跨任务冲突）、`isSameFinding`、`fmtTime`；`FindingsTable` 渲染表头（全选）、每行（勾选、严重级、名称、摘要、状态下拉/徽标、时间、操作图标）、展开行（报告 Markdown + 复制、内联编辑表单、流量/复测状态、深化、删除 AlertDialog）。
- **关键实现**：受控 props（`selectedIds`、`expandedKey`、`reports`、`edit`、`onSave/onStatusChange/onRetest/onDeepen/onDelete`）；`CopyButton`、`Markdown`、`StatusBadge`。
- **协作**：由 `findings/page.tsx` 在三种视图中复用；类型 `FindingEdit`、`FindingReport` 由页面共享。

#### `app/(main)/function/findings/_components/asset-tree.tsx`

- **用途**：发现页「按资产」视图的左侧资产树。导出 `buildAssetTree()`（把扁平节点按 parent 组装成树，缺父节点当根）、`assetPathOf()`（根到该节点的路径，每段用去重前缀后的 `display`）与 `AssetTree` 组件：搜索过滤（保留命中分支与祖先、自动展开命中，缓存用户手动折叠状态）、默认展开一层、节点图标按资产类型（企业/根域名/子域名/IP/应用/服务/接口/未关联）、点击回调选中、显示该子树发现数、刷新按钮。
- **关键实现**：`stripBrackets/hostOf/shortLabel` 处理 IPv6、URL 端口与父子标签去重；`filterTree`、`collectKeys`；`FindingAssetNode` 类型。
- **协作**：`findings/page.tsx` 传给 `AssetTree` 并消费 `assetPathOf` 做右侧面包屑。

#### `app/(main)/function/findings/detail/page.tsx`

- **用途**：漏洞详情页（`?id=&context_task=`）。`Suspense` 包裹取参；加载 `api.getFinding`。头部 Sticky：返回、标题（名称或漏洞类型）、`#id`、严重等级/状态徽标、继承来源只读标记；Tab「概览 / 链路图」。概览左栏：摘要、`FindingRetestPanel`、证据/PoC 预格式块、`FindingTrafficPanel`、详细报告（`report_stale` 时 Alert 提示；`Markdown` + `CopyButton`）。右栏状态卡：漏洞 ID、严重等级与处理状态下拉（非继承可改，乐观更新 `setFindingSeverity/Status` 失败回滚）、漏洞类型、涉及资产、所属任务链接、发现时间。
- **关键实现**：`FieldRow`、`StatusBadge`、`Select`；继承（`inherited`）漏洞只读且可带 `context_task`。
- **协作**：`FindingLineageView`、`FindingRetestPanel`、`FindingTrafficPanel`、`Markdown`、`CopyButton`。

#### `app/(main)/function/findings/detail/lineage.tsx`

- **用途**：漏洞链路图视图：调用 `api.findingLineage(findingId)` 取从任务初始节点到该漏洞节点的子图（nodes/edges），交给 `ExplorationGraph` 渲染（高 68vh）；无数据时显示「无链路可展示」。
- **关键实现**：`alive` 标记防卸载后 setState；`loaded` 控制空/加载文案。
- **协作**：被 `findings/detail/page.tsx` 的「链路图」Tab 使用；复用探索图组件。

---

### 八、功能域：资产 / 同步 / 工作空间 / 工具执行 / LLM 录制 / 流量

#### `app/(main)/function/assets/page.tsx`

- **用途**：全局资产页。Tab：企业、根域名、IP、子域名、应用、服务、接口（带计数角标）。顶部搜索（`AssetDslSearch`，DSL 解析错误就地提示）、刷新、批量选择与删除确认、页大小 25/50/100/200。企业 Tab 显示企业卡片/头像、范围摘要，新增企业抽屉（`CompanyDialog`：名称 + `ScopeTextEditor` 粘贴范围，`parseCompanyScopeText` 解析后 `createCompany`），编辑范围对话框（`EditScopeDialog` → `updateCompanyScope`）与追加范围（`AppendScopeDialog` → `addCompanyScope`，可填原因），删除企业（可选同时删资产）。其余 Tab 服务端分页（`api.assets` 或 DSL `searchAssets`），卡片展示各类型字段（方法徽标、状态码色调、标签 Chips 等）。
- **关键实现**：请求序号 `assetsRequestRef` 防过期；`loadMeta()` 取 `companies/assetCounts`；切换 Tab 重置筛选/页码/选择；保存范围后 `showScopeWarnings()` 提示警告。
- **协作**：`AssetDslSearch`、`ScopeTextEditor`、`lib/company-scope`；与任务「测试资产」Tab 共享 DSL 与卡片风格。

#### `app/(main)/function/sync/page.tsx`

- **用途**：资产同步页（Tab 仅 ScopeSentry）。`ScopeSentryPanel` 先读 `api.ssStatus()` 显示数据源卡片（是否创建/配置/启用/可达、URL、可用工具），支持「创建数据源」「保存并启用」（URL + API Key）；就绪后显示 `SyncWorkbench`：维度 Tab（项目维度/任务维度）、资产类型复选（子域名/服务/App）、搜索、分页 50、勾选目标并执行 `api.ssSync({dimension, targets, asset_types, create_company})`，展示同步结果统计。
- **关键实现**：`api.ssStatus/ssDatasource/ssProjects/ssTasks/ssSync`；失败通过 `toast` 反馈。
- **协作**：后端 ScopeSentry 集成（MCP 数据源）。

#### `app/(main)/function/workspace/page.tsx`

- **用途**：工作空间文件管理器。面包屑（从「工作空间」到当前目录）、目录列表（名称/大小/修改时间，文件夹可进入，文件可打开）、刷新/上传（隐藏 file input）/新建文件夹对话框（`api.workspaceMkdir`）/下载/删除。文件打开后右侧 `Sheet` 提供文本编辑区，保存调用 `workspaceWrite`（dirty 追踪、保存中状态），支持下载。
- **关键实现**：`api.workspaceList/workspaceRead/workspaceWrite/workspaceMkdir/workspaceDelete/workspaceUpload/workspaceDownload`；`fmtSize/fmtTime`。
- **协作**：数据模型 `WorkspaceEntry`、`WorkspaceFile`；供任务/Agent 读写工作目录的可视化入口。

#### `app/(main)/function/commands/page.tsx`

- **用途**：工具执行记录页。分页表格（25/50/100）展示时间、工具、输入（`toolInput()` 对 Bash 解包 `command`）、会话/任务、结果预览等；搜索防抖 300ms；任务筛选下拉；点击行在右侧 `Sheet` 显示完整执行详情；「工具调用统计」弹窗按当前筛选拉取 `commandStats` 并以柱条/表格展示各工具调用次数与合计。
- **关键实现**：`api.commands({task,q,page,size})`、`api.commandStats`；筛选变更重置页码。
- **协作**：`CommandRecord`、`ToolStat` 类型来自 `lib/types`。

#### `app/(main)/function/llm-records/page.tsx`

- **用途**：LLM 原始请求录制查看器。顶部「录制」开关写 `api.setSettings({llm_record})`（默认关）；筛选：会话（防抖）、模型、每页 25/50/100；表格列出时间、模型、延迟、Token、状态等；点击行在左右/上下分栏中懒加载 `api.llmRecordDetail(id)`，可在「归一化视图」与「HTTP 原文视图」间切换（旧记录无原文时自动落回归一化），请求体 JSON 美化、响应原文按 SSE 保留；内置局部 `CopyButton`（clipboard 不可用回退 `execCommand`）；支持按任务选择并清空其全部录制（`llmTasks` + `llmRecordsDeleteTask`）。
- **关键实现**：`api.llmRecords/llmRecordDetail/llmTasks/llmRecordsDeleteTask`；`fmtLatency/fmtTokens/tryFormatJSON`。
- **协作**：后端 `/llm/records*`；录制开关与系统设置共享 `settings.llm_record`。

#### `app/(main)/function/traffic/page.tsx`

- **用途**：流量台（默认页）。左侧筛选：host（防抖 + 目标选择器 Popover，列出 `trafficHosts` 并支持勾选宿主机批量删除/计数排序）、关键词、方法、状态类（2xx–5xx）、响应体、路径、响应大小上下限、页大小 25/50/100/200；表头 `SortableHead` 支持 `ts/status/resp_len` 服务端排序（偏好持久化 `traffic-sort`）；仅第 0 页自动刷新；点击行打开详情 `Sheet`：`HttpCodeBlock` 展示请求（缺失 Host 时 `requestWithHost()` 补全）与响应、原始/美化切换；勾选流量后「关联到漏洞」打开 `LinkTrafficDialog`；删除模式三选一（当前筛选/勾选宿主/全部清空）确认框，清空后提示回收空间。
- **关键实现**：`api.traffic(page,size,host,method,query,…)`、`api.trafficExchange`、`api.trafficDeleteHost/hosts/all`；`useStoredSortPreference`；防抖 300ms、筛选变化重置页码。
- **协作**：`components/http-code-block.tsx`、`components/link-traffic-dialog.tsx`；与漏洞详情 `FindingTrafficPanel` 的数据模型相通。

---

### 九、系统域

#### `app/(main)/system/llm/page.tsx`

- **用途**：LLM 配置管理。Tab「模型配置 / 重试策略」。模型配置：卡片网格展示各配置（名称、模型、供应商、Key 提示、是否当前、健康状态：未配置 Key/已熔断含冷却时间/异常失败次数/正常），支持激活（`activateLLMProfile`）、编辑/新增抽屉 `ProfileSheet`（OpenAI/Anthropic/OpenAI-Responses 格式、Base URL、API Key、模型列表拉取 `fetchLLMModels`、测试 `testLLM`、参数：thinking.type / reasoning_effort / max_tokens 字段名与上限、温度等，`"none"` 哨兵表示不发送；逐配置重试覆盖 `ProfileRetryFields`）、删除确认；轮询池抽屉 `PoolSheet`（总开关、兜底绑定、成员顺序与状态、恢复单个/全部 `resetLLMPool`、异常时 10s 刷新倒计时）。重试策略 Tab 渲染 `RetryPolicyPanel`（五层全局策略读写 `llmRetryPolicy/saveLLMRetryPolicy`）。
- **关键实现**：`api.llmProfiles/saveLLMProfile/deleteLLMProfile/activateLLMProfile/llmPool/resetLLMPool`、`api.setSettings`、`_components/retry`；`healthOf()`、`cooldownText()`。
- **协作**：`_components/retry.tsx`；被任务详情 `TaskLLMControl`、任务创建表单以配置列表形式引用。

#### `app/(main)/system/llm/_components/retry.tsx`

- **用途**：LLM 五层重试（建连、空响应、同 provider 安全窗口、轮询熔断、意图重跑）的参数编辑共用件。导出 `RETRY_LAYERS`（每层标题/触发条件/跳过条件/说明/默认值/关闭提示）、`ZERO_RULE`、`ZERO_OVERRIDE`、`RetryRuleFields`（次数+间隔输入，留空=默认、-1=关闭）、`ProfileRetryFields`（每配置覆盖前三层，交给父表单）、`RetryPolicyPanel`（全局五层策略读取、编辑、保存 `llmRetryPolicy/saveLLMRetryPolicy`）。
- **关键实现**：`NumField` 处理数字边界；`humanMs()` 展示间隔；toast 反馈。
- **协作**：被 `system/llm/page.tsx` 的 `ProfileSheet` 与重试策略 Tab 使用；语义与后端 `db.RetryRule` 对齐。

#### `app/(main)/system/agents/page.tsx`

- **用途**：Agent 管理。网格卡片（`AgentGridCard`）：名称、key、内置/自定义/已停用徽标、描述、MCP/Skill/工具计数；自定义 Agent 右上角删除（确认框，提示连带删除提示词/变量/可见性/工具绑定）。`CreateAgentDialog` 新建（key/name/description → `api.createAgent` 后自动打开编辑器）。点击卡片打开右侧 `Sheet` 渲染 `AgentEditor`。
- **关键实现**：`api.agents/createAgent/deleteAgent`；`Sheet` 宽抽屉。
- **协作**：`components/agent-editor.tsx`；`/system/agents/detail?key=` 为同一编辑器的整页入口。

#### `app/(main)/system/agents/detail/page.tsx`

- **用途**：Agent 编辑深链页。读取 `?key=`，展示返回按钮、标题与 key，整页复用 `AgentEditor`；外层 `Suspense` 满足静态导出。
- **关键实现**：`useSearchParams`、`Suspense`。
- **协作**：`AgentEditor`；与列表页抽屉同源。

#### `app/(main)/system/mcp/page.tsx`

- **用途**：MCP 服务器管理。列表卡片/表格展示名称、传输方式、启用开关、可见 Agent 勾选（`resourceVisibility("mcp", id)` + `toggleVisibility`）、刷新工具（`refreshMcpServer`）、编辑、删除；新增/编辑抽屉含 Tab「配置」（名称、transport stdio/http/sse、command、args、url、env 文本按行 `KEY=VALUE`、insecure 开关）与「工具」（`mcpTools` 列表，加载态）。保存走 `api.saveMcpServer`（新建/更新同一入口）。
- **关键实现**：`parseEnv/envToText`；`api.mcpServers/saveMcpServer/deleteMcpServer/mcpTools/refreshMcpServer/agents`。
- **协作**：Agent 编辑器 MCP Tab 使用同一批服务器数据。

#### `app/(main)/system/skills/page.tsx`

- **用途**：Skill 库管理。左侧：新建 Skill 弹窗（名称/描述/MCP/可见 Agent 等）、上传 `.zip`（`uploadSkill`，冲突时确认覆盖）、Skill 文件树（`buildTree` 把 `scripts/` 目录与文件路径组织为资源管理器树，选中后高亮；内联新建文件/文件夹、删除确认）；右侧：未选中时 `SkillsOverview`（调用总数、Top 使用排行、从未使用列表等聚合统计 + 缺失/被引用未安装的 Skill 与调用统计 `missingSkills/skillUsage`），选中 Skill 时 `Tabs`：「基础信息」（名称、说明、文件树、最近调用 `skillUsage`、MCP 绑定 `updateSkillMeta`）、「MCP」（绑定哪些 MCP）、「可见性」（按 Agent 开关 `skillVisibility/toggleSkillVisibility`）；文件选中后提供编辑区（`readSkillFile`/`writeSkillFile`，防抖保存或保存按钮）、新建目录（`createSkillDir`）、删除（`deleteSkillPath`）。
- **关键实现**：`api.skills/createSkill/uploadSkill/deleteSkill/updateSkillMeta/skillFiles/readSkillFile/writeSkillFile/deleteSkillPath/createSkillDir/skillUsage/missingSkills/skillVisibility/toggleSkillVisibility`；`creating` 内联输入用 ref 与 `cancelRef` 处理 Escape/失焦提交。
- **协作**：Agent 编辑器 Skill Tab、任务与对话的 Skill 使用统计入口。

#### `app/(main)/system/tools/page.tsx`

- **用途**：工具管理。Tab「系统工具 / 自定义工具」。系统工具以 `ToolGridCard` 网格展示，点击打开抽屉 `ToolEditor`（`toRows/applyRows` 把 JSON Schema 拍平为参数行：名称/类型/必填只读，可改描述与默认值，支持数组项子字段；绑定 Agent 复选；启停开关；保存 `saveTool`；重置默认 `resetTool`；流量工具（`traffic_search/traffic_get`）在全局流量捕获关闭时不可绑定/启用）。自定义工具用 `CustomToolDialog` 新建/编辑（类型：脚本/模板/HTTP 等，`buildExec()` 组织执行体），支持试运行 `testCustomTool`（校验未保存的表单）与删除 `deleteCustomTool`。
- **关键实现**：`api.tools/agents/settings/saveTool/resetTool/createCustomTool/updateCustomTool/deleteCustomTool/testCustomTool`；`coerceDefault()` 把默认值字符串转回类型。
- **协作**：Agent 编辑器 Tools Tab、拦截规则页的工具范围对话框共用工具列表与 `traffic_capture` 门控语义。

#### `app/(main)/system/notify/page.tsx`

- **用途**：通知推送配置。Tab「渠道 / 投递记录」。渠道页：渠道卡片（类型、启用开关、编辑、删除）、新增/编辑抽屉（渠道类型、名称、模式、限速、启用、各渠道专属配置字段由 `_components/channel-fields.ts` 的 `CHANNEL_FIELDS` 驱动、过滤条件：最低严重级、漏洞类型包含/排除、任务 ID、资产 ID、状态变化时通知；保存 `notifyCreateChannel/notifyUpdateChannel`、测试 `notifyTestChannel` 显示延迟、删除确认）；页首全局设置：总开关 `notify_enabled`、公开访问基址 `public_base_url`、摘要间隔 `digest_interval_min`、统计磁贴（`StatTile` + `formatBacklog`）。投递记录 Tab 由 `DeliveryList` 按渠道/状态筛选分页并重发失败项。
- **关键实现**：`buildConfig()` 掩码语义（`__masked__` 原样回传保留旧凭据，空串=清空字段）；`buildFilter()`；`api.notifyMeta/notifyChannels/notifyCreateChannel/notifyUpdateChannel/notifyDeleteChannel/notifyTestChannel/notifyDeliveries/notifyRetryDelivery`、`api.setSettings`。
- **协作**：自有子组件 `_components/channel-fields.ts`、`channel-form.tsx`、`delivery-list.tsx`、`stat-tile.tsx`。

#### `app/(main)/system/notify/_components/channel-fields.ts`

- **用途**：数据层：`KIND_LABEL`（钉钉/飞书/企微/Webhook/Telegram/邮件）、`FieldKind`/`FieldDef` 类型、`CHANNEL_FIELDS` 各渠道字段定义（webhook、secret、url、method、headers、body_template、邮箱 SMTP 等）、`ChannelForm` 状态结构与 `emptyForm(kind)`、解析工具 `parseKV/parseIDs/parseKeywords/parseList`、`SEVERITY_OPTIONS`。
- **关键实现**：只描述布局与控件类型；凭据字段由后端 `secret_keys` 决定渲染为密码框。
- **协作**：被 `system/notify/page.tsx` 与 `channel-form.tsx` 引用；新增渠道类型主要改此文件。

#### `app/(main)/system/notify/_components/channel-form.tsx`

- **用途**：视图层：`ConfigField` 按字段定义渲染 Switch/Select/Password/Number/Textarea/KV/List 控件（掩码值 `__masked__:…` 不显示在输入框，只提示「已保存」）；`FilterSummary` 把过滤条件渲染为可读标签摘要。
- **关键实现**：`asText()`、`inputType()`；掩码尾号显示逻辑。
- **协作**：宿主为 `notify/page.tsx` 的渠道抽屉。

#### `app/(main)/system/notify/_components/delivery-list.tsx`

- **用途**：投递记录表：按渠道、状态筛选，分页 50 条，展示目标、状态（`statusMeta/toneClasses`）、次数、错误、时间；失败记录可「重发」（`notifyRetryDelivery`）；加载/空/错误态。
- **关键实现**：`api.notifyDeliveries({channelId,state,page,pageSize})`。
- **协作**：`notify/page.tsx` 的「投递记录」Tab 渲染。

#### `app/(main)/system/notify/_components/stat-tile.tsx`

- **用途**：小统计卡 `StatTile`（标题/数值/提示，支持红色告警色调）与 `formatBacklog(ms)` 把积压毫秒转为「秒/分钟/小时」。
- **关键实现**：纯展示。
- **协作**：被 `notify/page.tsx` 顶部统计使用。

#### `app/(main)/system/intercept/page.tsx`

- **用途**：拦截（人工审批）策略。Tab「规则管理 / 模型判定」。规则管理：规则表（名称、优先级、匹配目标 `tool_name|tool_input`、匹配类型 `string|regex`、模式、动作 `allow/deny/ask`、超时策略、开关），新建/编辑抽屉 `RuleForm`（含前端 regex 预校验，注释说明 JS 与 Go RE2 差异），启停与删除；工具范围抽屉（把 SDK 内置工具 `Bash/WebFetch/web_search/shell_*`、`Write/Edit/MultiEdit` 硬编码分组，叠加 DB 系统/自定义工具，勾选启用集合 `interceptSetToolConfig`）。模型判定（`JudgeCard`）：开关、选择 LLM 配置、系统提示词（可恢复默认）、阈值/策略字段，保存 `interceptSetJudgeConfig`，并展示近 30 天用量统计 `JudgeSparkbars`（纯 div 迷你柱图）与调用/Token 数字。
- **关键实现**：`api.interceptRules/createInterceptRule/updateInterceptRule/deleteInterceptRule/toggleInterceptRule`、`api.interceptGetJudgeConfig/SetJudgeConfig/JudgeUsage`、`api.interceptGetToolConfig/SetToolConfig`、`api.tools/llmProfiles`。
- **协作**：`approval-records.tsx` 展示由其产生的审批；`transcript.tsx` 的 `InterceptCard` 处理运行中的审批卡片。

#### `app/(main)/system/intercept/assets/page.tsx`

- **用途**：资产拦截规则（全局）。规则列表卡片/表格：类型徽标（精确=绿、模糊=琥珀、CIDR=天蓝）、匹配内容、备注、启用开关（`toggleAssetInterceptRule`）、编辑、删除（确认）；新建/编辑抽屉 `RuleForm`（`enabled/kind/pattern/note`），`KIND_OPTIONS` 覆盖 `exact_domain/exact_ip/exact_url/fuzzy_domain/fuzzy_ip/fuzzy_url/cidr`，前端轻校验（非空、CIDR 格式）。
- **关键实现**：`api.assetInterceptRules/createAssetInterceptRule/updateAssetInterceptRule/deleteAssetInterceptRule/toggleAssetInterceptRule`。
- **协作**：与任务级规则（`overview-tab` 的 `TaskInterceptRulesCard`、`asset-intercept-rules-editor.tsx`）共享类型 `AssetInterceptKind`。

#### `app/(main)/system/intercept/approvals/page.tsx`

- **用途**：全局审批记录页。仅 9 行：外层带内边距容器，渲染 `<ApprovalRecords />`（不传 `taskId`，查询全局）。
- **关键实现**：Server 组件壳。
- **协作**：`components/approval-records.tsx`。

#### `app/(main)/system/logs/page.tsx`

- **用途**：系统日志实时页。通过 `EventSource(sseUrl("/api/logs/stream?since=0"))` 尾随后端环形缓冲日志（含重启前最近 100 行 DB 历史，按 `seq` 去重、最多保留 3000 行）；支持文本/tag 过滤、级别按钮（all/info/warn/error）、暂停（`pausedRef` 丢弃新帧）、清空、警告/错误计数、贴底自动滚动、向上「加载更早日志」（`/api/logs/history?before=<minDbId>&limit=200`，合成较小 seq 并预pend，去重 cap 5000）。有 `MOCK` 演示数据分支。
- **关键实现**：`sseUrl`；`minDbId` 游标；`fmtTime`。
- **协作**：复用 `lib/mock/enabled`、`LogLine` 类型。

#### `app/(main)/system/settings/page.tsx`

- **用途**：系统配置页，多张卡片：流量捕获开关（乐观更新失败回滚）、Agent 自动绑定流量、全局代理、操作约束注入（planner/worker 两个开关）、实验功能（noa 上下文压缩）、Web 搜索（总开关、后端 ddgs/brave-free/tavily、Brave/Tavily Key 保存与掩码提示、搜索代理、测试搜索）、自定义脚本 Python 解释器（手动填写 + 自动探测 `detectPython`）、工作并发（workers 整数校验）、会话输入框发送键位（纯 localStorage `chat-send-mode`）、版本与更新 `UpdateCard`。
- **关键实现**：`api.settings()` 拉取后 `apply()` 回填；`api.setSettings(patch)` 逐项保存；`useChatSendMode/setChatSendMode`。
- **协作**：`_components/update-card.tsx`；设置的 `traffic_capture` 门控工具页与 Agent 编辑器中的流量工具。

#### `app/(main)/system/settings/_components/update-card.tsx`

- **用途**：版本检查与在线更新卡片。进入时静默检查（走缓存 `checkUpdate(false)`），手动「检查更新」强制回源；展示当前/最新版本、发布说明、下载大小；点击更新后 `api.applyUpdate()` 并订阅 `/api/update/stream` SSE 显示下载/校验/解压/重启阶段进度（仅下载阶段有真实百分比，其余显示不确定动画），SSE 断了或暂存完成后轮询 `/api/health` 直到版本号变化（180s 超时）再刷新页面；支持回滚 `api.rollbackUpdate`。
- **关键实现**：`EventSource(sseUrl("/api/update/stream"))`、`waitForNewVersion()`、`RESTART_TIMEOUT_MS=180_000`、`humanSize()`。
- **协作**：顶栏 `UpdateBadge` 用同一 `checkUpdate` 接口；toast 提示成功/失败。

---

### 十、业务组件（`components/`）

#### `components/transcript.tsx`

- **用途**：对话与任务会话共用的活动流渲染器。把 `Activity[]` 按规则分组：`user/intent` 右对齐气泡（intent 更换头像）、`result`（及 chat 模式的 `text`）为 Markdown 答案、`round` 为规划轮次分隔、`intercept_request` 渲染内联 `InterceptCard`（展示待审批工具与允许/拒绝按钮，按 summary 中 `#N` 提取 pending_id，加载持久化详情并校验真实状态）、`tool_use` 与按 `tool_use_id` 配对的 `tool_result` 合成 `ToolBlock`（折叠显示命令与结果预览，展开懒加载输入/输出全文，Bash `command` 解包），其余 `thinking/text` 归并成同 Worker 的 `msg`。按 Worker 着色标签（planner/agent/mainagent/work#N）。
- **关键实现**：`groupSteps()`、`useInView()`（IntersectionObserver 进入视口才拉详情，观察 `scroll-area-viewport`）、`fetchDetail(seq)` 回调由宿主注入（任务用 `activityDetail`，对话用 `conversationMsgDetail`）；`Markdown`、`ApprovalDetail`；审批卡片调用 `api.interceptGetOne/interceptDecide`。
- **协作**：被 `chat/page.tsx` 与 `tasks/.../sessions-tab.tsx` 使用；审批详情复用 `approval-records.tsx` 的 `ApprovalDetail`。

#### `components/approval-records.tsx`

- **用途**：审批记录/待审队列（全局、任务、内嵌三用）。`ApprovalRecords({taskId?})`：并行加载分页历史（`interceptHistoryPage` 或 `interceptTaskPage`）与独立待审队列（`interceptPending`，按任务过滤），标题区分「审批记录 / 拦截审批」；筛选：审批状态（denied/pending/allowed/timeout）、判定来源（模型/规则/未知）；待处理区与全部/筛选结果区各用 `ApprovalTable` 渲染；展开行显示 `ApprovalDetail`（工具、参数、匹配规则与原因、模型复核上下文 `ModelReviewContext`、裁决按钮「允许/拒绝」`interceptDecide`、来源任务/对话跳转 `interceptExecution` 定位）；分页 `TablePagination`；裁决有防重锁与乐观移除待审项。另导出 `ApprovalDetail` 供 `transcript.tsx` 内嵌。
- **关键实现**：`api.interceptHistoryPage/interceptTaskPage/interceptPending/interceptDecide/interceptDetail/interceptExecution`；列数随断点隐藏用 `useSyncExternalStore` 保持 colSpan 一致；`StatusBadge`、`CodeBlock`。
- **协作**：`system/intercept/approvals/page.tsx`、`tasks/.../intercept-tab.tsx`、`transcript.tsx`；定位能力配合 `approval-execution-focus.tsx`。

#### `components/approval-execution-focus.tsx`

- **用途**：从 URL `?approval=<id>` 定位回对应工具调用的三件套：`useApprovalFocus({taskId, conversationId})` 解析参数并用 `interceptExecution` 取原始执行（校验与当前会话/任务一致），提供 `close`（删除 query）与 `retry`；`useApprovalHistory()` 在已加载转写中找不到该调用时通过 `loadPage` 持续向前分页补齐历史（不拼接孤立节点），直到找到或报错；`ApprovalExecutionFocus` 渲染状态条（加载中/已展开/失败可重试/取消定位）。
- **关键实现**：循环分页与过期保护；`window.history.replaceState`。
- **协作**：被 `chat/page.tsx` 与 `sessions-tab.tsx` 调用，配合 `Transcript` 的定位展示。

#### `components/exploration-graph.tsx`

- **用途**：探索链路图画布（React Flow）。输入 `nodes/edges`，内部：把 `fact+origin` 显示为「起点」；折叠活跃 digest 覆盖的成员（`collapseDigestGraph` 重连线、去重、丢弃被替代 digest）；`computeLayout()` 按最长路径分层 + 重心排序（带环检测 DFS）自动布局，左侧起点→右侧漏洞；`ExploreNode` 为 Dify 风格节点卡（类型色、状态、优先级、摘要、图标）；点击节点打开 `NodeDetailSheet`（属性、payload、涉及资产、digest 覆盖成员、关联边），支持放大/缩小/适配视图（`Controls`、`MiniMap`、`Background`）；无节点显示空提示。
- **关键实现**：`@xyflow/react`（`ReactFlowProvider/useNodesState/useEdgesState`）；`relLabel/relColor`、`typeMeta`；`digestMemberIds()`、`prioTone()`；`StatusBadge`。
- **协作**：被 `tasks/.../graph-tab.tsx` 与 `findings/detail/lineage.tsx` 使用；`ui/sheet`、`ui/scroll-area`。

#### `components/agent-editor.tsx`

- **用途**：单个 Agent 的完整编辑器（抽屉与整页共用）。Tab：配置与提示词（系统提示词编辑、变量列表、版本历史查看与 `DiffView` 对比、重置默认、预览渲染 `previewAgentPrompt`；配置项按 Agent 类型显示：LLM 配置绑定、max_turns/run_seconds、web_search、interactive_shell；收尾提示词 `wrapup` 及其轮数、任务超时收尾 `task_timeout_wrapup` 仅 worker/planner；保存 `saveAgentConfig` 只提交展示字段）、收尾提示词、MCP（服务器可见性开关，`setAgentVisibility` 乐观更新失败回滚）、Skill（同）、Tools（按工具绑定开关 `saveTool`，流量/搜索工具受全局开关门控）、触发器（仅自定义 Agent：列表、增删改启停，`agentTriggers/createTrigger/updateTrigger/deleteTrigger`，保存 Agent 级触发配置 `saveAgentConfig`）。
- **关键实现**：`api.getAgent/mcpServers/skills/tools/settings/llmProfiles`、`saveAgentPrompt/resetAgentPrompt/saveAgentWrapup/resetAgentWrapup/saveAgentTaskTimeoutWrapup/resetAgentTaskTimeoutWrapup/previewAgentPrompt/setAgentVisibility/agentTriggers/createTrigger/updateTrigger/deleteTrigger`；`Markdown` 预览；`computeDiff()` 行级 diff。
- **协作**：被 `system/agents/page.tsx`（Suspense 内抽屉）与 `system/agents/detail/page.tsx` 使用。

#### `components/mention-textarea.tsx`

- **用途**：支持 `@` 提及的输入框（对话与任务主会话共用）。检测光标处活动提及（`activeMention`），按 `mentionSearch` 给出分类或经 `api.chatMentions(kind, query, signal, cursor)` 防抖 180ms 检索候选项，弹出 `Popover` 列表：键盘上下选择/回车/Tab 确认、Escape 关闭、中文输入法组合态处理、候选滚动入视；选中后替换为 `mentionToken` 并在文本中保留，`@` 分类可继续下钻；下方以 Badge 列出已选提及（`selectedMentions`）并可移除。
- **关键实现**：`lib/chat-mentions`（`activeMention/mentionSearch/mentionToken/selectedMentions/mentionKinds`）、`InputGroupTextarea`、`AbortController`、`requestAnimationFrame` 复位光标。
- **协作**：`chat/page.tsx`、`sessions-tab.tsx`；后端 `/chat/mentions`。

#### `components/side-question-workspace.tsx`

- **用途**：旁路提问（/btw）。`SideQuestionButton` 在 `side.enabled` 时显示入口按钮；`SideQuestionWorkspace` 在桌面端以 `ResizablePanel` 分栏、移动端以 `Drawer` 呈现 `SidePanel`：显示快照模型与捕获时间、已提问列表（Markdown 答案、状态标签、准备阶段提示 `preparationLabels`）、累计流式文本自动滚动、加载更早记录（`side.load` 游标分页）、清空确认、输入区（内联/堆叠两种布局，运行中可停止）。数据全部来自 `hooks/use-side-questions.ts`。
- **关键实现**：`useSideQuestions`、`useIsMobile`、`ResizablePanelGroup`、`Drawer`、`Markdown`。
- **协作**：`chat/page.tsx` 与 `sessions-tab.tsx` 各传 `/api/conversations/<id>` 或 `/api/tasks/<id>` 的 base URL。

#### `components/task-template-controls.tsx`

- **用途**：任务模板控件。`TaskTemplateControls` 提供模板选择/套用入口（把模板描述、目标、分类、拦截规则回填新建任务表单）并打开 `TaskTemplateManager` 抽屉：左侧模板列表 + 「新建」，右侧编辑草稿（名称、描述、目标、分类 Combobox、`AssetInterceptRulesEditor` 拦截规则），保存（新建 `createTaskTemplate`/更新 `updateTaskTemplate`）、删除确认（`deleteTaskTemplate`）、「另存为模板」用当前表单 `seed` 初始化新草稿；打开时加载 `api.taskTemplates/taskCategories`。
- **关键实现**：`TemplateDraft`、`TemplateSeed`；`api.taskTemplates/createTaskTemplate/updateTaskTemplate/deleteTaskTemplate`。
- **协作**：`tasks/page.tsx` 在 `CreateTaskSheet` 区域使用；`AssetInterceptRulesEditor`。

#### `components/task-llm-profile-chain.tsx`

- **用途**：任务 LLM 配置链编辑器：顺序列表（每行显示配置名+模型、角色徽标「当前/已跳过/备用 N」、上移/下移/移除按钮），多个配置以 `Combobox` 多选添加（可限制在大弹出层内 `portalContainer`）；另以 `Select` 选择当前生效配置；当当前项被移出时自动回退到首项。props 受控（`profiles/value/onValueChange/activeProfileId/onActiveProfileChange`）。
- **关键实现**：`ComboboxChips`、`Select`、`Badge`；`ProfileRoleBadge` 解释游标前配置不会被故障转移选中。
- **协作**：`tasks/detail/page.tsx`（Popover 内）与 `tasks/page.tsx`（新建任务表单）使用。

#### `components/todo-popover.tsx`

- **用途**：显示会话最近一次 `TodoWrite` 的内容：只在展开时通过宿主传入的 `fetchDetail(seq)` 拉取该步骤详情，从文本中截取 JSON 解析 `todos`，以 ☐/▶/✔ 标记展示（completed 划线），失败提示「解析 Todo 失败」；无 seq 时按钮禁用。
- **关键实现**：`Popover`、`useCallback` 加载。
- **协作**：`chat/page.tsx`（`conversationMsgDetail`）与 `sessions-tab.tsx`（`activityDetail`）传入各自详情获取函数。

#### `components/finding-retest-panel.tsx`

- **用途**：漏洞复测面板（详情页与任务复测 Tab 共用）。加载 `api.findingRetests(findingId)` 列表，展示每次复测的状态（等待启动/复测中/已完成/失败/已停止）、结论（仍可复现/已修复/无法确认）、说明与证据（Markdown）；有活动复测时每 3s 轮询，检测到状态由活动转为终态时回调 `onCompleted`；头部提供「复测中」会话链接与「发起复测」按钮（`FindingRetestDialog`）；`readOnly` 时隐藏发起入口；请求序号防乱序；空态/错误/骨架屏。
- **关键实现**：`FindingRetestDialog`、`api.findingRetests`、`stateMap`。
- **协作**：`findings/detail/page.tsx`、`tasks/.../retests-tab.tsx`。

#### `components/finding-retest-dialog.tsx`

- **用途**：发起复测弹窗：显示漏洞编号与名称，填写可选备注，提交 `api.startFindingRetest(findingId, notes)`，成功后关闭并 toast（区分新建或已在复测中）；提交锁防重复点击；打开才挂载、关闭清空。
- **关键实现**：`Dialog`、`Textarea`、`Spinner`。
- **协作**：`finding-retest-panel.tsx` 与 `findings/page.tsx` 直接使用。

#### `components/finding-traffic-panel.tsx`

- **用途**：漏洞「流量证据」面板。加载 `api.findingTraffic(findingId, contextTask)`，列出已绑定证据（角色：正常对照/漏洞证明/补充验证/辅助证据、备注、快照 URL/方法），支持上移/下移（`orderFindingTraffic`）、编辑角色与备注（`editFindingTraffic`）、移除（`removeFindingTraffic`）、点击预览（`TrafficEvidenceViewer`）、「添加证据」（`TrafficPickerDialog`）；`readOnly` 时不显示写操作；每次变更后 `onChanged` 通知父级刷新漏洞（如报告 stale 标记）。
- **关键实现**：`api.findingTraffic/editFindingTraffic/removeFindingTraffic/orderFindingTraffic`；`mutate()` 统一锁与错误回滚。
- **协作**：`findings/detail/page.tsx`；`TrafficPickerDialog`、`TrafficEvidenceViewer`。

#### `components/traffic-evidence-viewer.tsx`

- **用途**：流量证据查看弹窗：按 `bindingId` 拉取 `findingTrafficDetail`，Tab「请求 / 响应」，用 `HttpCodeBlock` 渲染头 + 正文，显示正文总字节与是否仅为预览，可「加载更多」（`findingTrafficBody` 按 `next_offset` 片段续取）与「下载完整正文」（`downloadFindingTrafficBody`）；二进制正文提示不渲染。另导出 `CapturedTrafficViewer` 供流量挑选弹窗预览原始捕获。
- **关键实现**：`api.findingTrafficDetail/findingTrafficBody/downloadFindingTrafficBody`；`Dialog`、`Tabs`。
- **协作**：`finding-traffic-panel.tsx`、`traffic-picker-dialog.tsx`。

#### `components/traffic-picker-dialog.tsx`

- **用途**：为漏洞挑选流量证据的弹窗：筛选 host/方法/关键词（250ms 防抖），分页（25 条）列出流量并排除已绑定项，支持勾选多条保存（`api.bindFindingTraffic(findingId, [{traffic_id}], contextTask)`），行内可打开 `CapturedTrafficViewer` 预览；底部显示已选数量并提交。
- **关键实现**：`api.traffic`、`api.bindFindingTraffic`；`Dialog`/`Checkbox`/`Table`/`Field`。
- **协作**：`finding-traffic-panel.tsx`。

#### `components/link-traffic-dialog.tsx`

- **用途**：反向绑定：流量台勾选流量后选择目标漏洞。搜索并分页列出漏洞（`api.findingsPage({page,pageSize:20,query})`，250ms 防抖），选中一个后 `api.bindFindingTraffic(finding_id, trafficIds.map(...))`，成功提示并回调 `onBound`；错误在弹窗内提示。
- **关键实现**：`api.findingsPage`、`api.bindFindingTraffic`。
- **协作**：`function/traffic/page.tsx`。

#### `components/http-code-block.tsx`

- **用途**：HTTP 报文高亮展示：`StartLine` 识别响应状态行（按状态码着色）或请求行（方法/路径/版本），`HeaderLine` 高亮头名与值，`HighlightedBody` 在空行之后自动判 JSON/HTML/纯文本并做轻量语法着色（`JsonBody`/`MarkupBody`）；每行带粘性行号，右上角提供「自动换行开关」与「复制报文」（`copyText`，失败提示 Ctrl/Cmd+A）两个 Tooltip 按钮；空报文显示「（空）」，`Ctrl/Cmd+A` 全选内容。
- **关键实现**：`replaceAll("\r\n","\n")` 后按首个空行切分头/正文；正则分词；`detectBodyFormat()`；最大高度 `calc(100vh-15rem)` 内部滚动。
- **协作**：`traffic/page.tsx`（响应/请求详情）与 `traffic-evidence-viewer.tsx`。

#### `components/markdown.tsx`

- **用途**：统一的 Markdown 渲染：`react-markdown` + `remark-gfm`，用 `components` 覆盖 h1–h4、p、ul/ol、strong、a（新窗口 + noreferrer）、hr、blockquote、pre、code（区分块级与行内）、table/th/td 的 Tailwind 样式（项目未装 typography 插件）。
- **关键实现**：剥离 `node` 属性；外层 `space-y-1.5`。
- **协作**：漏洞详情、发现表格、报告 Tab、Agent 编辑器预览、旁路提问、复测面板、转写答案等多处。

#### `components/asset-dsl-search.tsx`

- **用途**：资产 DSL 搜索框（全局资产页与任务测试资产 Tab 共用）。等宽输入框（占位示例 `domain=example AND status_code>=400`），按光标上下文给出字段名/操作符/逻辑词（AND/OR）自动补全浮层，字段带说明文案，`↑/↓/Tab/Enter/Escape` 键盘选择与插入，鼠标悬停高亮、失焦延迟关闭；输入框下方状态行显示「搜索中… / 找到 N 条 / 错误信息」。
- **关键实现**：受控 props `{query, onChange, loading, error, count?}`；内置 `DSL_FIELDS` 字段表与 `getDslSuggestions()/applyDslSuggestion()`；浮层为绝对定位 div（非 portal），`KIND_STYLE` 区分字段/操作符/逻辑词颜色。
- **协作**：`function/assets/page.tsx` 与 `tasks/.../assets-tab.tsx`，两处搜索外观与行为一致；查询语法由后端资产检索接口解析。

#### `components/scope-text-editor.tsx`

- **用途**：企业资产范围文本编辑器：多行 Textarea（8 行等宽字体，示例占位），接收父级已解析的 `ParsedCompanyScopeText`，展示「已识别 N 条」并按类型（域名/IP/CIDR/ICP/关键词）显示 Badge 计数；有错误时高亮并列出前 5 行错误及剩余数量。
- **关键实现**：`Field/FieldLabel/FieldDescription/FieldError`、`Badge`。
- **协作**：`assets/page.tsx`、`tasks/.../assets-tab.tsx`；解析逻辑在 `lib/company-scope.ts`。

#### `components/asset-intercept-rules-editor.tsx`

- **用途**：任务级资产拦截/允许规则的受控多行编辑器（`value: AssetInterceptRuleInput[]`）：每行「动作（拦截/允许）+ 类型（7 种 exact/fuzzy/cidr）+ 匹配内容（按类型给占位符）+ 备注 + 删除」，末尾「添加一条」；不自带持久化，由宿主决定提交。导出 `ASSET_INTERCEPT_KIND_OPTIONS`。
- **关键实现**：刻意使用原生 `NativeSelect` 避免 shadcn Select 的 portal 导致 Sheet 误关。
- **协作**：`tasks/page.tsx`（新建任务表单）、`task-template-controls.tsx`（模板编辑）。

#### `components/status-badge.tsx`

- **用途**：按 `domain`（task/engine/finding/severity/intercept 等）与值从 `lib/status.ts` 取文案与色调，渲染带边框徽标，可选前置圆点；另导出 `ToneDot`。
- **关键实现**：`statusMeta(domain, value)`、`toneClasses`、`toneDot`；`cn` 合并自定义类。
- **协作**：任务、发现、审批、资产、仪表盘、探索图等几乎所有状态展示处。

#### `components/table-pagination.tsx`

- **用途**：通用表格分页条：左侧页大小 Select（默认 10/20/50）、「from–to / 共 N 条」；右侧 `Pagination` 数字页码（`pageWindows` 生成省略号窗口）、上一页/下一页按钮；页码越界时回调修正。
- **关键实现**：`useRef` 保存回调避免 effect 抖动；`Pagination*` 原子组件。
- **协作**：`findings/page.tsx`、`tasks/page.tsx`、`approval-records.tsx`。

#### `components/copy-button.tsx`

- **用途**：统一复制按钮：`copyText`（非安全上下文自动降级），成功后图标短暂变对勾并 toast（可定制 `successMessage`），失败提示手动复制；`text` 为空时禁用；可定制 `label/size/variant/className`。
- **关键实现**：`Button`、`toast`、定时器清理。
- **协作**：漏洞表格展开行与漏洞详情报告头部。

#### `components/simple-icon.tsx`

- **用途**：把 `simple-icons` 的 `{title, path}` 渲染为 24×24 SVG（带 `aria-label` 与 `<title>`），默认 `size-5 fill-foreground`。
- **关键实现**：透传 SVG props。
- **协作**：仅 `sidebar/sidebar-support-card.tsx` 使用。

#### `components/date-range-picker.tsx`

- **用途**：日期范围选择器（`react-day-picker` 的 `Calendar mode="range"` 包在 Popover 里，默认近 30 天，可受控或非受控）。当前未发现任何引用，属 UI 模板遗留件。
- **关键实现**：`date-fns` 的 `format/subDays`。
- **协作**：无调用方；保留备用。

#### `components/calendar/event-calendar-views.tsx`

- **用途**：FullCalendar 的样式覆盖配置集合（日行列表项事件、行事件、更多链接、拖拽调整柄、触控柄、窄屏字号等 `CalendarOptions` 类名函数），属模板遗留；仓库内无引用，也未在页面挂载 `@fullcalendar/react`。
- **关键实现**：`@fullcalendar/react` 类型、`cn`、常量类名（`rowPointerResizerClass` 等）。
- **协作**：无调用方（`components/calendar/` 目录仅此文件）。

---

## components/ui 通用组件简表

> `components/ui/` 以 shadcn/ui（Radix/base-ui 封装）为主，共 63 个组件文件。下表先列出**非 shadcn 标准件或经项目自研改造**的通用组件（与业务密切相关），随后给出**全量清单**使每个文件都有归属。

| 组件（文件） | 用途 |
| --- | --- |
| `SortableHead`（`sortable-head.tsx`） | 可点击切换排序的 `TableHead`：非激活显示上下双箭头，激活显示方向箭头，带 `aria-sort` 与无障碍操作文案；供流量台等表格做排序表头。 |
| `Spinner`（`spinner.tsx`） | 统一的 `Loader2Icon` 旋转加载图标（`role="status"`），按钮内联或页面加载态复用。 |
| `Combobox` 系列（`combobox.tsx`，基于 `@base-ui/react`） | 可搜索下拉选择器：`Combobox`、`ComboboxInput/Content/List/Item/Empty/Group/Label/Separator`，以及多选场景的 `ComboboxChips/Chip/ChipsInput/Value` 与 `useComboboxAnchor`；任务分类/来源任务/企业/LLM 配置链/模板分类使用。 |
| `Empty` 系列（`empty.tsx`） | 空态占位：`Empty`、`EmptyHeader`、`EmptyMedia`、`EmptyTitle`、`EmptyDescription`、`EmptyContent`；用于审批、复测、流量证据、旁路提问等空列表。 |
| `Field` 系列（`field.tsx`） | 表单字段语义化组合：`FieldSet/FieldLegend/FieldGroup/Field/FieldLabel/FieldTitle/FieldDescription/FieldSeparator/FieldError/FieldContent`，统一标签、说明、错误与 `data-invalid` 样式；发现、资产、工具、通知表单广泛使用。 |
| `Item` 系列（`item.tsx`） | 列表项卡片：`ItemGroup/ItemSeparator/Item/ItemMedia/ItemContent/ItemTitle/ItemDescription/ItemActions/ItemHeader/ItemFooter`；任务页等少量使用。 |
| `InputGroup` 系列（`input-group.tsx`） | 输入框组：`InputGroup`、`InputGroupAddon`、`InputGroupButton`、`InputGroupText`、`InputGroupInput`、`InputGroupTextarea`，支持前后缀图标/按钮；`MentionTextarea`、`Combobox`、搜索框、旁路提问输入使用。 |
| `NativeSelect`（`native-select.tsx`） | 原生 `<select>` 封装（`NativeSelectOption/OptGroup`），用于抽屉/弹窗内部避免下拉 portal 误关；资产拦截规则编辑器、模板管理、总览测试范围使用。 |
| `Marker` 系列（`marker.tsx`） | 轻量分隔/标记行：`Marker`（default/separator/border 变体，支持 `asChild`）、`MarkerIcon`、`MarkerContent`；当前仅作为 UI 套件保留（业务页面未引用）。 |
| `Message` 系列（`message.tsx`） | 消息布局原子件：`MessageGroup/Message/MessageAvatar/MessageContent/MessageHeader/MessageFooter`，支持 `align=start/end`；当前未被业务引用（对话渲染由 `transcript.tsx` 自实现）。 |
| `Bubble` 系列（`bubble.tsx`） | 气泡样式原子件：`BubbleGroup/Bubble/BubbleContent/BubbleReactions`，7 种 `variant`（default/secondary/muted/tinted/outline/ghost/destructive）；当前未引用。 |
| `Attachment` 系列（`attachment.tsx`） | 附件卡原子件：`Attachment/AttachmentMedia/Content/Title/Description/Actions/Action/Trigger/Group`，含 `state`（idle/uploading/processing/error/done）与尺寸/方向变体；当前未引用（对话附件 chip 由 `chat/page.tsx` 自行渲染）。 |
| `MessageScroller` 系列（`message-scroller.tsx`） | 基于 `@shadcn/react/message-scroller` 的消息滚动容器：`MessageScrollerProvider/Root/Viewport/Content/Item/Button` 与相关 hooks，内置自动贴底/回到底部按钮；当前未引用（贴底逻辑由 `chat/page.tsx`、`transcript.tsx` 自行实现）。 |
| `Kbd` / `KbdGroup`（`kbd.tsx`） | 键盘按键样式原子件；当前未被引用（搜索框自行内联 `<kbd>`）。 |
| `DirectionProvider`（`direction.tsx`） | RTL/LTR 方向上下文与 `useDirection`；当前未被引用。 |

### components/ui 全量清单（63 个文件）

| 文件 | 类别 | 用途 |
| --- | --- | --- |
| `accordion.tsx` | shadcn | 可折叠手风琴面板（`Accordion` / `AccordionItem` / `Trigger` / `Content`） |
| `alert-dialog.tsx` | shadcn | 强确认模态对话框（用于删除等破坏性操作确认） |
| `alert.tsx` | shadcn | 页内提示条（默认 / destructive 两种色调） |
| `aspect-ratio.tsx` | shadcn | 固定宽高比的媒体容器 |
| `attachment.tsx` | 自研 | 附件卡原子件（见上表） |
| `avatar.tsx` | shadcn | 头像与回退占位（`Avatar` / `Image` / `Fallback`） |
| `badge.tsx` | shadcn | 徽标/标签样式（`Badge` + `badgeVariants`） |
| `breadcrumb.tsx` | shadcn | 面包屑导航 |
| `bubble.tsx` | 自研 | 气泡样式原子件（见上表） |
| `button-group.tsx` | shadcn | 按钮组容器与分隔符 |
| `button.tsx` | shadcn | 基础按钮（cva 变体：default / destructive / outline / secondary / ghost / link 及尺寸） |
| `calendar.tsx` | shadcn | 日历选择器（基于 react-day-picker） |
| `card.tsx` | shadcn | 卡片容器（`Card` / `Header` / `Title` / `Description` / `Content` / `Footer`） |
| `carousel.tsx` | shadcn | 轮播（基于 embla-carousel-react） |
| `chart.tsx` | shadcn | Recharts 图表封装（`ChartContainer` / `ChartTooltip` / `ChartLegend`，注入 CSS 变量主题） |
| `checkbox.tsx` | shadcn | 复选框（基于 base-ui） |
| `collapsible.tsx` | shadcn | 可展开/收起区域原语 |
| `combobox.tsx` | 自研 | 可搜索下拉选择器（见上表） |
| `command.tsx` | shadcn | 命令面板（基于 cmdk；全局搜索 ⌘J 等处使用） |
| `context-menu.tsx` | shadcn | 右键上下文菜单 |
| `dialog.tsx` | shadcn | 通用模态对话框 |
| `direction.tsx` | 自研 | 方向上下文（见上表，未引用） |
| `drawer.tsx` | shadcn | 底部/侧边抽屉（基于 vaul） |
| `dropdown-menu.tsx` | shadcn | 下拉菜单（复选框项、子菜单、快捷键提示等） |
| `empty.tsx` | 自研 | 空态占位族（见上表） |
| `field.tsx` | 自研 | 表单字段语义化组合（见上表） |
| `hover-card.tsx` | shadcn | 悬停卡片浮层 |
| `input-group.tsx` | 自研 | 输入框前后缀组合（见上表） |
| `input-otp.tsx` | shadcn | 一次性验证码分格输入 |
| `input.tsx` | shadcn | 单行输入框 |
| `item.tsx` | 自研 | 列表项卡片族（见上表） |
| `kbd.tsx` | 自研 | 键盘按键样式（见上表，未引用） |
| `label.tsx` | shadcn | 表单标签 |
| `marker.tsx` | 自研 | 分隔/标记行（见上表） |
| `menubar.tsx` | shadcn | 桌面应用式菜单栏 |
| `message-scroller.tsx` | 自研 | 消息滚动容器（见上表，未引用） |
| `message.tsx` | 自研 | 消息布局原子件（见上表，未引用） |
| `native-select.tsx` | 自研 | 原生 `<select>` 封装（见上表） |
| `navigation-menu.tsx` | shadcn | 导航菜单（含下拉面板、视口） |
| `pagination.tsx` | shadcn | 分页条（含上一页/下一页/省略号） |
| `popover.tsx` | shadcn | 点击触发的浮层 |
| `progress.tsx` | shadcn | 进度条 |
| `radio-group.tsx` | shadcn | 单选按钮组 |
| `resizable.tsx` | shadcn | 可拖拽调整大小的面板组（react-resizable-panels） |
| `scroll-area.tsx` | shadcn | 自定义滚动条容器 |
| `select.tsx` | shadcn | 下拉选择（基于 base-ui，含 `SelectTrigger/Content/Item/Label/Separator`） |
| `separator.tsx` | shadcn | 分隔线 |
| `sheet.tsx` | shadcn | 侧滑面板（`SheetContent` 支持四方向） |
| `sidebar.tsx` | shadcn | 侧边栏体系（`SidebarProvider` / `Sidebar` / `SidebarTrigger` / 菜单项 / Cookie 持久化展开态，约 22KB） |
| `skeleton.tsx` | shadcn | 骨架屏占位 |
| `slider.tsx` | shadcn | 滑块 |
| `sonner.tsx` | shadcn | 全局 Toast 容器（封装 sonner，跟随主题） |
| `sortable-head.tsx` | 自研 | 可排序表头（见上表） |
| `spinner.tsx` | 自研 | 加载旋转图标（见上表） |
| `switch.tsx` | shadcn | 开关 |
| `table.tsx` | shadcn | 表格原语（`Table` / `Header` / `Body` / `Row` / `Head` / `Cell` / `Caption`） |
| `tabs.tsx` | shadcn | 选项卡（`Tabs` / `List` / `Trigger` / `Content`） |
| `textarea.tsx` | shadcn | 多行文本域 |
| `toggle-group.tsx` | shadcn | 一组互斥/多选的切换按钮 |
| `toggle.tsx` | shadcn | 双态切换按钮 |
| `tooltip.tsx` | shadcn | 提示气泡 |

---

## 附：数据与状态约定速记

- **状态文案与配色**：统一由 `web/src/lib/status.ts` 的 `statusMeta(domain, value)`、`toneClasses`、`toneDot` 提供，`StatusBadge` 只是渲染壳；新增状态需在该表登记。
- **排序偏好**：`web/src/lib/sort-preference.ts` 的 `useStoredSortPreference` 把 `{field, direction}` 持久化到 localStorage，任务列表、任务发现、流量台共用。
- **发送键位**：`web/src/lib/chat-send-mode.ts`（localStorage）由系统配置页写入、对话页与任务会话读取。
- **实时通道**：任务会话 SSE（`/api/tasks/<id>/stream`，经 `EventSource` + `since` 游标，自愈重连）、系统日志 SSE（`/api/logs/stream`）、更新进度 SSE（`/api/update/stream`）；其余均轮询。
- **审批定位链路**：`approval-records.tsx` 中 `ApprovalOrigin` 生成带 `?approval=<id>` 的跳转链接 → 目标页 `useApprovalFocus` 解析并用 `interceptExecution` 校验来源 → `ApprovalExecutionFocus` 显示状态 → 配合 `useApprovalHistory` 补齐分页直到定位到对应 `tool_use` 步骤。
- **未使用/遗留文件**：`components/date-range-picker.tsx`、`components/calendar/event-calendar-views.tsx`、`app/(main)/_components/sidebar/nav-documents.tsx`、`nav-secondary.tsx`、`sidebar-support-card.tsx`（仅导入未渲染）、以及 `components/ui` 中 `message`/`bubble`/`attachment`/`marker`/`message-scroller`/`kbd`/`direction`。这些不影响构建，后续可清理或启用。
