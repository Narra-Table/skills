# Core Primitives & Language-Agnostic Contracts

本参考提供 **Sidecar DevBench** 的通用架构骨架与语言无关的数据契约，在进入具体项目的架构设计（Step 2）和编码实现（Step 3）时按需查阅。

---

## 1. 零侵入接入与目录骨架

### 1.1 宿主接入模式
伴生开发台以独立仓库形态寄居在宿主根目录的隐藏/排除目录中，不污染宿主源码与 `.gitignore`：

```bash
# 在宿主仓库根目录接入（本地排除，不进入宿主 Git 变更）
git clone <devbench-repo> <bench-dir>
printf "\n/<bench-dir>/\n/<entry-script>\n" >> .git/info/exclude

# 根目录极薄转发脚本（示例：./dev）
cat <<'EOF' > <entry-script>
#!/usr/bin/env bash
exec <runtime> "$(cd "$(dirname "$0")" && pwd)/<bench-dir>/bin/entry" "$@"
EOF
chmod +x <entry-script>
```

### 1.2 推荐模块分层（单一 Core Engine 居中）

```text
<bench-dir>/
├── bin/                   # 极薄 CLI 启动入口
├── src/
│   ├── core/              # 单核引擎：Engine / EventBus / DebuggerState / Diff / Snapshot / Types
│   ├── dev-tools/         # 日常脚手架：ActionSpec / Runner / Status / LastAction / Hosts隔离
│   ├── launcher/          # 隔离启动器：Profile生成器 / 进程生命周期管理 / 防超时覆写
│   ├── proxy/             # 边界反向代理：流量截获 / 方言归一化 / Dry-Run与脚本桩 / 故障注入
│   ├── simulator/         # 协议级对端仿真器：伪装来源 / 离线回调与文件托管 / 辅助RPC桩
│   ├── bridge/            # 宿主桥接层：外部探针回调服务 / 宿主协议客户端 / 日志Tailer / 状态树解析
│   ├── server/            # Control HTTP API + WebSocket 实时事件流 + 静态 Web 托管
│   ├── mcp/               # MCP Server（Streamable HTTP 挂载 /mcp + stdio 转发模式）
│   └── cli/               # 命令解析 + 交互式 TUI 菜单
├── probe/                 # 挂进宿主的外部探针（插件/中间件/AOP，严格 0 依赖 + Fail-Open）
├── web/                   # （可选）预构建或纯原生的轻量 Web GUI 静态资源
├── test/                  # 单元测试 + 真实宿主端到端冒烟测试
└── .bench-data/           # 运行时数据目录（不入库）：profile/ workspace/ shadow-git/ timeline.jsonl last-action.json
```

### 1.3 运行时选型原则（0/极简外部依赖）
优先选择宿主开发者机器上**已经装好**的原生运行时，避免为了跑辅助工具额外拉起一套庞大依赖栈：

| 宿主生态 | 推荐伴生运行时 | 关键原生能力 |
|---|---|---|
| JS / TS / Electron / Web | **Node.js >= 22.18**（原生运行 `.ts`） | `node:http`, `node:test`, `node:readline`, `node:child_process`, `fetch` |
| Python / AI / Data | **Python >= 3.11**（纯标准库） | `http.server`/`asyncio`, `unittest`, `subprocess`, `dataclasses` |
| Go / Cloud Native / K8s | **Go**（编译为单静态二进制） | `net/http`, `httputil.ReverseProxy`, `os/exec`, `embed` |
| Rust / Systems / Native | **Rust / Python / Node** | 优先选迭代最快的原生环境，无需强绑宿主编译链 |

---

## 2. 连续独立端口段规划

所有服务集中分配一段连续、可配置、默认仅监听 `127.0.0.1` 的本地端口，避免与宿主默认端口及开发者日常实例冲突：

| 偏移量 | 角色 | 典型职责 |
|---|---|---|
| `BASE + 0` | **Control Plane** | REST Control API + Web GUI（`/`）+ 实时事件流 WS（`/ws`）+ Streamable HTTP MCP（`/mcp`）+ 探针回调（`/api/probe/*`） |
| `BASE + 1` | **Boundary Proxy** | 外部上游明文反向代理（`/p/<upstreamId>/*`），负责抓包、改写、Dry-Run、故障注入 |
| `BASE + 2` | **Peer Simulator** | 协议级 Mock 对端（模拟客户端/中转服/Webhook/离线上传托管） |
| `BASE + 3` | **Isolated Target** | 隔离拉起的宿主主服务进程 |
| `BASE + 4..N` | **Auxiliary Mocks** | 宿主强依赖的旁路服务桩（如宿主 RPC、认证桩、本地对象存储桩） |

多实例并发调试时，只需指定新的 `BASE` 端口与独立 `dataDir`，所有子服务自动无冲突偏移。

---

## 3. 声明式动作规格（ActionSpec）契约

日常脚手架严禁散落一堆重复的 shell 拼接逻辑。所有动作先归约为强类型联合结构，再交由统一执行器解释执行：

```text
ActionSpec =
  | LaunchTargetSpec   { kind, env, region?, variant?, localOverrides?, withDebugger?, debuggerMode? }
  | BuildArtifactSpec  { kind, target, mode, autoBumpVersion?, postInstall? }
  | StartAuxServiceSpec{ kind, service, env }
  | StartDebuggerSpec  { kind, autoLaunch?, mode, workspaceDir? }

SavedLastAction {
  summary: string       // 人类可读摘要
  spec: ActionSpec      // 完整可重放规格
  cliPreview: string    // 等效非交互 CLI 命令（用于引导用户从 TUI 过渡到直达命令）
  savedAt: ISO8601
}
```

**同一份 Spec 派生的 5 个入口：**
1. 无参运行 → 交互式 TUI 菜单（方向键/数字直选/Esc 返回，首项置顶「重跑上次命令」）。
2. 带参运行 → 非交互直达执行（便于脚本与 Agent 调用）。
3. `status` → 一眼展示调试台状态、活跃宿主进程、关联设备/容器、上次执行记录。
4. `last` → 直接读取 `last-action.json` 复跑。
5. `stop [--all]` → 精准回收本工具拉起的宿主与辅助进程，不误杀无关进程。

---

## 4. 三层隔离实现模式

### 4.1 状态与配置隔离
- 每次隔离启动由 Profile 生成器幂等拼装独立配置目录（`.bench-data/profile`）：
  - **按需只读复用**开发者日常配置中不产生副作用的基础凭证/模型清单（绝不写回原目录）；
  - **强制覆写**上游端点指向 `Boundary Proxy`、对端/通知地址指向 `Peer Simulator`、端口指向隔离端口；
  - **强制放宽超时**（如请求超时、空闲超时、心跳容忍）与开启结构化诊断日志；
  - **可选隔离 `HOME` / `XDG_*`**：将子进程环境变量重定向至 `.bench-data/fake-home`。

### 4.2 域名与网络隔离（测试服切换）
- **Linux 优先**：用 `bwrap`（bubblewrap）在同一 mount namespace 中以私有只读 bind 覆盖 `/etc/hosts` 后拉起整棵子进程树，确保 Electron/Node/Python/Go 等多进程解析一致，且不改动系统 `/etc/hosts`、不破坏 HTTPS SNI 与证书校验。
- **macOS / Windows 回退**：通过本地 HTTP/SOCKS 代理或显式环境变量覆写端点实现同等隔离，明确提示平台差异而不静默修改全局系统配置。

### 4.3 旁路状态快照（Shadow Snapshot）
对文件工作区执行有副作用的操作（如自动改代码、执行工具、跑迁移）前，使用独立 bare Git 仓库打快照，彻底避免干扰宿主自带的 `.git`：

```text
git --git-dir=<dataDir>/shadow-git/ws-<pathHash>.git \
    --work-tree=<targetWorkspaceDir> \
    add -A && commit -m "<reason>"
```

- 在 bare 仓库自身的 `info/exclude` 中屏蔽嵌套 `.git`、缓存目录与大体积构建产物。
- **安全回滚铁律**：执行 `rollback(snapshotId)` 之前，先自动对当前现场打一次 `pre-rollback` 安全快照，确保「回滚操作本身也可撤销」。
- 对于数据库或非文件状态，遵循同样原则：维护独立旁路快照目录与索引文件 `snapshots.json`，回滚前先备份当前状态。

---

## 5. 拦截、断点与回放状态机

### 5.1 三态运行模式
- `passthrough`：正常透传流量与调用，仅在命中已开启的 `breakpoints[stage]`（且匹配可选过滤器如 `toolFilter`/`sessionFilter`）时暂停。
- `dry-run`：在外部边界代理层短路真实上游请求，记录完整真实入参，直接返回默认桩响应或从 `dryRunQueue` 依次弹出脚本化响应。
- `step`：对预设的一组核心关键阶段自动开启断点，支持单步推进。

### 5.2 统一暂停与放行契约

```text
PausedItem {
  id: string
  stage: BreakpointStage        // e.g. before_ingress | before_upstream | after_upstream | before_action | before_egress
  source: "proxy" | "probe"
  createdAt: ISO8601
  traceId / runId / sessionKey  // 因果关联键
  summary: string
  payload: Record<string, any>  // 当前可检视、可改写的上下文载荷
  editableHint: string          // 明确告诉操作者/Agent 哪些字段允许 patch
  snapshotId?: string           // 若暂停前自动打了快照，附带其 ID
}

ResumeDecision {
  action: "continue" | "modify" | "abort" | "dry-run"
  patch?: Record<string, any>   // action === "modify" 时的局部覆写
  blockReason?: string          // action === "abort" 时的拦截原因
  syntheticPayload?: any        // action === "dry-run" 或改写响应时的合成输出
}
```

### 5.3 外置探针 Fail-Open 协议
- 探针向 Control Plane 发送同步 `POST /api/probe/pause` 并等待 `ResumeDecision`；若网络拒绝、超时或返回非 2xx，**一律按 `continue` 静默放行**。
- 观测类钩子采用 `POST /api/probe/observe` 异步发后即忘（Fire-and-Forget），吞掉异常，绝不拖慢宿主热路径。
- 当 Engine 关闭（`stopAll`）时，主动以 `abort` 或 `continue` 唤醒所有挂起中的 Promise，防止进程僵死。

### 5.4 脚本化确定性回放（Dry-Run Queue）
- 允许预先压入一个有序响应列表 `dryRunQueue: [Step1, Step2, ...]`。
- 每次边界代理收到请求时，弹出队首并按目标协议方言（JSON / SSE / MsgPack / gRPC 等）合成合法响应流回传给宿主。
- 队列耗尽后回落到默认静态桩响应。借此可以在完全离线、0 费用条件下驱动宿主跑完多轮闭环。

---

## 6. 统一因果时间线与归一化比对

### 6.1 EventBus + JSONL Timeline
所有来源统一写入单调递增的时间线，同时保内存窗口（供实时查询与 WS 推送）和追加落盘 `timeline.jsonl`（供事后复盘）：

```text
TimelineEvent {
  seq: number                   // 全局单调递增序号
  id: string
  ts: ISO8601
  kind: "upstream_req" | "upstream_res" | "upstream_dry_run"
      | "probe_pause" | "probe_resume" | "probe_observe"
      | "peer_inbound" | "peer_outbound"
      | "log_entry" | "snapshot" | "launcher" | "error"
  stage?: string
  traceId?: string
  runId?: string
  sessionKey?: string
  summary: string
  data: Record<string, any>     // 必须先脱敏再入库
}
```

### 6.2 归一化与语义 Diff
- 边界代理在记录原始请求/响应的同时，将其归一化为与协议方言无关的结构化对象 `NormalizedExchange`（如统一提取指令/上下文、能力列表、消息序列、元数据、响应结果与耗时）。
- `diff(leftEventId, rightEventId)` 基于归一化字段做分区结构化比对（如配置区 Diff、能力集增删 Diff、消息/参数行级 Diff），显著降低人工和 Agent 定位差异的认知负担。

---

## 7. 四面控制平面解耦原则

`Core Engine` 暴露一组清晰的方法（`status`、`launch`、`stop`、`configure`、`sendSimulatedInput`、`listPaused`、`resume`、`abort`、`listEvents`、`getExchange`、`diffExchanges`、`listSnapshots`、`rollback`、`tailLogs`）。四个入口都是它的薄投影：

| 控制面 | 受众 | 职责边界 |
|---|---|---|
| **CLI / TUI** | 人类开发者 | 日常启停、构建、`status`/`last`/`stop`、拉起调试台 |
| **HTTP + WS + Web GUI** | 人类开发者 | 实时时间线浏览、断点暂停可视化编辑、Diff 视图、会话/调用树 |
| **MCP Server（HTTP + stdio）** | Coding Agent | 以强类型工具暴露完整调试闭环；stdio 模式作为薄代理转发到本地运行的 Control HTTP API，避免双进程争抢状态 |
| **Project Usage Skill** | Coding Agent | 教 Agent 什么时候用哪些工具、以及 2~3 套经过验证的组合调用 Recipe |
