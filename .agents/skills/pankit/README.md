# PanKit 开发工具箱 v1.3.1

单独输入 `/pankit` 或 `$pankit` 即可查看指令表。技能名和操作之间留一个空格。首次接入项目或工程结构变化后，调用 `init`。日常开发直接遵循根规则，PanKit 只在点名调用时执行。

| 操作 | 斜杠调用（Claude Code） | Codex |
| --- | --- | --- |
| 初始化或刷新项目配置、目录和编译说明 | `/pankit init` | `$pankit init` |
| 查看项目结构、各仓库分支和改动概况 | `/pankit status` | `$pankit status` |
| 新对话快速了解工程进度 | `/pankit analyze` | `$pankit analyze` |
| 同步当前安装版本的开发规则 | `/pankit update` | `$pankit update` |
| 只读检查待提交改动 | `/pankit check` | `$pankit check` |
| 整理文档、检查注释并本地提交 | `/pankit commit` | `$pankit commit` |
| 整理已有文档和索引 | `/pankit docs` | `$pankit docs` |
| 提取一个项目技能 | `/pankit extract` | `$pankit extract` |
| 查看项目技能及其用法 | `/pankit list` | `$pankit list` |
| 查看全部指令或单项用法 | `/pankit help` | `$pankit help` |

## 初始化与刷新项目配置

在项目根目录执行 `$pankit init`（Claude Code 使用 `/pankit init`）。首次接入时写入[开发规则](assets/project-agents.md)，建立项目说明和 `docs/README.md` 文档索引。初期只有空目录也可以初始化。

新增仓库、移动模块或更换工具链后，再次执行同一指令。PanKit 会重新扫描整个项目，按当前工程文件、构建脚本和 CI 配置核对旧说明。已有 PanKit 规则时只刷新以下两个文件。

| 文件 | 更新内容 |
| --- | --- |
| `README.md` | 给使用者介绍各目录和仓库的用途、技术栈、环境要求、编译与运行步骤，链接到已有详细文档。 |
| `AGENTS.md` | 告诉 Agent 各模块在哪里修改、在哪个目录执行哪些构建和验证命令、跨仓库改动需要联动检查哪些模块，以及要遵守的项目约束。 |

例如，`Device/` 下的 `PC/` 和 `Firmware/` 各有自己的 Git 仓库。在 `Device/` 执行 `$pankit init` 即可统一维护两个仓库的说明，即使 `Device/` 本身没有 Git。子仓库已有的说明和规则会作为参考，更新集中在 `Device/` 根目录。

刷新会保留人工约束、技能索引和通用规则，原地修正已核实的过期内容。内容一致时跳过写入。默认只读取构建配置，完成后报告仓库、编译入口、文件改动和待确认项。已有文档缺少索引时，可用 `docs` 按范围补齐。

在上面的 `Device/` 中，`status` 分别列出两个仓库的分支和改动，`analyze` 和 `check` 按指定范围核对各仓库。例如 `$pankit check PC/` 只检查上位机的改动。`commit` 仅按授权范围逐仓库提交，共同根下未纳入 Git 的文档无法随子仓库提交。

## 新对话接手工程

在目标项目的新对话里直接发送 `$pankit analyze`。Agent 会读取项目规则和文档索引，核对当前分支的近期提交、未提交改动及关键源码，简要说明项目做到哪里、哪些工作还在本地、验证情况和下一步从哪个文件继续。

示例回复（虚构项目）

> 下载工具当前在 `feature/retry` 分支。断线重试逻辑已提交，取消下载时的处理还在本地修改中。
>
> - **最近完成** — 超时后最多重试三次（`a12bc34`）。
> - **正在进行** — `src/download/client.py:82` 新增了取消标志，重试循环尚未检查该标志。
> - **验证与阻塞** — 已有超时测试，当前版本的运行结果未知。尚缺取消后停止重试的用例。
> - **下一步** — 从 `client.py:96` 的重试循环继续，核对发起下一次请求前的取消条件。

| 想了解的内容 | Codex 示例 |
| --- | --- |
| 指定模块或章节的进度 | `$pankit analyze 下载模块` 或 `$pankit analyze 02` |
| 指定文件或函数 | `$pankit analyze src/download/client.py` 或 `$pankit analyze StartDownload` |
| 追踪具体行为 | `$pankit analyze 点击下载后，超时参数从哪里传入？` |
| 另一个工程 | `$pankit analyze --project "D:\Work\Device Tool" 通信模块` |

结果只显示在对话里。旧项目也可直接分析。缺少章节索引时会通过文件搜索和源码引用定位。具体技术问题会给出相关调用关系、文件路径和行号。Claude Code 使用 `/pankit analyze`，参数相同。

## 常用示例

- `/pankit help commit` 查看提交参数和示例。
- `/pankit check 已暂存` 只检查暂存区中的版本。
- `/pankit commit 已暂存` 只提交暂存区快照。若其他改动影响编译或测试且只能验证工作区，结果会标明拟提交版本尚未验证。
- `/pankit docs 通信模块` 只整理通信模块及相关索引。
- `/pankit commit 下载模块` 在当前分支提交指定范围。
- `/pankit extract 把刚才解析构建日志的步骤做成技能` 提取指定流程。

帮助、状态、工程分析、检查和技能清单均为只读。只有明确执行 `commit` 才会暂存并提交。上位机默认不打包。

## 项目规则更新

升级技能包后，执行 `$pankit update` 将文档归属、编号、索引维护和提交前检查等通用规范同步到根 `AGENTS.md` 的 `<!-- PanKit:begin -->` 与 `<!-- PanKit:end -->` 之间。项目专属内容和技能索引放在标记外，由 `init` 刷新。两条指令可独立使用。

## 安装与分享

分享整个 `pankit` 目录。接收方按使用的 Agent 放置目录，确认 [SKILL.md](SKILL.md) 位于以下路径。

- Codex 项目使用 `.agents/skills/pankit/SKILL.md`。在技能选择器中打开 PanKit，或直接输入 `$pankit help`。
- Claude Code 项目使用 `.claude/skills/pankit/SKILL.md`。输入 `/pankit help` 查看指令。
- 其他 Agent 可手动读取本目录的 `SKILL.md`，再发送 `pankit help`。若 Agent 需要手动加载项目规则，一并指定项目根目录的 `AGENTS.md`。

根目录的 `README.md` 面向使用者，`docs/README.md` 索引各章节。PanKit 主技能可以跨项目使用。提取的项目技能带有 `pankit-` 前缀，保存在当前项目的 `.agents/skills/` 下。后续遇到匹配任务，Agent 可按 `AGENTS.md` 中的索引直接复用。

[Codex 技能文档](https://learn.chatgpt.com/docs/build-skills) · [Claude Code 技能文档](https://code.claude.com/docs/en/skills)
