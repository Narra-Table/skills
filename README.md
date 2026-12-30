# Narra-Table Agent Skills

Narra-Table 团队共享的 Agent Skills 仓库。这里收录团队约定好的、面向 AI 编码助手（Antigravity、Claude Code、Cursor、Copilot、Codex、Hermes、opencode 等）的可复用「技能」，让不同成员、不同工具用一致的工作方式协作。

---

## 收录技能一览

### Narratable 项目专属

| Skill | 适用场景 |
|---|---|
| [`narratable-devbench`](./skills/narratable-devbench/SKILL.md) | Narratable 工作区编排（`./nt`）与零侵入 Sidecar DevBench 调试台（隔离启动、多角色切换、抓包/断点/故障注入、Veil 审计、Shadow 快照、MCP） |
| [`narratable-contract-sync`](./skills/narratable-contract-sync/SKILL.md) | `plugin` → `narra-table-server` → `protocol` → `web` 四仓契约单向同步链与防脏检查规范 |
| [`narratable-rule-plugin`](./skills/narratable-rule-plugin/SKILL.md) | Narratable 规则插件开发与骰娘架构约定（`kind = character \| dicemaid`、`copywritingKeys`、加权 `::N::` + `#标签#`、空间/房间 State） |
| [`narratable-web-ui`](./skills/narratable-web-ui/SKILL.md) | Narratable 前端平面化 Apple HIG 视觉语言、Tailwind CSS 4 语义 Token、窗口平铺交互与生产仓零调试侵入规范 |

### 工程与产品设计通用

| Skill | 适用场景 |
|---|---|
| [`coding-principles`](./skills/coding-principles/SKILL.md) | 编码前审视需求、定位根因、明确职责边界，评估契约与改动取舍 |
| [`change-self-review`](./skills/change-self-review/SKILL.md) | 提交交付前变更自审，核对根因、行为覆盖、回归风险与验证结果 |
| [`code-review`](./skills/code-review/SKILL.md) | 按范围双线审查代码变更，要求每个缺陷具备触发条件、影响与证据门槛 |
| [`person-review`](./skills/person-review/SKILL.md) | 跳出作者实现主线的独立多维度交付评审（防过度设计与「在上层补底层」） |
| [`functional-testing`](./skills/functional-testing/SKILL.md) | 设计并执行真实入口功能实测，核对构建、环境隔离与可观察运行证据 |
| [`product-interaction-design`](./skills/product-interaction-design/SKILL.md) | 为可见流程、交互、默认值与失败恢复制定可落地的产品交互方案 |
| [`flat-minimal-ui`](./skills/flat-minimal-ui/SKILL.md) | 扁平极简与界面即说明 UI 规范（同心圆角阶梯、零布局跳动、分层快捷键、窄屏触控与可逆操作安全） |
| [`sidecar-devbench`](./skills/sidecar-devbench/SKILL.md) | 语言无关、领域无关的零侵入伴生开发台方法论（八条架构不变量、Tier 1→3 演进与落地手册） |

### 文档与创作通用

| Skill | 适用场景 |
|---|---|
| [`chinese-copywriting-guidelines`](./skills/chinese-copywriting-guidelines/SKILL.md) | 中文文案排版指北（中英文/数字空格、全角标点、直角引号、专有名词大小写与 Markdown 边界） |
| [`figure-from-caption`](./skills/figure-from-caption/SKILL.md) | 按图注与规范生成清晰可读的技术插图 |
| [`knowledge-doc-writing`](./skills/knowledge-doc-writing/SKILL.md) | 撰写结构清晰、可沉淀复用的工程与设计知识文档 |

---

## 推荐：用 skillshare 管理

强烈推荐通过 [skillshare](https://github.com/runkids/skillshare) 来安装、同步、更新这个仓库里的 skill。skillshare 是一个跨 AI CLI 工具的统一管理器，一份源、一条命令同步到所有目标工具，自带备份和回滚，可以省掉手工搬文件、自己维护各工具配置路径的所有麻烦。

### 一次性初始化

如果你还没用过 skillshare，先装它：
 
#### macOS / Linux

```bash
curl -fsSL https://raw.githubusercontent.com/runkids/skillshare/main/install.sh | sh
skillshare init     # 在 ~/.config/skillshare/ 创建源目录与配置
```

#### Windows PowerShell

```bash
irm https://raw.githubusercontent.com/runkids/skillshare/main/install.ps1 | iex
skillshare init     # 在 ~/.config/skillshare/ 创建源目录与配置
```

或参考仓库 README 选其它安装方式。

### 把这个仓库装进来

```bash
skillshare install https://github.com/Narra-Table/skills.git
skillshare sync
```

`install` 会把仓库里 `skills/` 下的所有 skill 拷进 skillshare 源目录（`~/.config/skillshare/skills/`），`sync` 把源分发到你已经配置的所有目标工具的 skill 目录。后续团队更新仓库后，跑：

```bash
skillshare check          # 看哪些 skill 有更新
skillshare update --all   # 拉取并重新分发
```

---

## 各工具使用须知

skillshare 会替你把 skill 文件放到下面这些路径。如果你不用 skillshare，需要手工把 `skills/<name>/` 整个目录拷到对应位置。

### Antigravity

- **路径**：`~/.gemini/config/skills/`

### Claude Code

- **路径**：`~/.claude/skills/`

### Cursor

- **路径**：`~/.cursor/skills/`

### GitHub Copilot

- **路径**：`~/.copilot/skills/`

### Codex（OpenAI Codex CLI）

- **路径**：`~/.agents/skills/` 

### Hermes

- **路径**：`~/.hermes/skills/`

### opencode

- **路径**：`~/.config/opencode/skills/`

### skillshare

- **路径**：`~/.config/skillshare/skills/`

---

## 添加一个新 skill

1. 先在本地创建一个 skill（任何方式，自己手写或者让 agent 帮写）。

2. 使用自己本地的工具验证一遍，确认 skill 真的能改变 agent 的行为，并且符合你的需求。

3. 再在 `skills/` 下新建目录，注意确保按照 skill 的通用格式：

   请参考：https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview

4. 合并后，其余成员可以跑 `skillshare update --all` 拉到本地。

---

## License

[MIT](LICENSE)
