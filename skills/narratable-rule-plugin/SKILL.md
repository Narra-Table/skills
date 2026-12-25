---
name: narratable-rule-plugin
description: >-
  NarraTable（故桌）v2 规则插件与骰娘文案卡开发规范。
  当开发、升级或调试 CoC7 或其他 TRPG 规则插件（manifest.json、Goja CPI、指令解析、
  角色卡/骰娘文案卡校验、空间级房规状态与沙箱 iframe 窗口）时使用。
---

# NarraTable v2 规则插件开发规范

故桌的规则插件完整定义一套规则的三要素：**数据（角色卡） + 指令（规则动作） + 文案（骰娘文案卡）**，打包为纯 JS IIFE 产物（`dist/plugin.js`）+ `manifest.json` + 离线自包含沙箱窗口（`window/`），在后端 Goja 沙箱中确定性运行。

## 1. 插件目录与构建约定

```text
plugin/
├── manifest.json   # 插件清单：pluginId、版本、capabilities、actions、commands、queries、copywritingKeys、windows、listeners
├── ntp.d.ts        # 宿主 CPI 类型声明（与后端 internal/host/catalog.go 对齐）
├── src/            # 纯 TS 规则逻辑（禁止依赖 DOM / Node 专属 API）
├── window/         # 离线自包含沙箱 iframe UI（通过 postMessage 桥与宿主通信）
├── test/           # 基于 node:test 的单元测试
└── build.mjs       # 打包 dist/（esbuild IIFE globalName="plugin"）
```

验证与同步：
```bash
cd plugin && pnpm check
# 同步到后端内置插件目录
cp -r dist/* ../narra-table-server/plugins/<pluginId>/
```

## 2. 宿主 CPI 能力清单（`ntp.d.ts`）

| CPI 方法 | 所需 Capability | 用途与约束 |
| --- | --- | --- |
| `cpi.roll(sides)` | `random.draw` | 唯一合法随机数入口（记入可复现随机账本，**禁止在判定逻辑中用 `Math.random()`**） |
| `cpi.readCharacter(roomCharId)` / `writeCharacter(...)` | `character.read` / `character.write` | 读写房间角色卡数据；暗骰/只读模式（`!cpi.canWriteShared()`）不得写回共享卡 |
| `cpi.readBotCard()` | `character.read` | 读取当前生效骰娘面具绑定在本规则下的 `kind: "dicemaid"` 文案卡（无绑定返回 `null`） |
| `cpi.readSpaceState(key)` / `writeSpaceState(...)` | `spaceState.read` / `spaceState.write` | 读写**空间级**规则配置（如 `.setcoc` 房规），同空间多房间共享、切换骰娘不丢失 |
| `cpi.readRoomState(key)` / `writeRoomState(...)` | `roomState.read` / `roomState.write` | 读写**单房间级**状态（如先攻表、战棋地图） |
| `cpi.reply(text, avatarLabel?)` | `chat.result` | 发送结果消息；可选第 2 参数 `avatarLabel` 驱动骰娘面具切换匹配标签的差分头像 |

## 3. 三要素设计铁律

### 3.1 数据校验（`validate(raw)`）
- 同一规则插件同时校验两种卡形态：
  1. 空壳对象 `{}`（支持先建壳再填数）；
  2. **普通角色卡**（`kind: "character"`）：如 `{ stats, status, skills, basic?, ... }`；
  3. **骰娘文案卡**（`kind: "dicemaid"`）：`{ copywriting: Record<string, string[]>, description?: string }`（限制键数、每键条数与单条长度）。

### 3.2 指令解析（`parse(rawText, ctx)`）
- 支持通过 `ctx.mentionedRoomCharacterIds` 实现 `@角色面具` 代骰（宿主仅将 `@roleMask` 解析为房间激活卡 ID，已排除 `@selfMask` 场外提醒）。
- 暗骰指令（如 `.rh` / `.rch` / `.rah`）在返回对象中声明 `narrowAudience: "self_and_kp"`，由宿主单调收紧可见范围。
- 在 `manifest.json` 的 `commands[]` 中完整声明指令名、别名、用法与示例，前端自动补全直接消费。

### 3.3 骰娘文案与 `#标签#` 差分管线（TuanChat 语义）
- 在 `manifest.json` 中声明 `copywritingKeys: [{ key, label, description, defaultLines }]`，前端通用的 `DicemaidCardEditor` 会自动按此清单生成编辑表单。
- **永远输出完整、不可篡改的中立判定事实**，绝不用单条全量替换模板冒丢数值的风险。
- 对公开常规检定/掷骰，从 `cpi.readBotCard()?.data?.copywriting?.[eventKey]` 按 `::权重::文案` 语法通过 `cpi.roll(totalWeight)` 抽选一条风味台词**换行追加**；暗骰（`.rh`/`.rah`/`.rch`）和工具指令（`.st`、`.setcoc`）不附加随机台词。
- 从最终拼装文本中提取**最后一个 `#标签#`** 传给 `cpi.reply(cleanText, tag)`，并从正文中剥离全部 `#标签#`；宿主按该标签匹配骰娘面具差分头像（同名多张随机，兜底回退「默认」）。

## 4. 版本演进注意
- 仅新增向后兼容动作/查询/文案键时，提升 `implementationVersion` 补丁号（如 `0.2.2` → `0.2.3`），宿主 `ReconcileBindings` 会平滑热升级而不冻结既有空间。
- 破坏性修改数据结构时，必须升级 `schemaVersion` 并走迁移方案。
