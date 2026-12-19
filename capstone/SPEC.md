# capstone 毕业项目规格：todo-cli v1.0

> 阶段：L4 | 必修 | 预计：2–3 小时 | 验证版本：Orca 1.4.314

## 1. 目标

用 Orca 多 agent 协作，在 `learning-orca` 仓库内交付 **todo-cli v1.0**（或与导师/自己约定的同规模小应用）：

- 纯本地运行，不需要付费 API、云账号或网络；
- 有源代码、自动化测试、使用文档与演示材料；
- 交付过程体现「用 Orca 编排多个 agent 在独立 worktree 协作」，并留下可核对的编排记录。

## 2. 前置

- 完成 L0–L2（ch00–ch09）；建议至少完成 L3 中 ch10–ch12 任一章（不强制）。
- 仓库已有初始提交；主分支干净；无残留练习 worktree。
- 实现语言任选（建议 Node.js 或 Python 标准库），但必须在 README 中写明运行与测试命令。

## 3. 交付物与放置

所有产物放在 `capstone/todo-cli/`：

```text
capstone/todo-cli/
├── README.md                # 功能、用法、测试命令、演示说明
├── NOTES.md                 # 复盘：踩坑、Orca 编排体验、版本差异
├── src/ 或 app/             # 源代码
├── tests/                   # 自动化测试
├── demo/                    # 终端录屏或截图等演示材料（可选格式）
└── orchestration-log.md     # 编排记录：task/worker 状态、ask/reply、worker_done 等摘录
```

## 4. 里程碑

| 里程碑 | 内容 | 对应教程 | 产出 |
| --- | --- | --- | --- |
| M1 规划与初始化 | 选定语言与最小规格；确认仓库有初始提交与干净主分支 | ch00–ch01 | 计划 + 初始 commit |
| M2 单 agent 实现核心功能 | 用单 Agent 实现 `add` / `list` / `done` + 测试 + README | ch02–ch05 | 可运行的 v0.1，测试通过 |
| M3 多智能体协作 | 编排 ≥2 个 worker 在独立 worktree 并行完成功能扩展/重构、测试、文档；审查 diff 后合并 | ch06–ch09 | 合并历史 + 编排记录 |
| M4 扩展点缀（选学） | 进度面板插件 / 只读 automation / 环境 recipe 静态校验等 | ch10–ch15 | 可演示的插件或 automation（选做） |
| M5 验收与复盘 | 按下方标准自检、录制演示、写 `NOTES.md` | — | 完整 v1.0 + 复盘 |

## 5. 验收标准（全部满足）

1. **测试全绿**：README 写明测试命令；在干净检出上可复跑并通过。
2. **多智能体协作可见**：`git log --oneline --graph` 可见 ≥2 个来自独立 worktree 的分支通过 merge commit 合并回主分支（使用 `--no-ff` 或等效方式留下合并节点）。
3. **编排记录可核对**：`capstone/todo-cli/orchestration-log.md` 包含 ≥2 个 `worker_done` 与 ≥1 次 `ask` / `reply` 记录（可粘贴 `orca orchestration task-list` / `worker-list` / `inbox` 的摘录或导出）。
4. **文档与演示完整**：README（功能、用法、测试）+ 演示材料（终端录屏或截图）+ `NOTES.md` 复盘。
5. **仓库整洁**：产物全部位于 `learning-orca` 仓库内；主分支工作区干净（`git status` 无未提交改动）；无残留练习 worktree（`orca worktree list` 检查）。

## 6. 自检清单

- [ ] `capstone/todo-cli/README.md` 写明安装/运行/测试命令，且测试命令在本机通过。
- [ ] `git log --oneline --graph` 中可见至少一次来自 worktree 分支的 merge commit。
- [ ] `capstone/todo-cli/orchestration-log.md` 包含 ≥2 个 `worker_done` 与 ≥1 次 `ask` / `reply`。
- [ ] 演示材料可播放/查看；`NOTES.md` 已完成复盘。
- [ ] `git status` 干净；`orca worktree list` 中无本练习残留的 worktree。

> 后续 `scripts/check-capstone.sh`（待提供）会对以上可自动检查的项做只读复核；在脚本提供前，请按本清单人工核对。

## 7. 可选扩展

- **Web UI**：增加简单 Web 界面，并用 Orca 的内嵌浏览器自动化验收（`tab` / `snapshot` / `click` / `fill` / `screenshot`）。
- **只读 automation**：为项目设计一条 `--disabled` 的定时只读检查（如每日汇总 `git log` 与测试状态）。
- **插件**：写一个展示学习进度/待办状态的侧边栏面板插件。
- **iOS 模拟器演示**（macOS 选学）：若扩展为移动端体验，可用 `orca emulator` 留取证据。

## 8. 外部依赖与降级

- 不需要额外付费 API 或云账号：模型账号复用本机 Orca 已登录的 agent（本机默认 `dsh`）。
- GitHub push 为可选步骤；纯本地提交即可完成全部验收。
- Linear / Jira / Slack / Google 连接器、云环境 provider、artifacts 公开发布均为选学，需自备账号，不计入必选验收。
