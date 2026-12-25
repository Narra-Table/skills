---
name: narratable-contract-sync
description: >-
  NarraTable（故桌）多仓库契约同步与架构边界规范。
  当修改后端 HTTP/WebSocket/Plugin 接口、更新 @narratable/protocol、重新生成前端 Orval 客户端，
  或需要核对平台核心与官方插件职责边界（D23/P44、Veil 帷幕、OP01 匿名性）时使用。
---

# NarraTable 四仓契约同步与架构边界

故桌由 4 个独立代码仓协同运作，**后端 `narra-table-server` 是全部 HTTP / WebSocket / Plugin 契约的唯一事实来源**，禁止在 `protocol/` 或 `web/src/api/` 手工修改生成文件。

## 1. 权威联动链路

```text
plugin (dist/) ──▶ narra-table-server (plugins/<id> + make contract)
                         │
                         ▼
                   protocol (sync-contract → generate → check)
                         │
                         ▼
                   web (orval → vp check → vp test → vp build)
```

### 一键命令（推荐）
在顶层工作区直接运行伴生开发台：
```bash
./nt sync
./nt check all
```

### 手动分步命令
1. **规则插件构建并同步**（仅改动 `plugin/` 时）：
   ```bash
   cd plugin && pnpm check
   cp -r dist/* ../narra-table-server/plugins/coc7/
   ```
2. **后端导出契约并自检**：
   ```bash
   cd narra-table-server
   make format && make contract && make check
   ```
   - `make contract` 会写出 `dist/contract/`（含 `openapi.json`、`realtime.json`、`plugin.json`、`schemas/*.json`、`source.json`）。
   - **正式提交前务必先提交 `narra-table-server`，再在干净 commit 上重跑 `make contract`**，确保 `source.json` 中 `"dirty": false` 且 `backendCommit` 为真实 commit SHA。
3. **协议仓同步与校验**：
   ```bash
   cd protocol
   pnpm sync-contract ../narra-table-server/dist/contract
   pnpm generate
   pnpm check
   ```
4. **前端重新生成 API 客户端并校验**：
   ```bash
   cd web
   ./node_modules/.bin/orval
   ./node_modules/.bin/vp check
   NODE_OPTIONS="--no-experimental-webstorage" ./node_modules/.bin/vp test run
   ./node_modules/.bin/vp build
   ```

## 2. 不可妥协的架构不变量

1. **规范分层（D23 / P44 / A44）**：
   - 宿主后端与前端核心**不得按官方包 ID（如 `pluginId === 'coc7'`）硬编码专属业务分支**。
   - 规则专属指令、数据结构、文案事件键目录（`copywritingKeys`）与房规均由插件声明并通过 `GET /api/v2/capabilities` 或沙箱窗口暴露。
2. **帷幕零泄露（Veil Invariant）**：
   - 暗骰（`members: [self]`）、盲骰（`kp`）、私语（`members`）与私密房间在消息列表、搜索、`unreadCount`、通知收件箱、媒体鉴权（`canAccessAsset`）及撤回占位中均必须严格执行 `canReadMessage` 过滤，严禁向无读权用户泄露计数或存在性。
   - 空间揭幕（`unveiledAt`）仅公开揭幕时刻之前的历史私密消息，揭幕后重开产生的新暗骰继续保持保密。
3. **面具与角色卡分离（Mask vs Character）**：
   - **面具（Mask）**是表现身份（名称 + 多张差分头像），可跨房/跨空间复用，也可同时作为扮演角色和骰娘共用。
   - **角色卡（Character）**按 `kind` 严格区分普通角色卡（`character`）与骰娘文案卡（`dicemaid`），页面分开展示；进房自动导入仅导入 `character` 卡。
   - **OP01 匿名性**：`@selfMask` 触发本人场外提醒；`@roleMask` 仅用于场内功能（如解析房间激活卡代骰），**绝不展开或暴露角色面具背后的操作者账号**。
4. **文档与提交纪律**：
   - `narra-table-server` 改动文档后必须过 `python3 scripts/check-docs.py`。
   - 开发示例数据、立绘与调试悬浮窗归属顶层 `nt` 伴生开发台（`fixtures/`、`devbench/`），严禁回流进 4 个生产代码仓。
