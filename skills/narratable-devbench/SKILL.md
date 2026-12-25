---
name: narratable-devbench
description: >-
  Narratable 工作区编排器与零侵入 Sidecar DevBench 调试台（./nt）。
  当用户提到“用 ./nt 启动/调试/灌入演示数据/切换多角色/抓包/dry-run/对比 diff/故障注入/Veil 审计/快照回滚/同步四仓契约”
  或需要拉起 Narratable 隔离前后端环境与 MCP 控制面时使用。
---

# Narratable DevBench — 零侵入伴生开发台与工作区编排器

位置：顶层工作区根目录 `./nt` 与 `devbench/`（0 外部运行时依赖，Node 26 原生执行 `.ts`；运行时数据完全隔离在 `.bench-data/`，不侵入 `narra-table-server` / `web` / `protocol` / `plugin` 业务子仓）。

## 1. 常用 CLI 速查（`./nt`）

- **交互式菜单 & 记忆复跑**：
  - `./nt` — 打开交互式 TUI 菜单（置顶「重跑上次命令」，内置 `[1]` 二级数据库选择与管理菜单：切换/新建/Fork/快照恢复/导入导出/删除）
  - `./nt last` — 直接重跑 `.bench-data/last-action.json`
  - `./nt status` — 查看 DevBench 服务健康、PID 与各子仓状态
  - `./nt stop` — 精准停止 Bench 托管进程
- **声明式工作区管理（基于 `workspace.json`）**：
  - `./nt setup [--https] [--no-install]` — 自动 clone 缺失子仓、检查 `git-lfs`、安装依赖
  - `./nt workspace status|pull|lock` — 查看分支/脏文件、快进拉取干净仓库、生成 `workspace.lock.json`
- **多数据库 Profile 生命周期管理（`./nt db`，别名 `./nt profile`）**：
  - `./nt db list` — 列出 `.bench-data/profiles/` 下所有库（活跃状态、DB 体积、附件数、快照数、空间名、来源谱系、更新时间）
  - `./nt db new <name> [--seed] [--force]` — 创建隔离空白库（加 `--seed` 会临时起独立端口后端灌入《棉花不谢》并打初始快照后自动停机）
  - `./nt db fork <from>[@<snapshotId>] <to> [--force] [--allow-live]` — 从现有库或指定快照 Fork 新库（内置 SQLite WAL 活跃写保护，默认拒绝直接拷贝运行中库，建议指定 `@<snapshotId>` 或先 `db save`）
  - `./nt db save <name> [label]` — 为指定库创建 Shadow Snapshot（SQLite + WAL/SHM + `files/` + `seed-summary.json`）
  - `./nt db snapshots <name>` — 列出指定库的全部快照
  - `./nt db restore <name> <snapshotId>` — 离线恢复快照（运行中库会拦截并提示走 Control GUI / MCP 热回滚；恢复前自动创建 `pre-rollback` 安全快照）
  - `./nt db export <name>[@<snapshotId>] <out.tar.gz> [--allow-live]` — 导出数据库与附件为可分享 `.tar.gz` 存档（含 `archive-meta.json`）
  - `./nt db import <archive.tar.gz> <name> [--force]` — 导入 `.tar.gz` 存档为新库（解压前强制扫描拦截绝对路径与 `..` 路径穿越）
  - `./nt db rm <name>` — 删除非运行中的隔离库
- **隔离启动与演示数据**：
  - `./nt up --seed` — 一键启动隔离前后端 + 代理 + 控制面，并灌入《棉花不谢》CoC7 全量演示数据
  - `./nt up --reset` — 清空隔离 Profile 数据库后重新拉起并灌入演示数据
  - `./nt up --fork <from>[@<snapshotId>] [--profile <name>]` — 启动前先 Fork 新库再拉起（省略 `--profile` 时自动生成 `<from>-fork-<MMdd-HHmm>`）
  - `./nt up --profile <name> --from-snapshot <snapshotId>` — 启动前先回滚至指定快照（自动打 `pre-rollback` 安全快照）再拉起
  - `./nt up --no-web --mode step` — 仅起后端 + 单步断点模式（适合纯 API/MCP 调试）
  - `./nt seed [--profile default] [--target http://127.0.0.1:18782]` — 单独灌入《棉花不谢》
- **契约同步、质量检查与 MCP**：
  - `./nt sync` — 完整四仓契约链（`plugin` build → 同步到 `server/plugins/coc7` → `make contract` → `protocol` generate/check → `web` orval）
  - `./nt check [all|plugin|server|protocol|web|devbench]` — 跑检查（自动为 `web` 注入 `NODE_OPTIONS="--no-experimental-webstorage"`）
  - `./nt mcp [--base-port 18780]` — stdio MCP 代理（转发至 `http://127.0.0.1:<BASE>/mcp`）

## 2. 默认端口与核心能力地图（仅监听 `127.0.0.1`）

| 端口 | 角色 | 典型用途 |
|---|---|---|
| `18780` (`BASE+0`) | **Control Plane** | Web Workbench GUI (`/`)、REST API (`/api/*`)、实时 WS (`/ws`)、Streamable HTTP MCP (`/mcp`) |
| `18781` (`BASE+1`) | **Boundary & Injection Proxy** | **浏览器主入口**：自动注入 `boot.js`（多标签页隔离）与 `overlay.js`（浮窗切换角色/快照），截获 `/api/*` 与 `/api/v2/ws` |
| `18782` (`BASE+2`) | **Isolated Backend** | 隔离运行 `narra-table-server`，数据严格落在 `.bench-data/profiles/<profile>/` |
| `18783` (`BASE+3`) | **Isolated Web Dev** | 隔离运行 `vp dev`，`VITE_PROXY_TARGET` 自动指向 `18781` |

## 3. MCP 工具清单

- **启停与配置**：`devbench_status`、`devbench_configure`
- **阻塞断点**：`devbench_list_paused`、`devbench_resume`（支持 `continue` / `modify` / `abort` / `dry-run`）
- **观测与语义 Diff**：`devbench_list_events`、`devbench_get_exchange`、`devbench_diff_exchanges`、`devbench_tail_logs`
- **Shadow 快照与多库 Profile**：`devbench_list_snapshots`、`devbench_create_snapshot`、`devbench_rollback_snapshot`（回滚前自动打 `pre-rollback` 安全快照）、`devbench_list_profiles`、`devbench_fork_profile`（对应 REST：`GET /api/profiles`、`POST /api/profiles/fork`）
- **多角色仿真 & Veil 审计**：`devbench_actor_login_squad`、`devbench_actor_send`、`devbench_actor_presence`、`devbench_audit_veil`

## 4. 实战 Recipes（Coding Agent 直接照做）

### Recipe A：暗骰与私密消息 Veil 零泄漏自动回归
1. 启动隔离环境并灌入《棉花不谢》：`./nt up --reset --no-web`
2. 通过 MCP 调用 `devbench_actor_login_squad` 登录 5 人小队（KP `sheyiyuan`、3 PL、OB `bingni`）。
3. 调用 `devbench_actor_send` 以 `piti` 发送暗骰 `.rch 聆听`，再以 `sheyiyuan` 发送 `audience: { kind: "kp" }` 暗幕消息。
4. 调用 `devbench_audit_veil` 验证 `passed === true` 且 `leaks.length === 0`。

### Recipe B：离线 Dry-Run 与 409/429 故障注入验证前端容错
1. 调用 `devbench_configure` 写入 `faultRules: [{ id: "cas-409", enabled: true, target: "api", pathPattern: "/states/tabletop/", status: 409, remainingHits: 1 }]`。
2. 在浏览器 (`http://127.0.0.1:18781/`) 拖动地图 Token，观察前端冲突提示。
3. 调用 `devbench_list_events(kind="api_fault")` 与 `devbench_diff_exchanges` 核对两次请求的归一化载荷差异（所有 Token/Cookie 已脱敏）。

### Recipe C：破坏性测试前的 Shadow 快照与安全回滚
1. 测试前调用 `devbench_create_snapshot(label="before-unveil")`。
2. 执行归档/揭幕（Unveil）或批量删改操作并验证结果。
3. 调用 `devbench_rollback_snapshot(id)` 一键还原（自动先打 `pre-rollback` 快照、停后端、还原 SQLite+files、重启后端）。

## 5. 维护约定

- 修改 `devbench/` 代码后运行：`./nt check devbench`（即 `node --test devbench/test/*.test.ts`）。
- 严格保持 0 外部运行时依赖、不修改业务子仓源码、不将明文 Token/Password 写入时间线或 MCP 返回值。
