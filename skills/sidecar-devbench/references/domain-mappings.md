# Domain Mappings — 跨项目形态的落地映射

同一个 Sidecar DevBench 底座可以映射到完全不同的工程领域。规划新项目时，先找到最贴近的形态（复杂项目往往是多种形态的组合），参考其具体落地方式做裁剪。

---

## 1. 多端桌面 / 移动 + 后端联调工程
典型特征：Electron / Flutter / React Native / Web / 本地 Daemon 共同协作，存在「环境（正式/测试）× 地区（国内/国际）× 变体（标准/企业）」组合矩阵。

| 通用原语 | 具体映射 |
|---|---|
| **ActionSpec & TUI/CLI** | 覆盖桌面端启动、本地前端热更挂载、移动端构建/自动递增版本号/ADB 安装、后台服务编译 |
| **三层隔离** | 隔离客户端数据目录与 `fake-HOME`；Linux 用 `bwrap` 私有 `/etc/hosts` 切测试服域名；独立端口段避免冲突日常安装的客户端 |
| **Peer Simulator** | 模拟移动端/Web 端/中转服协议帧（含二进制协议、附件上传与下载托管），离线对比不同端触发的真实行为差异 |
| **Auxiliary Mocks** | 为脱离完整壳运行的核心进程提供轻量宿主 RPC 桩（如 Electron RPC / Native Bridge Mock） |
| **外置探针** | 通过核心服务的插件/中间件入口挂载观测与断点 |

---

## 2. 微服务 / 分布式 API 后端
典型特征：多服务联调、强依赖第三方外部 API（支付、短信、实名、风控、邮件、对象存储）及异步 Webhook / 消息队列。

| 通用原语 | 具体映射 |
|---|---|
| **ActionSpec & TUI/CLI** | 一键组合拉起目标微服务子集、本地依赖容器（DB/Redis/MQ）与数据库迁移，`status` 聚合各服务健康端口 |
| **三层隔离** | 独立测试库 Schema/SQLite/Redis DB 编号 + 独立端口段 + 禁止向外网发送真实短信/邮件/回调 |
| **Boundary Proxy** | 反向代理所有第三方外部 HTTP/gRPC 上游：支持录制真实请求、`dry-run` 返回脚本化成功/失败序列、注入 429/500/超时抖动 |
| **Peer Simulator** | 本地 Webhook 触发器与回调接收器（模拟第三方异步回调验签）、本地 MQ 生产者/消费者仿真 |
| **外置探针** | 经由 Web 框架中间件 / gRPC Interceptor / Spring AOP / 外部 Filter 挂载 Fail-Open 断点（如在事务提交前、调用上游前暂停改参）；同步拉大 RPC/HTTP 客户端超时 |
| **Shadow Snapshot** | 破坏性接口/迁移前对本地状态目录或轻量测试库做旁路快照，支持一键回滚重放 |
| **Normalized Diff** | 对比两次请求的出站上游调用序列、SQL/事件产出与最终响应结构差异 |

---

## 3. AI Agent / LLM 应用与多工具编排系统
典型特征：调用多方言大模型 API、动态拼装长上下文与工具集、多轮 Tool Calling 与子 Agent 编排、会读写本地工作区。

| 通用原语 | 具体映射 |
|---|---|
| **三层隔离** | 隔离 Agent Profile、会话存储与工作区目录；将模型 `baseUrl` 切至本地 Proxy，将外发渠道切至本地 Mock，绝不向真实用户发消息 |
| **Boundary Proxy & Stub** | 明文反代 OpenAI Chat / Responses / Anthropic / Google 等多方言；`dry-run` 0 Token 抓完整真实 Prompt 与 Tools；`dryRunQueue` 脚本化合成多轮 `tool_call → final_answer` 闭环 |
| **外置探针** | 经由 Agent 插件机制注册生命周期阻塞 Hook（`before_prompt_build`、`before_tool_call`、`subagent_*`、`before_compaction`、`message_sending`）并同步拉大 LLM 超时 |
| **Shadow Snapshot** | 每次 `before_tool_call` 自动对 Agent 工作区打 Shadow-Git 快照，防止工具误删改文件，支持安全回滚 |
| **Normalized Diff & Tree** | 归一化不同模型方言，提供行级 System Prompt Diff / Tools Diff / Messages Diff；解析会话日志还原分支/回溯树 |
| **MCP + Recipes** | Coding Agent 通过 MCP 自动对比改提示词前后的 Prompt Diff、离线跑通多轮工具回归或带真实模型的 A/B 对照 |

---

## 4. 事件驱动 / 数据处理与同步管道
典型特征：多阶段 ETL / 同步任务 / 规则引擎，上游数据源不稳定，中间状态黑盒，出错后重跑代价高。

| 通用原语 | 具体映射 |
|---|---|
| **ActionSpec & TUI/CLI** | 按数据源、时间窗口、目标环境与 Dry-Run 开关声明式触发任务 |
| **Boundary Proxy & Peer Simulator** | 代理上游拉取与下游写入接口；用固定样本集或脚本化分页流替代真实线上数据源，实现确定性离线重跑 |
| **外置探针** | 在提取、转换、过滤、落库各阶段挂入阻塞断点，检查单条记录的中间形态或原地改写字段继续流转 |
| **Shadow Snapshot** | 在写入目标存储前对输出目录/本地缓存/Checkpoint 文件打快照，失败后秒级回到上一步 Checkpoint 重试 |
| **Unified Timeline & Diff** | 用 `batchId`/`recordId` 串联单条数据穿越所有算子的变形轨迹，对比规则改动前后的输出差异 |
