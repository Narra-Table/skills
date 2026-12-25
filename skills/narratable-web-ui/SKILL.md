---
name: narratable-web-ui
description: >-
  NarraTable（故桌）前端开发与 Apple HIG 平面化设计规范。
  当在 web/ 仓库编写或重构 React 组件、样式、路由、测试或联调 API / WebSocket 时使用。
---

# NarraTable Web 前端开发与设计规范

技术栈：Vite+ (`vp`) + React 19 + TypeScript 严格模式 + Tailwind CSS 4 + TanStack Router / Query + TipTap 3 + Orval。

## 1. 必读权威文档（先读再改）
- `web/docs/DESIGN.md`：全部语义颜色、字号、圆角、间距 Token。
- `web/docs/ARCHITECTURE.md` & `web/docs/CONVENTIONS.md`：目录分层与命名约定。
- `web/AGENTS.md` / `web/CLAUDE.md`：同步更新约束（修改其中一个必须同步更新另一个）。

## 2. 样式系统硬约束（违反即报错或失效）
1. **只用语义 Token**：`src/style.css` 已清空 Tailwind 默认颜色与字号，**严禁**使用 `text-red-500`、`bg-slate-900`、`text-[13px]`、`rounded-[10px]` 等内置色或任意值。
   - 表面与文本：`bg-app-bg`、`bg-surface`、`bg-surface-muted`、`text-text`、`text-text-muted`、`border-border-subtle`、`border-border`
   - 强调与功能色：`accent`、`accent-text`、`success`、`warning`、`danger`、`info`
   - 字号：`text-2xs` (11px) ～ `text-3xl` (28px)，正文默认 `text-base` (14px)
   - 圆角：`rounded-xs` (3px)、`rounded-sm` (4px)、`rounded-control` (6px)、`rounded-card` (8px)、`rounded-overlay` (10px)、`rounded-full`
2. **严禁 `dark:` 变体**：主题全部通过根元素 `data-theme`（`cinematic` / `pure-white`）驱动 CSS 变量自动切换。
3. **严禁手写原始 CSS 或内联 `style`**（仅限 `Blocks.tsx` 富文本自定义对比度计算等极少数既有特例）。
4. **Apple HIG 平面化原则**：
   - 大容器优先 edge-to-edge 平铺分栏 + 1px `border-border-subtle` 分割线，避免卡片套卡片与重投影。
   - 聊天消息默认采用阅读优先的全宽扁平行，仅在规则判定结果、帷幕暗骰/盲骰/私语、引用块使用克制的左侧细竖线（`border-l-2`）+ 轻底色。
   - 所有头像与缩略图 `<img>` 必须加 `draggable={false}` 与 `select-none`，防止被浏览器原生拖入富文本输入框。

## 3. API、实时同步与零侵入约束
- `web/src/api/` 与 `web/src/mocks/index.msw.ts` 由 `./node_modules/.bin/orval` 生成，**禁止手改**。
- 所有实时状态（消息流、房间状态 `roomStates`、`presence.state`、`notifications.changed`、`orderRevision`）统一收口在 `src/lib/realtimeClient.ts`。
- **生产代码零调试侵入**：多账号切换浮窗、示例剧本与抓包代理全部归顶层 `./nt` Sidecar DevBench 注入，严禁在 `web/src/` 内重新引入硬编码测试账号或 `devProfile` 调试分支。
- **规则无关原则**：骰娘文案卡编辑等界面必须从 `GET /api/v2/capabilities` 的 `plugins[].copywritingKeys` 动态渲染，禁止写死 `pluginId === 'coc7'` 分支。

## 4. 校验命令（Node 24+ 避坑）
```bash
cd web
./node_modules/.bin/vp check --fix
NODE_OPTIONS="--no-experimental-webstorage" ./node_modules/.bin/vp test run
./node_modules/.bin/vp build
```
> Node 24/26 默认启用实验性 WebStorage，不带 `NODE_OPTIONS="--no-experimental-webstorage"` 会导致 jsdom 下的 `localStorage` 测试报错；顶层 `./nt check web` 已自动处理此环境变量。
