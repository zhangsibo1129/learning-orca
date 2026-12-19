# ch01 仓库与工作区结构 + 首次提交

> 验证版本：Orca 1.4.314 | 阶段：L0 | 必修 | 预计：25 分钟

## 1. 目标

- [ ] 能分清 project / repo / worktree / folder 工作区，并读懂 `orca worktree show/list/ps` 的输出
- [ ] 掌握选择器语法（`active` / `current`、`name:`、`id:`、`path:`、`branch:`、`identity:`、`folder:` 等），能用选择器定位工作区
- [ ] 完成一次 git 提交并打标签 `ch01-done`；理解「空仓库无 HEAD 时无法创建新 worktree」的前置条件

## 2. 前置

- 完成 [ch00 心智模型与环境自检](ch00-workspace-and-runtime.md)，且 `labs/lab00/observations.md` 已写好。
- 在仓库根目录下操作（`/Users/zhangsibo/Projects/learning-orca` 或你的克隆路径）。
- 本仓库已有初始提交（维护者初始化时已建立）；`git rev-parse HEAD` 应成功。

## 3. 概念

- **Git 仓库与 folder 仓库**：`orca repo add` 注册目录时，git 仓库为 `kind: "git"`；普通目录需要 `--kind folder`。folder 项目只以 `current` 工作区使用，不能创建新的 Git worktree。
- **主工作树与链接工作树**：一个 Git 仓库至少有一个主工作树（通常就是 clone 出来的目录，`isMainWorktree: true`）；`orca worktree create` 会再创建额外的独立 checkout（下一阶段 ch04 再练习）。每个工作区有两套标识：`id`（两段式 `<repoId>::<path>`）与 `identity`（另一套稳定标识），不要混淆。
- **工作区元数据**：除 git 信息外，工作区还有 `displayName`、`comment`、工作区状态（如 `in-progress` / `in-review`）等 Orca 元数据，可用 `orca worktree set` 更新（ch04 练习）。
- **选择器（selector）**：定位对象的通用语法，常用写法：`active` / `current`（按当前目录解析当前工作区）、`name:<displayName>`、`id:<id>`、`path:<path>`、`branch:<branch>`、`identity:<identity>`、`folder:<id>`。具体支持哪些写法以对应命令的 `--help` 为准。
- **HEAD 与初始提交**：`HEAD` 指向最近一次提交；空仓库（无提交）时 `git rev-parse HEAD` 会失败。创建新 worktree 需要一个基准 ref，因此教程把「确认存在初始提交」放在最前面。

## 4. 操作步骤

### 第 1 步：查看仓库详情

```sh
orca repo show --repo name:learning-orca --json
```

预期节选（`id`、`path` 等以你本机为准）：

```json
{
  "ok": true,
  "result": {
    "repo": {
      "id": "4c3618b4-eab0-4f61-8cf6-5418a959b13e",
      "path": "/Users/zhangsibo/Projects/learning-orca",
      "displayName": "learning-orca",
      "kind": "git",
      "gitRemoteIdentity": {
        "remoteName": "origin",
        "remoteUrl": "git@github.com:zhangsibo1129/learning-orca.git"
      }
    }
  }
}
```

记下 `result.repo.id`：它就是 worktree id 中 `::` 前面的部分。

### 第 2 步：查看并使用选择器

```sh
orca worktree show --help    # 查看该命令支持的选择器写法
orca worktree show --worktree active
orca worktree show --worktree name:main
```

预期：

- `active` 与 `name:main` 在本仓库根目录下都定位到同一个主工作树。
- 输出包含 `id`、`identity`、`repoId`、`projectId`、`path`、`head`、`branch`、`isMainWorktree`、`displayName`、`comment` 等字段。
- `active` 按当前 shell 所在目录解析，因此务必在仓库目录内执行；离开仓库目录时改用显式选择器（如 `name:`、`path:`、`id:`）。

失败/回滚：只读命令，无副作用。

### 第 3 步：对比 list 与 ps

```sh
orca worktree list
orca worktree ps
```

预期：

- `worktree list` 列出本机由 Orca 管理的多个工作区；每个条目包含 id、branch（git 工作区）、host、path、displayName、comment 等字段；末尾显示 `scope: local`。出现其它项目是正常的。
- `worktree ps` 是带 agent 状态的紧凑编排摘要，会额外显示每个工作区里的 agent 状态与最近问答，输出比 `list` 长。

### 第 4 步：确认 HEAD

```sh
git rev-parse --short HEAD
git log --oneline -1
git status --short
```

预期：前两条命令成功输出一个提交哈希与提交信息；`git status --short` 为空，或仅显示你在 ch00 写下的 `?? labs/`。

> 若你在一个**全新的空仓库**里从零练习，这一步会失败（`fatal: ambiguous argument 'HEAD'` 或 "No commits yet"）。请先完成第 5 步的首次提交，再去尝试后续章节的 `worktree create`；否则可能因缺少基准 ref 而失败（按 Git worktree 语义推断，本教程未在空仓库上实测）。

### 第 5 步：首次提交并打标签

```sh
git add labs/lab00/observations.md
git commit -m "ch01: 环境自检与工作区结构笔记"
git tag ch01-done
git log --oneline -2
```

预期：`git log` 顶部出现你的提交；`git tag -l` 包含 `ch01-done`。

回滚（如需重做提交）：

```sh
git tag -d ch01-done
git reset --soft HEAD~1
```

修改文件后重新提交即可。

## 5. 练习

1. 新建 `labs/lab01/concept-notes.md`，用你自己的话回答：
   - `projectId`、`repo.id`、worktree 的 `id` 与 `identity` 各标识什么？`repo.id` 出现在 worktree id 的哪一侧？
   - 为什么 `orca repo add` 注册普通目录时需要 `--kind folder`？folder 工作区能使用 `orca worktree create` 吗？
   - `orca worktree list` 与 `orca worktree ps` 的输出差异是什么？
   - 如何用一个选择器定位「当前目录所属的工作区」？请再写出至少两种显式选择器写法。
2. 将 `labs/lab00/observations.md` 与 `labs/lab01/concept-notes.md` 一起提交，并打标签 `ch01-done`（参考第 5 步，提交信息可自行调整）。

**完成标志**：`git log --oneline -1` 显示你的笔记提交；`git tag -l` 包含 `ch01-done`；两份笔记回答完整。

## 6. 自检

- [ ] `labs/lab01/concept-notes.md` 已完成并随提交进入 git 历史。
- [ ] `git rev-parse HEAD` 成功，`git tag -l` 含 `ch01-done`。
- [ ] 能解释 git 工作区与 folder 工作区的区别，以及创建新 worktree 的前置条件。
- [ ] 能用 `active` 与 `name:main` 两种选择器调用 `orca worktree show`。

<!-- 配套脚本 scripts/check-ch01.sh 将在章节定稿后提供，只做只读检查、不自动修复。 -->

## 7. 常见问题

- **现象**：`orca worktree show --worktree active` 报错或指向别处 → **原因**：`active` 按当前 shell 目录解析 → **解决**：确认 `pwd` 在仓库目录内，或改用 `name:<displayName>` / `path:<path>` / `id:<id>` 等显式选择器。
- **现象**：在空仓库里执行 `orca worktree create` 失败 → **原因**：没有可用的基准 ref（无初始提交） → **解决**：先确认 `git rev-parse HEAD` 成功；无提交时先完成一次初始提交。
- **现象**：`orca repo add` 把普通目录登记成 git 型、后续操作异常 → **原因**：`repo add` 默认按 git 型注册 → **解决**：普通目录使用 `--kind folder`；详情看 `orca repo add --help`。
- **现象**：想删除已注册的仓库，却找不到 `orca repo rm` → **原因**：CLI 没有 `repo rm` → **解决**：使用 `orca repo hide` / `orca repo unhide` 隐藏或恢复显示；全部子命令见 `orca repo --help`。
- **现象**：`orca worktree rm` 拒绝删除当前/主工作区 → **原因**：`rm` 不接受 `active` / `current`，必须使用显式选择器，且主工作区不应被删除 → **解决**：本章不要删除任何工作区；练习 worktree 的创建与清理留到 ch04。
- **现象**：`orca worktree show` 输出里的 `id` 与 `identity` 看起来都是标识，容易混淆 → **原因**：`id` 是 `<repoId>::<path>` 两段式，`identity.key` 是另一套稳定标识 → **解决**：日常传参优先用 `active`、`name:`、`path:` 等选择器。

## 8. 延伸阅读

- `orca repo --help`、`orca worktree --help`、`orca worktree show --help`、`orca worktree create --help`
- `orca skills get orca-cli`（Worktrees 章节：worktree 定义、状态列、rm 规则）
- `git help worktree`（主工作树与链接工作树）
