# learning-orca

一个动手学习 **Orca** 的教程仓库：从认识工作区，到用多智能体编排协作交付一个小应用。

> **版本基线**：macOS 版 Orca **1.4.314**（本机实测）。命令以 `orca --help`、`orca agent-context` 与 `orca skills get` 为准；不同版本可能有差异，遇到不一致先查 `--help`，并记录到 [NOTES.md](NOTES.md)。
>
> **当前状态**：仓库骨架、章节模板、ch00、ch01 与毕业项目规格已完成；ch02–ch15 按大纲陆续编写中。

## 适合谁

- 从没用过 Orca、或只用过聊天窗口，想把 Orca 用起来的开发者；
- 想学习如何用 Orca 编排多个 agent 协作完成任务的开发者；
- 不要求预先熟悉 Orca CLI 或 git 高级用法，但需要一台装有 Orca 的 macOS（以 1.4.314 为基线）。

## 学习路径

| 阶段 | 章节 | 预计时长 | 性质 | 阶段验收 |
| --- | --- | --- | --- | --- |
| L0 入门 | ch00–ch02 | 1.5–2 小时 | 必修 | 完成首次提交；派发首个 agent 任务并人工审 diff 后合入 |
| L1 日常高效 | ch03–ch05 | 2–2.5 小时 | 必修 | 用终端 + agent 给贯穿示例加一个子命令及测试；会建/删练习 worktree |
| L2 多智能体编排 | ch06–ch09 | 3–4 小时 | 必修（核心） | ≥2 个 worker 在独立 worktree 并行交付并合并；有 ≥1 次 ask/reply 与全部 worker_done 记录 |
| L3 扩展与生态 | ch10–ch15 | 2–3 小时 | 选学 | 演示一个生效的主题/面板插件或本地 skill；或通过一次静态 recipe doctor |
| L4 毕业项目 | capstone | 2–3 小时 | 必修 | 按 [capstone/SPEC.md](capstone/SPEC.md) 验收 |

必修主线约 **8.5–12 小时**；含选学不超过约 15 小时。建议节奏：L0 + L1 一次半天完成；L2 单独留半天（编排练习需要整块时间）；L3 按需插空；L4 单独一次。

### 章节清单（完成即勾选）

**L0 入门（必修 · 约 1.5–2h）**
- [ ] [ch00 心智模型与环境自检](docs/ch00-workspace-and-runtime.md)（20 min）
- [ ] [ch01 仓库与工作区结构 + 首次提交](docs/ch01-repo-and-worktree.md)（25 min）
- [ ] ch02 与单 Agent 第一次对话（30–40 min）· *待编写*

**L1 日常高效（必修 · 约 2–2.5h）**
- [ ] ch03 终端与文件标签页（25 min）· *待编写*
- [ ] ch04 Git 工作流与工作区管理（30 min）· *待编写*
- [ ] ch05 自助工具、模型与账号（20 min）· *待编写*

**L2 多智能体编排（必修 · 约 3–4h）**
- [ ] ch06 Run/Task/Dispatch 与单 worker 闭环（1.5h）· *待编写*
- [ ] ch07 并行 worker 与 worktree 放置（1–1.5h）· *待编写*
- [ ] ch08 邮件纠偏、ask/reply 与决策 gate（0.5–1h）· *待编写*
- [ ] ch09 Bot 协作、Item 与群聊（0.5–1h）· *待编写*

**L3 扩展与生态（选学 · 约 2–3h）**
- [ ] ch10 插件基础与自定义主题 · *待编写*
- [ ] ch11 侧边栏面板与 palette 命令 · *待编写*
- [ ] ch12 本地 skill 与 MCP 生态 · *待编写*
- [ ] ch13 自动化与 artifacts · *待编写*
- [ ] ch14 最小环境 recipe 与多机概览 · *待编写*
- [ ] ch15 选学速览：内嵌浏览器 / 模拟器 / Computer Use · *待编写*

**L4 毕业项目（必修 · 约 2–3h）**
- [ ] [capstone 毕业项目：todo-cli v1.0](capstone/SPEC.md)

## 仓库结构

```text
.
├── README.md            # 唯一入口：学习路径、章节清单、约定
├── NOTES.md             # 版本漂移、踩坑与编写约定
├── docs/                # 章节正文
│   ├── TEMPLATE.md      # 章节标准模板
│   ├── ch00-workspace-and-runtime.md
│   ├── ch01-repo-and-worktree.md
│   └── ...              # ch02–ch15 陆续补齐
├── labs/                # 你的练习产出（按章节建 lab00/、lab01/…）
├── examples/            # 贯穿示例 todo-cli 的参考快照（后续提供）
├── scripts/             # 只读自检脚本（后续随章节提供）
└── capstone/            # 毕业项目：SPEC.md 规格 + 你的交付物
```

## 贯穿示例：todo-cli

教程用一个小型本地待办 CLI 贯穿各阶段：纯本地、零 API key、零网络，方便把注意力放在 Orca 上。

- **L0**：用 agent 搭骨架（下一批章节展开）；
- **L1**：加 `add` / `list` / `done` 子命令与测试；
- **L2**：编排 2–3 个 worker 在独立 worktree 并行做存储重构 / 新命令 / 测试补全，再合并；
- **L3（选学）**：学习进度面板插件或只读 automation；
- **L4**：收口为 v1.0 并验收。

## 约定

- **CLI 优先**：Orca 的 UI 按钮/侧栏名称随版本变化且本教程尚未逐一截图核实；正文以已验证的 CLI 命令为准，UI 操作会标注「未验证」。
- **命令分级**：只读类（`status` / `list` / `show` / `skills get` / `--help`）可随意执行；改状态类只出现在练习步骤并附回滚方法；高危全局类（`serve`、`account rm`、`plugin system` 等）只讲不做。
- **安全与回滚**：所有练习只在 `learning-orca` 仓库内进行；每章结束时提交一次，并用标签 `chXX-done` 标记回滚点。多 worker 练习使用独立 worktree（先确保仓库已有初始提交）。
- **空仓库前置**：Git 没有提交时无法作为基准创建新 worktree；若你在全新的空目录练习，先完成一次初始提交。
- **练习落点**：你的笔记与产出放 `labs/labXX/`；参考答案快照在 `examples/`；毕业项目在 `capstone/todo-cli/`。

## 自检与进度

- 各章末尾有 `## 6. 自检` 清单；完成一章后在 README 章节清单中勾选，并提交（建议打标签 `chXX-done`）。
- 后续会在 `scripts/` 提供只读自检脚本（如 `check-ch01.sh`、`check-all.sh`），只报告缺项、不自动修复。

## 已核实的常见误区（编写与学习时都要注意）

- Orca CLI **没有** `repo rm`（只有 `repo hide` / `repo unhide`）。
- 自动化命令是复数 `orca automations`；`orca mcp` 当前只有 `list`；插件没有 `plugin publish`；skills 没有 `skills create`。
- 更多事实核查与未验证项见 [NOTES.md](NOTES.md)。

## 版本记录

- 2026-12-19：初始化仓库骨架（README、章节模板、ch00、ch01、毕业项目规格）；基线 Orca 1.4.314（macOS）。
