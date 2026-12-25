---
name: sidecar-devbench
description: >-
  Language-agnostic, domain-agnostic architecture and implementation methodology for building
  a zero-invasion companion developer workbench (local launcher scaffold + full-pipeline debugger)
  for complex, multi-module, multi-environment, or multi-dependency projects.
  Use when designing, scaffolding, or upgrading a project's local dev launcher, interactive CLI/TUI,
  isolated runtime environment, traffic proxy, protocol peer simulator, non-invasive breakpoint debugger,
  workspace snapshot/rollback system, or MCP-enabled debugging control plane.
  Do not use for trivial single-file scripts, simple libraries that only need unit tests, or when
  merely operating an already-built project-specific debugger.
---

# Sidecar DevBench — 零侵入伴生开发台方法论

一套**与编程语言、业务领域无关**的工程范式，用于为架构较复杂、模块较多、运行矩阵繁琐或存在昂贵/不可控外部依赖的项目，构建**「本地开发启动脚手架 + 全链路断点调试器 + 人机共治控制面」一体化**的伴生开发台。

核心思想：**启动器即注入点（Launcher as Injection Point）**。日常开发启动脚手架与深度调试器共享同一个零侵入伴生引擎——启动器在拉起宿主进程时统一完成隔离与边界重定向，调试器因此无需改动宿主一行代码即可接管全链路观测、确定性回放与阻塞断点。

---

## 1. 适用判定

**适合引入（满足 2 条及以上即可按需分层落地）：**
- 启动/构建参数存在组合矩阵（环境 × 地区 × 端 × 构建变体 × 服务组合），命令易忘或散落在文档与脚本里。
- 项目由多进程、多端（桌面/移动/Web/服务端）或多服务协作，排查跨边界问题需要翻多处日志。
- 存在**慢、贵、不稳定或有真实副作用**的外部依赖（计费 API、第三方 SaaS、LLM、消息推送、支付网关、真实设备）。
- 希望开发过程不污染日常数据、系统 `/etc/hosts` 或项目自身的 Git 工作树。
- 希望 Coding Agent 能以结构化方式自主拉起隔离环境、构造场景、抓取载荷与验证回归，而不靠翻日志盲猜。

**不适合引入：**
- 单文件脚本、纯算法/纯工具库（直接写单元测试更高效）。
- 已有轻量、闭环且无隔离/拦截痛点的简单单体项目。

---

## 2. 八条架构不变量（Architecture Invariants）

无论目标项目使用何种语言或技术栈，设计伴生开发台时都应守住以下 8 条不变量：

1. **零侵入共生（Zero-Invasion Sidecar）**
   - 伴生工具放在宿主仓库的独立子目录并作为独立 Git 仓库维护，通过宿主本地 `.git/info/exclude` 隐藏，根目录最多放置一个极薄的转发入口脚本（如 `./dev`、`./ec`）。
   - 不向宿主提交调试代码，不修改宿主 `.gitignore`，不将调试开关塞进宿主生产分支。

2. **零或极简外部运行时依赖（Minimal Runtime Footprint）**
   - 核心引擎优先使用宿主生态已安装语言的原生运行时能力（例如 Node 22+ 原生运行 TS、Python 标准库、Go 单二进制），尽量做到 **0 外部运行时依赖**，避免与宿主依赖树冲突或增加维护负担。
   - 若包含富交互 Web GUI，将其构建产物与核心运行时彻底解耦，确保核心 CLI/API/MCP 随时开箱即用。

3. **启动器即注入点 + 三层隔离（Layered Sandbox Injection）**
   - **状态隔离**：独立数据目录、独立配置 Profile、可选独立 `HOME`、独立端口段，绝不碰开发者日常使用的数据。
   - **网络/域名隔离**：测试服域名映射优先使用进程级隔离（如 Linux `bwrap` 私有 `/etc/hosts` 或本地代理），不修改全局 `/etc/hosts`，同时保持正常 HTTPS SNI 与证书校验。
   - **副作用隔离**：对文件目录或本地状态库采用旁路快照（如独立 bare `GIT_DIR` + `--work-tree` 的 Shadow-Git），高危操作前自动存档，回滚前先打安全快照，绝不污染业务仓库自带的 `.git`。

4. **声明式动作规格（Declarative Action Spec）**
   - 所有日常开发/构建/联调动作统一建模为强类型 `ActionSpec` 数据结构，而非硬编码命令字符串。
   - 一份 Spec 同时派生：**交互式 TUI 菜单**、**非交互直达 CLI**、**环境体检 `status`**、**记忆复跑 `last`**、**进程回收 `stop`** 以及**等效 CLI 命令回显**。

5. **双层拦截 + Fail-Open + 防超时协同（Dual-Layer Interception）**
   - **外部边界层**：明文本地反向代理拦截昂贵/外部上游流量；协议级对端仿真器（Peer Simulator）在本地伪装不同来源并闭环验证真实出站。
   - **内部扩展层**：借助宿主既有的插件、中间件、拦截器或 AOP 扩展点挂入轻量外置探针，区分**阻塞式断点**（可暂停、改写、中止、转 Dry-Run）与**异步只读观测**（Fire-and-Forget）。
   - **Fail-Open 原则**：调试台未启动或不可达时，外置探针必须静默放行，绝不破坏宿主正常运行。
   - **防超时协同**：启动器以调试模式拉起宿主时，必须同步放宽宿主侧的请求超时、心跳、重试与租约阈值，防止断点暂停触发误杀或级联重试。

6. **三态执行 + 确定性回放（Tri-Mode & Deterministic Replay）**
   - 统一抽象三种调试模式：`passthrough`（透传，仅命中勾选断点暂停）、`dry-run`（短路外部昂贵/有副作用依赖，零成本验证上游组装）、`step`（关键阶段单步暂停）。
   - 提供**脚本化响应队列（Scripted Stub / Dry-Run Queue）**，将依赖外部不确定服务的多轮交互转化为 0 成本、100% 确定性的离线闭环回归。

7. **统一因果时间线 + 归一化语义比对（Unified Causal Timeline & Semantic Diff）**
   - 将代理流量、内部探针事件、仿真对端帧、宿主日志与状态快照全部汇入同一条带单调 `seq` 与因果键（`traceId` / `runId` / `sessionId`）的 **EventBus + JSONL Timeline**。
   - 对多协议/多方言载荷先做结构归一化（Normalization），再提供语义级 Diff 与拓扑/树视图，而非原始大 JSON 文本比对。

8. **单核引擎 + 人机四面控制平面（Single Core + Quad Control Plane）**
   - 所有状态机、隔离启动、拦截与观测逻辑收敛在单一 `Core Engine` 中；对外只暴露薄适配层：
     1. **CLI / TUI**（人日常高频启停与一键复跑）
     2. **HTTP API + WebSocket + Web GUI**（人可视化排查时间线、操作断点、看 Diff）
     3. **MCP Server（Streamable HTTP + stdio）**（Coding Agent 自动化拉环境、发请求、控断点、查时间线与 Diff）
     4. **项目专属 Usage Skill**（沉淀高频调试 Recipes，让 Agent 开箱复用）

---

## 3. 渐进式演进分级（Tier 1 → Tier 2 → Tier 3）

不要为一上来并不需要完整调试器的项目过度设计。按痛点分阶段演进，但从 Tier 1 起就保持 `Core Engine` 与控制面解耦，确保平滑升级不返工：

| 级别 | 定位 | 核心交付物 | 何时启用 |
|---|---|---|---|
| **Tier 1** | **零侵入伴生脚手架** | 独立目录 + 薄入口脚本 + `ActionSpec` + TUI/CLI + `status`/`last`/`stop` + 状态/域名隔离 | 启动参数多、多环境切换烦、日常进程/端口常打架 |
| **Tier 2** | **边界观测与离线回放** | Tier 1 + 本地边界 Proxy + 协议对端仿真（Mock Peer）+ `EventBus`/JSONL 时间线 + `dry-run` 队列 + 归一化 Diff + HTTP API | 存在昂贵/慢/有副作用外部依赖，或多来源链路难以离线验证 |
| **Tier 3** | **全链路断点与人机双控** | Tier 2 + 宿主外置探针阻塞断点 + 防超时协同 + Shadow 快照与回滚 + Web GUI + MCP Server + 项目 Usage Skill | 需要单步改参排查深层黑盒状态、保护破坏性操作，或让 Coding Agent 闭环自测 |

---

## 4. 四步落地工作流

当需要为一个新项目设计或演进伴生开发台时，按以下四步推进：

### Step 1：宿主勘察（Host Discovery）
先读宿主仓库结构与启动脚本，回答 7 个关键问题（详细问卷见 [adoption-playbook.md](./references/adoption-playbook.md)）：
1. 宿主有哪些进程/端、启动参数矩阵是什么？
2. 哪些状态目录、端口、系统配置（hosts/环境变量）必须隔离？
3. 哪些外部依赖是慢、贵、不稳定或有真实副作用的（边界代理目标）？
4. 哪些上游/对端入口需要离线仿真（对端仿真目标）？
5. 宿主是否已有外部扩展点（插件、中间件、Hook、配置文件注入、代理环境变量）？
6. 哪些调试行为会产生不可逆副作用（需要 Shadow 快照保护）？
7. 宿主团队已安装的原生运行时是什么（决定 0 依赖选型）？

### Step 2：架构裁剪与蓝图定型（Scoping & Blueprint）
- 根据勘察结论确定目标 **Tier（1 / 2 / 3）**，明确本次先做哪些、暂缓哪些。
- 参考 [core-primitives.md](./references/core-primitives.md) 确定：
  - 目录布局与零侵入接入方式；
  - 连续独立的默认端口段（Control / Proxy / Mock Peer / Isolated Target）；
  - 核心模块边界与数据契约（`ActionSpec`、`TimelineEvent`、`BreakpointStage`、`ResumeDecision`）。
- 参考 [domain-mappings.md](./references/domain-mappings.md) 对照同类项目的映射范式，验证抽象是否贴合宿主业务。
- 将精简设计方案呈现给用户确认后再编码。

### Step 3：分阶段实现与自验证（Incremental Build & Verification）
按依赖自底向上实现，每个阶段都要可独立运行与测试：
1. **骨架与隔离启动**：独立目录 + 入口转发 + 隔离配置生成器 + `ActionSpec` + CLI/TUI + `status`/`last`/`stop`。
2. **核心引擎与时间线**：`EventBus`（内存环形缓冲 + JSONL 落盘）+ `DebuggerState`（三态模式、断点表、挂起决策队列）。
3. **边界拦截与仿真**：明文反代（含 `dryRunQueue` 与归一化解析）+ 协议对端仿真器 + 宿主日志 Tailer。
4. **内部探针与快照**：外置 Fail-Open 探针 + 防超时配置注入 + Shadow Snapshot/Rollback。
5. **控制面输出**：HTTP Control API + WS 实时推流 + MCP Server（HTTP & stdio）+ 可选轻量 Web GUI。
6. **验证**：补齐核心单元测试与至少一条端到端冒烟测试（对照 [adoption-playbook.md](./references/adoption-playbook.md) 验收清单）。

### Step 4：沉淀项目专属 Usage Skill（Project-Local Skill Handoff）
伴生开发台落地后，在宿主项目侧生成一份精简的**使用手册 Skill**（模板见 [adoption-playbook.md](./references/adoption-playbook.md)），记录：
- 日常 CLI 速查与默认端口表；
- 核心调试能力地图与 MCP 工具清单；
- 2~3 条可直接执行的端到端实战 Recipes（如离线 0 成本 Diff、确定性多步回放、真实上游 A/B 对照）。

---

## 5. 反模式与安全底线

- **严禁 Fail-Closed 探针**：外置探针连接调试台失败时必须自动放行，绝不能让宿主卡死或报错。
- **严禁忘调超时阈值**：加了阻塞断点却不放宽宿主超时，必然导致暂停即超时、重试污染现场。
- **严禁默认直连真实生产对端**：隔离模式必须把通知、推送、第三方回调、设备中转全部切到本地 Mock，防止误触真实用户或脏数据。
- **严禁在各控制面复制业务逻辑**：CLI、Web GUI、MCP 必须全部调用同一个 `Core Engine`（或经由统一 Control API 转发），禁止各自维护状态机。
- **严禁裸存或透出敏感凭证**：抓包日志、时间线落盘、MCP 返回与 Diff 导出前，必须对 `authorization`、`cookie`、`api-key`、`x-auth-token` 等敏感请求头和密钥字段做脱敏处理。
- **严禁污染宿主 Git 状态**：确保伴生目录、入口脚本与运行时数据目录（如 `.bench-data/`）都在排除范围内；清理测试产生的临时目录。

---

## 6. 按需参考资料（References）

- 需要设计模块目录、核心数据结构、状态机、端口规划、Shadow Snapshot 或控制面协议时，读取 [core-primitives.md](./references/core-primitives.md)。
- 需要将通用原语映射到具体业务形态（多端客户端、微服务后端、AI Agent、事件/数据管道）时，读取 [domain-mappings.md](./references/domain-mappings.md)。
- 进行新项目勘察、检查安全与验收项、或生成项目专属 Usage Skill 时，读取 [adoption-playbook.md](./references/adoption-playbook.md)。
