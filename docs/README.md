# ARTEX 项目文档索引

本目录是 ARTEX 的代码分析与说明文档，包含 2 篇综述文档（功能模块、核心原理）、9 篇逐文件说明（覆盖仓库全部 600 个文件）、1 篇技术讲解（对比普通智能体与创新突破）以及 1 篇既有设计说明 `漏洞流量证据.md`（保持原样）。建议阅读顺序：

1. 想了解**系统能做什么** → [功能模块说明.md](功能模块说明.md)
2. 想了解**内部怎么运转** → [核心工作原理.md](核心工作原理.md)
3. 想查**某个文件是干什么的** → [文件说明/](文件说明/) 下对应的一篇（见下表）

> 部署、配置、升级与许可信息仍以仓库根 [README.md](../README.md) 为准；本文档不重复抄录安装步骤。

---

## 1. 文档清单

| 文档 | 内容 | 适合谁 |
| --- | --- | --- |
| [功能模块说明.md](功能模块说明.md) | 按业务模块说明功能范围、入口 API、数据表、前端页面；含模块总览表、路由/设置/工具/数据表附录 | 产品、测试、新加入的开发者 |
| [核心工作原理.md](核心工作原理.md) | 进程模型、启动装配、双图状态机、探索引擎调度、Agent 运行时、LLM 调用链、压缩、流量代理、证据、审批拦截、SSE、通知、归档、旁路问答、自更新、并发一致性、不变量 | 后端/架构开发者 |
| [文件说明/02-入口与agent包.md](文件说明/02-入口与agent包.md) | `cmd/artex/`、`config/`、`agent/` 逐文件说明（56 个文件） | 后端开发者 |
| [文件说明/03-db数据层.md](文件说明/03-db数据层.md) | `db/` 逐文件说明 + `schema.sql` 数据表域划分与迁移约定（97 个文件） | 后端开发者、DBA |
| [文件说明/04-server核心与引擎调度.md](文件说明/04-server核心与引擎调度.md) | `server/` 核心：HTTP 装配、Manager、Engine 调度、超时收尾、编排、调度器、日志、DTO（13 个源文件 + 9 个测试） | 后端开发者 |
| [文件说明/05-server接口与业务功能.md](文件说明/05-server接口与业务功能.md) | `server/` 其余全部业务路由与后台协程文件（42 个源文件 + 39 个测试） | 后端开发者 |
| [文件说明/06-流量证据与安全支撑包.md](文件说明/06-流量证据与安全支撑包.md) | `traffic/`、`evidence/`、`enrich/`、`guard/`、`intercept/`、`report/`（25 个文件） | 安全/后端开发者 |
| [文件说明/07-LLM池通知与自更新等基础包.md](文件说明/07-LLM池通知与自更新等基础包.md) | `llmpool/`、`llmrec/`、`mcphttp/`、`notify/`、`sidequestion/`、`selfupdate/`（52 个文件） | 后端开发者 |
| [文件说明/08-web页面与业务组件.md](文件说明/08-web页面与业务组件.md) | `web/src/app/**` 全部页面 + `web/src/components/**` 业务组件 + `components/ui` 全量清单（约 154 个文件） | 前端开发者 |
| [文件说明/09-web基础库与工程配置.md](文件说明/09-web基础库与工程配置.md) | `web/src/lib/**`（API 客户端/类型/Mock/偏好/主题）、hooks、stores、样式、导航、构建配置与静态资源（56 个文件） | 前端开发者 |
| [文件说明/10-根目录脚本与内置技能.md](文件说明/10-根目录脚本与内置技能.md) | 根目录构建/启动/安装/更新脚本、Dockerfile、Compose、CI 发布流、`skills/` 内置技能（42 个文件） | 运维、贡献者 |
| [ARTEX技术讲解-对比普通智能体与创新突破.md](ARTEX技术讲解-对比普通智能体与创新突破.md) | 与普通 LLM 智能体做安全检测的差异总表、十项关键创新（双图、事件驱动多角色、共享 todolist、过程级信息交换、流量录制与证据链、三级拦截、图谱压缩、可靠性工程、人在环路、LLM 治理）及代码索引 | 技术评审、架构分享、二次开发 |
| [漏洞流量证据.md](漏洞流量证据.md) | （既有）漏洞多流量证据、`agent_traffic_binding` 开关与报告 Agent 工作流说明 | 功能设计参考 |

---

## 2. 仓库目录地图

```
ARTEX/
├── cmd/artex/           后端入口 main.go（参数解析、自更新引导、信号与退出码）
├── config/              配置定位与解析（config.json、ARTEX_PG_DSN、SkillDir）
├── agent/               Agent 运行时（norma SDK）：goals/planner/worker/mainagent/chat、
│                        双图工具集 ToolSet、LLM Provider 与装饰、压缩、截断与取消原因
├── server/              HTTP 服务与业务：路由、JWT、SSE、Manager（任务托管）、Engine（调度）、
│                        编排、调度器、以及全部业务接口（任务/资产/漏洞/LLM/拦截/通知/对话/技能…）
├── db/                  PostgreSQL 数据层：pgx 连接池、内嵌 schema.sql 幂等迁移、双图与各域读写
├── traffic/             MITM 流量录制代理（go-mitmproxy）+ SQLite/FTS5 + blob + 归档/回收
├── evidence/            漏洞证据内容寻址留存（evidence/blobs）与 GC
├── enrich/              DNS/HTTP 资产异步补全引擎
├── guard/               安全边界钩子（PreToolUse/PostToolUse 审计与拦截接入）
├── intercept/           工具调用拦截审批：规则匹配、模型裁判、人工审批、Trace 审计
├── llmpool/             LLM 故障转移池与熔断健康注册表
├── llmrec/              LLM 用量/记录装饰器与原始报文捕获
├── mcphttp/             远程 MCP 客户端（Streamable HTTP / 旧版 SSE）
├── notify/              通知渠道与渲染/过滤/脱敏/SSRF 防护（钉钉/飞书/企微/Telegram/Webhook/邮件）
├── report/              报告渲染（Markdown/CSV/证据章节）
├── selfupdate/          页面一键更新：Release 下载、SHA256、冒烟、暂存换装与回滚
├── sidequestion/        /btw 旁路问答：快照捕获、上下文预算、单次完成
├── skills/              内置技能包（api-recon、playwright-cli、scopesentry）
├── web/                 Next.js 16 前端（App Router 静态导出，产物内嵌进后端二进制）
├── screenshots/         README 截图资源
├── docs/                本文档目录
├── .github/workflows/   release.yml（推 v* tag 构建多平台 zip 与 Docker 镜像）
└── （根目录脚本）        build.sh / start.sh / start.bat / install.sh / update.sh / reset-password.sh /
                         dev.sh / Dockerfile / docker-compose*.yml / config.example.json / go.mod …
```

**代码规模速览**（按目录统计的文件数，不含 `node_modules` 与构建产物）：

| 目录 | 文件数 | 其中 Go 源文件 | 其中 Go 测试 | 说明 |
| --- | ---: | ---: | ---: | --- |
| `agent/` | 52 | 28 | 24 | 智能体运行时与工具集 |
| `cmd/` | 2 | 1 | 1 | 入口 |
| `config/` | 2 | 1 | 1 | 配置 |
| `db/` | 97 | 49 | 47 | 数据层（含 `schema.sql`） |
| `server/` | 103 | 55 | 48 | HTTP 服务、Manager、Engine 与业务接口 |
| `traffic/` | 10 | 3 | 7 | 流量代理与存储 |
| `notify/` | 26 | 15 | 11 | 通知渠道 |
| `sidequestion/` | 10 | 4 | 2 | 旁路问答（含 4 份设计/验证文档） |
| `selfupdate/` | 6 | 4 | 2 | 自更新 |
| `intercept/` | 7 | 4 | 3 | 拦截审批 |
| `llmpool/`、`llmrec/` | 4 + 4 | 2 + 2 | 2 + 2 | LLM 池与记录 |
| `evidence/`、`guard/`、`mcphttp/`、`report/`、`enrich/` | 3 / 2 / 2 / 2 / 1 | 1 / 1 / 1 / 2 / 1 | 2 / 1 / 1 / 0 / 0 | 小包 |
| `web/` | 210 | — | — | Next.js 前端（页面、业务组件、ui 套件、lib、配置、静态资源） |
| `skills/` | 21 | — | — | 内置技能与脚本 |
| `screenshots/` | 15 | — | — | README 截图 |
| `.github/` | 1 | — | — | 发布工作流 |
| 根目录 | 20 | — | — | 构建/启动/安装脚本、compose、go.mod、README 等 |

---

## 3. 按任务查文档

| 我要… | 去哪里看 |
| --- | --- |
| 新增一个任务相关 API | 功能模块说明 §2；文件说明/05（`server/server.go`、`task_control.go`）；核心工作原理 §3.3、§4 |
| 理解 planner/worker 为什么这样调度 | 核心工作原理 §4；文件说明/04（`engine.go`、`engine_timeout.go`）；文件说明/02（`planner.go`、`worker.go`） |
| 改数据库表或迁移 | 文件说明/03 顶部「数据表域划分」与「幂等迁移约定」；核心工作原理 §17.2 |
| 排查 LLM 切换/熔断/用量 | 核心工作原理 §6；文件说明/07（`llmpool/`、`llmrec/`）；文件说明/05（`task_llm.go`、`llmpool.go`、`llmretry.go`） |
| 排查审批/拦截 | 核心工作原理 §10；文件说明/06（`guard/`、`intercept/`）；文件说明/05（`intercept.go`、`task_intercept.go`） |
| 看流量录制与证据 | 核心工作原理 §8、§9；文件说明/06（`traffic/`、`evidence/`）；`docs/漏洞流量证据.md` |
| 改前端页面 | 文件说明/08（页面与业务组件）、文件说明/09（API 客户端、类型、Mock、主题） |
| 排查通知推送 | 核心工作原理 §12；文件说明/07（`notify/`）；文件说明/05（`notifier.go`、`notify_api.go`） |
| 理解在线更新/回滚 | 核心工作原理 §15；文件说明/07（`selfupdate/`）；文件说明/10（`start.sh`、`build.sh`、`release.yml`） |
| 构建、部署、发布 | 文件说明/10；根 README「安装」「更新升级」章节 |

---

## 4. 截图资源（`screenshots/`）

| 文件 | 内容 | 文件 | 内容 |
| --- | --- | --- | --- |
| `dashboard.png` | 仪表盘 | `tasks.png` | 任务列表 |
| `sessions.png` | 任务执行过程（会话/工具调用） | `graph.png` | 探索链路图 |
| `findings.png` | 发现 | `assets.png` | 资产 |
| `assets_test.png` | 资产覆盖图 | `traffic.png` | 流量录制 |
| `chat.png` | 人在环路对话 | `agents.png` | Agent 管理 |
| `llm.png` | LLM 配置 | `intercept.png` | 拦截审批 |
| `logs.png` | 后端日志 | `wx.png` | 微信公众号二维码 |
| `.gitkeep` | 目录占位 | | |

---

## 5. 文档约定与维护

- **逐文件说明**统一格式：文件清单速查表（文件 | 行数 | 一句话用途）→ 逐文件小节（**用途 / 关键类型·函数 / 依赖与协作 / 备注**）→ 测试文件一览。
- 行数为文档生成时实测值，仅作规模参考；文件增删改后请同步对应小节与速查表。
- 文中 `path:line` 或函数名以当前代码为准；若描述与代码不一致，以代码为准并欢迎修正文档。
- 新增 Go 包时：在同目录包的 `doc.go` 式顶部注释说明包职责，并在 `docs/文件说明/` 对应文档补充文件条目。
- 新增前端页面/组件时：更新 [文件说明/08-web页面与业务组件.md](文件说明/08-web页面与业务组件.md) 的「路由与页面对照表」。
