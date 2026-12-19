# ch00 心智模型与环境自检

> 验证版本：Orca 1.4.314 | 阶段：L0 | 必修 | 预计：20 分钟

## 1. 目标

- [ ] 能说出 Orca 的五层结构：应用/运行时 → 项目/仓库 → 工作区/工作树 → Agent 会话 + 终端/文件标签页
- [ ] 能用只读命令完成环境自检：`orca status`、`orca repo list`、`orca worktree current`、`orca agent installed`、`orca account list`
- [ ] 在 `labs/lab00/observations.md` 记录本机环境的 5 项观察结果

## 2. 前置

- macOS 已安装并打开 Orca 1.4.314。
- 终端可以运行 `orca` 命令。若提示 `command not found`，使用完整路径 `/Applications/Orca.app/Contents/Resources/bin/orca`（下文简写为 `orca`）。
- 至少有一个可用的 agent CLI（本机默认是 `dsh`，见 `orca agent installed`）。
- 本章所有命令均为只读，无需 git 经验。

## 3. 概念

- **应用与运行时（app / runtime）**：Orca 桌面 App 与后台 runtime 服务。CLI 的大多数命令需要 runtime 就绪才能工作。自检：`orca status --json` 的 `result.runtime.state` 为 `"ready"`。
- **项目与仓库（project / repo）**：项目是持久身份（本仓库是 `github:zhangsibo1129/learning-orca`）；仓库是注册进 Orca 的本地目录，分 `git` 与 `folder` 两种。`learning-orca` 是 `git` 型仓库。
- **工作区与工作树（workspace / worktree）**：Orca 管理的一个工作上下文。Git 仓库可以有一份或多份工作树（worktree，独立的 checkout）；普通目录则以 `folder` 工作区接入。当前仓库根目录是主工作树 `main`（`isMainWorktree: true`）。
- **Agent 会话（agent session）**：一次 AI 对话实例，有两种形态：`chat`（结构化聊天）或 `terminal`（CLI TUI）。`orca agent installed` 列出可启动的 agent CLI。
- **终端与文件标签页（terminal / file tab）**：Orca 管理的终端标签与文件/diff 标签，将在第 3 章（ch03）使用。

## 4. 操作步骤

### 第 1 步：确认 CLI 版本

```sh
orca --version
```

预期输出形如 `1.4.314`（以你本机安装版本为准；本教程按 1.4.314 实测编写）。

若提示 `command not found`，改用完整路径：

```sh
/Applications/Orca.app/Contents/Resources/bin/orca --version
```

### 第 2 步：自检 runtime

```sh
orca status --json
```

预期关键字段（节选，实际输出字段更多）：

```json
{
  "ok": true,
  "result": {
    "app": {
      "running": true,
      "desktopWindowStatus": "available"
    },
    "runtime": {
      "state": "ready",
      "reachable": true,
      "appVersion": "1.4.314"
    }
  }
}
```

- 若 `result.runtime.state` 不是 `"ready"`：确认 Orca App 已启动，等待几秒后重试。App 没在运行时可以执行 `orca open` 启动（它会打开 Orca 并把窗口带到前台）。
- 人读时也可以省略 `--json`：`orca status`。

### 第 3 步：看已注册的仓库

```sh
orca repo list
orca repo show --repo name:learning-orca --json
```

预期：

- `orca repo list` 的输出中能找到 `learning-orca`（也会列出本机其它已注册项目）。
- `orca repo show` 的 `result.repo` 中：`kind` 为 `"git"`；`path` 指向你的仓库目录；`gitRemoteIdentity.remoteName` 为 `"origin"`；`projectId` 形如 `github:zhangsibo1129/learning-orca`。记下 `repo.id`（= `result.repo.id`），它就是后续 worktree id 中 `::` 前半段。

### 第 4 步：定位当前工作区

```sh
orca worktree current
orca worktree list
orca worktree ps
```

预期：

- `worktree current` 返回当前目录所属工作区，包含两段式 id `<repoId>::<path>`、`branch: refs/heads/main`、`isMainWorktree: true` 等字段。
- `worktree list` 列出本机由 Orca 管理的多个工作区（包含其它项目也是正常的）。
- `worktree ps` 是带 agent 状态的紧凑编排摘要，会显示各工作区最近的提问/回复，输出可能较长。

> 提示：`worktree current` 按当前 shell 目录解析；请确保 `pwd` 位于 `learning-orca` 仓库内。

### 第 5 步：看可用 agent 与账号

```sh
orca agent installed
orca account list
```

预期（本机参考）：

- `orca agent installed` 列出 `codex`、`trae`、`opencode`、`dsh`，其中 `dsh`（DeepSeek Harness）标记为默认（`default: true`）。不同机器安装的 agent 可能不同，以你的输出为准。
- `orca account list` 按提供商分组显示托管账号；`system` 表示该提供商在 Orca 之外自己的登录（active）。

## 5. 练习

在仓库根目录下新建并写入 `labs/lab00/observations.md`，回答以下 5 个问题（答案来自你本机的实际输出）：

1. 你的 `orca --version` 与 `orca status --json` 中 `result.runtime.state` 分别是什么？
2. `orca repo show --repo name:learning-orca --json` 中 `kind`、`result.repo.id`、`projectId` 分别是什么？
3. `orca worktree current` 输出的 `id`、`branch`、`isMainWorktree` 分别是什么？
4. 你的本机默认 agent id 是哪个？`orca agent installed` 还列出了哪些 agent？
5. `orca account list` 里有哪些提供商显示了 `system` 账号？

**完成标志**：`labs/lab00/observations.md` 存在，且 5 个问题都有基于本机输出的回答。

> 本章不需要 `git commit`；下一章（ch01）会把这份笔记作为首次提交内容的一部分。

## 6. 自检

- [ ] 能不看资料解释 runtime、project/repo、workspace/worktree、agent 会话的区别。
- [ ] 能说出 `orca status --json` 中判断就绪的关键字段（`result.runtime.state`）。
- [ ] `labs/lab00/observations.md` 已完成并包含 5 个问题的答案。
- [ ] 知道本机默认 agent id（本机为 `dsh`）。

<!-- 配套脚本 scripts/check-ch00.sh 将在章节定稿后提供，只做只读检查、不自动修复。 -->

## 7. 常见问题

- **现象**：`zsh: command not found: orca` → **原因**：CLI 目录不在 `PATH` → **解决**：使用完整路径 `/Applications/Orca.app/Contents/Resources/bin/orca`，或把该目录加入 `PATH`。
- **现象**：`orca status` 显示 runtime 未就绪或连接失败 → **原因**：Orca App 未启动或正在重启 → **解决**：确认 App 已启动并等几秒重试；未运行时执行 `orca open`。
- **现象**：`repo show --repo name:learning-orca` 报找不到仓库 → **原因**：该仓库尚未注册进 Orca，或当前机器不是本机 → **解决**：先用 `orca repo list` 确认；未注册则通过 Orca 打开项目，或执行 `orca repo add --path <path>`（默认按 git 型注册，普通目录需 `--kind folder`）。
- **现象**：`--json` 输出很长、看不懂 → **原因**：`--json` 是给程序解析的 → **解决**：人读时去掉 `--json`；字段结构以本机输出为准，本章 JSON 只是节选。
- **现象**：`orca account list` 没有列出 `dsh` → **原因**：`account list` 只列 Claude / Codex / OpenCode / Devin / Antigravity 的托管账号 → **解决**：这是正常的；dsh 的模型选择将在下一章用 `orca agent models` 介绍。

## 8. 延伸阅读

- `orca --help`、`orca status --help`、`orca repo --help`、`orca worktree --help`、`orca agent --help`
- `orca skills list`（查看全部内置指南）；`orca skills get orca-cli`（含 Worktrees、Terminals 等章节）
