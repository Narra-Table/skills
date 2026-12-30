---
name: flat-minimal-ui
description: >-
  Flat, minimal, design-as-language UI design and implementation standard:
  restrained neutral palette, zero layout shift, direct manipulation, and
  reversible destructive flows. Defaults to Apple Web light minimalism for
  unspecified web apps. Use when designing, building, or reviewing any web,
  desktop, or mobile UI—layout, navigation, modals, forms, tables, charts,
  color legends, keyboard shortcuts, responsive narrow viewports, or
  delete/archive flows—or when the user says the UI feels loud, jittery,
  cramped, unreadable, or decorative only. When a project has its own design
  spec, follow the project spec first and use this skill to fill gaps.
---

# Flat Minimal UI

优先遵循项目自有设计规范；项目未规定时使用本规范。网页项目未指定视觉风格或品牌色时，默认采用 Apple Web 浅色极简风格：纯白画布（`#FFFFFF`）、微透毛玻璃顶栏、`1px` 极淡分割线、舒展克制的同心圆角阶梯、约 90% 黑白灰与极克制的语义点睛。

界面本身就是说明。用颜色、形状、位置、大小、层级和动效表达含义，不堆装饰性副标题、表单下提示语、空状态长句或区块解释文字；控件标签、按钮、弹窗与 Tooltip 严禁夹带括号小字说明或操作教程（如 `（滚轮调节 0–15s）`、`（点击展开）`、`（或滚轮微调）`）——用法教学属于使用手册而非 UI 文本。全仓（文案、代码、注释、示例数据）禁用 emoji，需要符号时统一使用同一套图标库（如 `lucide`）；需要设计应用图标、品牌矢量图或扁平角色插画时，调用 `flat-visual`（胶囊眼 Q 版头像亦可直接用 `flat-capsule-eye-chibi`），不混用杂乱风格。

## 步骤

1. **先定结构再动手**。涉及数据模型、操作语义或整体布局时，先给出简明方案（有明显分歧时给 2–3 个差异清晰的选项）让用户确认；纯局部视觉或小修直接做。能合并的页面和入口先合并，用不上的功能直接删掉。
2. **搭建平面布局与交互骨架**。
   - 多维度筛选放进固定宽度的可折叠侧栏（纵向每项独占一行），横向顶栏保持单行永不折行，只放固定宽度元素。
   - 每个可见数据元素都要能直接操作或点击进入编辑，不做“只能看不能用”的装饰视图。
   - 同步完成窄屏与触控适配：侧栏转滑出抽屉、表格藏次要列并支持横滑、可视化单列或降高、详情面板全宽；悬停和右键功能提供可点击替代入口。
3. **套用视觉编码与操作安全规则**。
   - 一个标记最多编码两个维度；位置已表达的维度不再用描边或颜色重复表达。
   - 区分「完成（可重开）」「归档/隐藏（正交收起、可恢复）」「删除（永久移除、入口放在归档内）」。不可逆操作统一走同一个确认弹窗；覆盖类操作先自动备份；给 AI / 自动化调用的工具不提供永久删除。
4. **实测自检与定向纠偏**。在浏览器强制刷新（排除缓存），按宽屏、约 1000px、手机窄屏三档逐一检查：
   - 悬停、点击、展开所有交互控件，测试最长文本、最多选项和空数据，检查每个弹窗与浮层开关。
   - 只要出现任意位移、闪动、折行、裁切、遮挡或颜色看不清，按下方「纠偏清单」定位根因并一次修干净，再复测。
5. **如实交付**。明确区分「已在浏览器/真机实际操作验证」与「仅通过构建或类型检查」，不把后者说成前者。

## 视觉与布局基线

- **平面与层次**：单底色画布 + `1px` 细分割线分区，不用“灰底套白卡片”和重阴影堆层次；遵循**同心圆角阶梯**（外容器圆角明显舒展于内部控件，如微标/标签 `4–6px`、按钮/输入框 `8px`、卡片/分组 `12px`、弹窗/浮层/大图卡片 `16px`），避免大容器配过小圆角显得生硬方正，也不用满屏胶囊。贴边平铺的工作台分栏本身可保持直角贴边，内部控件与浮层遵循统一圆角阶梯。
- **克制配色与模式提示**：主按钮用深色而非高饱和色；状态、等级、标签用纯文字或文字配小色点，不用彩色底块。弹窗全屏遮罩使用独立语义遮罩变量（暗/浅主题均为深色半透），不借用正文色加透明度以防暗色主题泛白雾。调试、演练、只读、录制等运行模式或辅助态，优先用**外描边、内描边（可正交叠加互不遮挡）或状态点形态**表达，不轻易整块替换高饱和底色破坏主界面对比度。
- **单按钮互斥多态与克制动效**：同一主操作位按上下文互斥切换形态（如收起 / 展开 / 发送 / 停止），不把互斥按钮并排堆满栏位；状态切换与悬停反馈采用短时长、符合物理直觉的微动效（如箭头转向、关闭钮悬停旋转 90° 并变警示红），动画收敛后零重绘开销。
- **分层快捷键与命令事件化**：高频交互抽象为命名命令，按钮点击、快捷键与命令面板共用同一事件链路；按**「当前聚焦应用窗口 / 局部作用域 → 所在布局壳层 → 全局兜底」**倒序冒泡（内层优先、未消费再冒泡），互斥场景与不同类型窗口自动卸载并隔离冲突域，允许复用同一顺手键位。全局监听挂在捕获阶段，仅对当前活跃链命中的按键同时 `preventDefault()` 与 `stopPropagation()`，自动屏蔽 IME 合成期、模态弹窗穿透与录键期；禁止录入浏览器外壳保留键，自定义键位冲突时显式提示替换。
- **原生控件替换与统一 Tooltip**：禁用系统原生 `<select>`（系统弹出菜单在深/浅极简主题下视觉割裂），一律使用与主题一致的自定义下拉/列表弹层并保留完整键盘无障碍；交互控件统一使用同一套自定义 Tooltip，不在交互按钮上混用原生 `title` 属性，但弹窗内首个自动聚焦的关闭按钮不包裹 Tooltip 触发器（避免开窗闪出提示或吞掉首次 `Esc`）。折叠收起的配置触发器须静默标明当前生效的关键上下文，无需点开即可确认状态。
- **可读分类色与图例**：每个分类必须选色相差异大、清晰可见的颜色，不把灰色或接近无色分给某个分类；灰色只留给已完成、禁用或退居背景的元素（已完成项统一浅灰，不叠加其他编码）。图例优先复用界面已有控件；无对应控件时补一行轻量可交互图例，不让用户猜。
- **文案与数据口径**：同一组标签统一语言，不中英混排；同一概念全站同名；UI 文案与 Tooltip 保持 2–6 字极简词组，绝不用括号附注操作说明或快捷键/手势教学（此类说明归使用手册）。全局计数不随局部筛选变化，删除被引用数据时同步把引用方降级为保留上下文的文字说明，不留悬空引用。
- **数据可视化**：遵循数学与行业约定（如坐标系 X 向右递增、Y 向上递增，右上为第 I 象限逆时针编号，使用带箭头无外框坐标轴并标轴名）；同位置多点做确定性防重叠偏移并限在所属区域内；拖拽实时预览目标状态，单击与拖动按移动距离区分；点击图例或分组默认「高亮（其余变淡）」而非隐藏，保留全局上下文。

## Avoid 清单

```text
Avoid: cards-inside-cards, heavy drop shadows, overly sharp cramped radii on large containers, pill-everywhere rounded-full overload, high-saturation colored badge blocks, text-color-derived modal backdrops that wash out in dark mode, loud full-fill mode backgrounds, gray/invisible category colors, redundant triple-channel encoding, decorative subtitles, verbose form hints, parenthetical usage hints in UI/tooltips, long empty-state prose, emojis anywhere, mixed Chinese-English sibling labels, font-weight shift on hover/active, inserting close buttons on hover, mixing status toggle with quit/destructive action on one hotspot, in-place destructive confirm swaps under the same hotspot, activating hover danger under a stationary cursor after expansion, wrapping multi-select tags in a horizontal toolbar, content-driven split-pane width drift, layout shift from scrollbars or scroll-lock padding, auto-resizing modal dialogs, shifting switcher buttons inside auto-sizing popovers, overflow-clipped popovers without portal clamping, touch long-press overlays that never dismiss, flat global shortcut namespaces mixing mutually exclusive contexts, hiding active context from collapsed triggers, unstyled native <select> dropdowns, raw browser title tooltips mixed with custom tooltips, tooltip triggers on modal autofocus close buttons, outset focus rings clipped by overflow scroll containers, double-translate animation jump, non-interactive decorative charts, unconfirmed destructive actions, destructive default API modes, exposing permanent delete to AI tools.
```

## 纠偏清单（零布局跳动与操作安全）

自检或用户反馈“抖、闪、花、挤、看不清、误删”时逐项核对：

1. **悬停/选中抖动**：所有导航项、Tab、按钮锁定同一字重、字号、边框宽与内边距，仅改文字颜色、底色或透明度；悬停绝不动态插入按钮撑开宽度，管理/删除操作收进固定图标触发的弹层。
2. **多选标签/长文案与分栏挤乱排版**：不定长、不定数量项移入纵向侧栏或固定最大宽度且截断的下拉按钮；横向区域绝不平铺动态数量的标签。双栏/分栏布局锁定固定列宽或用户手动拖拽的分割位置与最小宽度，绝不因选中项文本变长或图片尺寸而自动挤动分栏线；下拉详情/浮层严格限在主栏宽度内折行或截断，展开与收起均不得引起主栏横向偏移。
3. **滚动条与锁滚动跳动**：页面设置 `scrollbar-gutter: stable`；侧栏隐藏滚动条同时保留滚轮滚动；覆盖弹窗库锁滚动时注入的多余 `margin-right` / `padding-right`。
4. **弹窗/配置浮层位置闪动、焦点丢失或宽高跳动**：弹窗与多模块配置弹层（Popover）均固定外框宽高，头部、标签栏与切换栏锚定在顶边或底边不动，各内容分区固定占比并内部独立滚动，确保切换选项时按钮位置与浮层高度零跳动；成功与报错提示预留固定高度行。嵌套弹窗维护弹窗栈，按 `Esc` 仅关闭栈顶；弹窗通过显式 `initialFocusRef` 在挂载与重挂载时稳定落焦（如确认弹窗始终聚焦「取消」）。居中弹窗的进出场动画只改 `opacity` 与 `scale`，不重复写 `translate`（防止与 Tailwind v4 独立 `translate` 属性叠加产生双倍偏移）；Tailwind v4 下动效若需平滑过渡位移动画，由 CSS `transform` 统一驱动而非混用 `translate` 工具类。
5. **层级、浮层裁切与触控收起**：明确叠放顺序（拖拽中 > 悬停 > 选中 > 普通；侧栏抽屉 < 弹窗），同一时间只显示一个浮动编号标签；悬浮详情卡用绝对定位 + `pointer-events-none`，靠边自动翻转；位于窄分栏、`overflow-hidden` 容器或手机窄屏顶栏的下拉/面板弹层必须通过 Portal 挂至顶层并按视口边界夹紧防左右裁切；触控长按唤出的浮条必须配套点击外部、`Esc`、滚动与失焦自动收起逻辑；桌面侧栏与移动抽屉的弹层使用独立状态，打开弹窗时不无故收起其他面板。
6. **滚动容器内聚焦环（`focus-visible`）与滚动条裁切**：`overflow-y-auto` / `overflow-hidden` 列表（侧栏会话、下拉列表、弹层选项等）内的可聚焦项不得依赖外扩 `box-shadow` 绘制 `:focus-visible` 焦点环（贴边或首尾项会被滚动容器裁平），一律改为内描边 `inset` 聚焦环（如 `inset 0 0 0 1.5px`）并给列表留出首尾内边距；弹窗与弹层内滚动条使用透明轨道细滚动条，不露粗糙原生灰条。
7. **危险操作与误触兜底**：状态指示或高频模式切换不与退出、删除等破坏性动作共用同一点击热点；严禁将高危确认按钮原地热替换在原触发按钮坐标下，展开或滑动动画把新控件移到静止光标下方时也不立即触发危险悬停态或点击，须等真实指针移动或离开后再响应。所有永久删除、级联删除、密钥吊销复用同一个确认弹窗，只写清直接后果（如连带删除条数），默认焦点落在「取消」，确认按钮用警示色；覆盖导入前自动导出当前快照备份，接口缺省采用非破坏模式（如默认合并）。
