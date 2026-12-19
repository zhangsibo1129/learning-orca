# NOTES

版本漂移、踩坑记录，以及本教程的编写约定与事实核查清单。

## 版本基线

- 编写基线：**macOS · Orca 1.4.314**（2026-12-19 本机实测）。
- 命令核验方式：本机 `orca --help` + `orca agent-context --json`（441 条命令 schema）+ `orca skills list/get` + 只读状态命令输出。
- 若你的 Orca 版本不同：先运行 `orca --version`，再对正文命令执行 `orca <cmd> --help` 核对参数；差异可记录到本文件「版本漂移记录」。

## 事实核查：容易写错的命令

以下命令在本机 1.4.314 中**不存在**或形式不同，教程正文不要写：

| 容易误写 | 实际情况 |
| --- | --- |
| `orca repo rm` | 不存在；只有 `repo hide` / `repo unhide` |
| `orca automation`（单数） | 真实命令是复数 `orca automations`（list/show/create/edit/remove 等） |
| `orca mcp add/remove` | `orca mcp` 当前只有 `list`；MCP 服务器在 Orca 的 Settings 中配置，插件可贡献 `mcpServers` |
| `orca plugin publish` | 不存在；发布走 Git tag + 仓库 topic（详见 `orca skills get orca-plugin-authoring`） |
| `orca skills create` | 不存在；自定义 skill 直接写 `SKILL.md`（见 `~/.agents/skills/`） |

## 已在本机确认的事实

- 默认 agent：`dsh`（DeepSeek Harness）；本机已安装 `codex`、`trae`、`opencode`、`dsh`；未安装 `claude` CLI。
- `learning-orca` 已注册为 `git` 型仓库（`projectId` 形如 `github:zhangsibo1129/learning-orca`）。
- `account list` 只列 Claude / Codex / OpenCode / Devin / Antigravity 的托管账号；`system` 表示提供商自己的登录，dsh 的模型在 `orca agent models` 中选择。
- `worktree list` 会列出本机由 Orca 管理的多个工作区（含其它项目）；`worktree ps` 是带 agent 状态的紧凑摘要。
- `orca agent --help` 是有效命令，会列出 `agent` 子命令（如 `launch`、`installed`、`models`、`send`、`wait`）。
- 本机 `plugin list` 仅有 2 个官方主题插件；`mcp list`、`automations list`、`environment list`、`artifacts list` 为空；`adb`、`multipass` 未安装，`docker`、`gh`、`node`、`xcrun` 可用。

## 未验证 / 待实测事项

编写章节时，以下内容需实测或截图核实后再作为「已验证」内容写入：

- UI 按钮、侧栏位置、Settings 页面路径（正文暂以 CLI 表述，UI 仅作辅助说明）。
- 空仓库（无任何提交）时 `orca worktree create` 的具体报错（当前按 Git worktree 需基准 ref 的语义推断）。
- 远程/SSH/配对服务器（`--on`、`environment`、`host`）的实际行为。
- 多 bot 群聊中实时协作流程；bot Item 的 `needs-you` / `waiting` 状态流转。
- 插件面板审批流程、`plugin dev watch --check --shot` 的真实输出（目前依据内置指南与 help）。
- 云环境 provider、artifacts 公开发布的账号前置与限制（目前依据指南与 help）。
- macOS 上模拟器 / Computer Use 的权限表现与跨平台替代方案。

## 编写约定

1. **CLI 优先**：正文命令必须来自本机已验证的命令面；无法验证的 UI 细节标注「未验证/推断」。
2. **可回滚**：改状态类命令只在练习步骤出现，并附回滚方法；多 worker 练习使用独立 worktree。
3. **命令分级**：只读类可随意执行；改状态类按步骤执行；高危/全局类只讲不做。
4. **版本标注**：每章头部写 `验证版本：Orca 1.4.314 | 阶段 | 必修/选学 | 预计时长`。
5. **进度标记**：完成一章后提交，并打标签 `chXX-done` 作为回滚点。

## 版本漂移记录

| 日期 | Orca 版本 | 章节/命令 | 现象与差异处理 |
| --- | --- | --- | --- |
| 2026-12-19 | 1.4.314 | 全仓库初始化 | 建立基线 |

## 调研来源

- 本教程大纲由 4 个只读调研 worker 并行调研本机 Orca 1.4.314 后汇总：入门基础、多智能体编排、进阶扩展、课程结构与仓库设计；关键结论经 `orca --help` 与 `orca agent-context --json` 交叉核对。
- 2026-12-19 初始化时，本仓库尚无任何提交；本次提交为仓库的首个提交。
