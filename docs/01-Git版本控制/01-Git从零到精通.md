# 01 Git 从零到精通

[选课](../../README.md) · [总目录](../README.md) · [分类目录](00-README.md)

从第一次提交练到分支协作与误操作恢复。你会用同一份购物单分清磁盘、暂存区和提交里的三个版本。

学习条件　建议使用带 Git Bash 的 Git for Windows 2.40 或更新版本。部分选项在旧版本不可用，可用 `git --version` 核对。前半段只用本地目录，无需账号。命令中的短提交号、路径、时间、作者、语言和进度提示会变化。

1. 第 2 至 6 章的购物单练习可顺序做。其余示例独立选用。标为语法的行只说明格式。
2. 遇到覆盖、删除、改写历史或远程操作，先停下核对目标与授权。用额外副本保留文件、忽略项和未提交内容，记下原提交号。

实测范围　购物单、按块暂存、两个副本的协作和二分定位均在 Git for Windows 2.55.0 的本地练习仓库验证。排障命令按各自前提选读，未连接线上仓库。

## 篇内目录

- [01 快照与四个工作区域](#01-快照与四个工作区域)
  - [四个区域](#01-01-保存过的文字到底在哪儿) · [对象与指针](#01-02-只改一行也要把整个项目再存一遍吗) · [命令语法](#01-03-命令里的方括号也得敲吗)
- [02 配置与建库](#02-配置与建库)
  - [配置](#02-01-提交人写错了要重新登录吗) · [初始化](#02-02-为什么空目录就能开始记版本) · [克隆](#02-03-别人已经建好了我还要-init-吗)
- [03 选择改动并提交](#03-选择改动并提交)
  - [看状态](#03-01-文件名前两个位置都出现-m-是不是报错) · [挑选改动](#03-02-同一个文件能只交一半吗) · [提交](#03-03-暂存区和工作区不同到底交哪份) · [删除与忽略](#03-04-加入忽略名单为什么还报修改)
- [04 差异和历史检索](#04-差异和历史检索)
  - [差异](#04-01-为什么刚-add-完再-diff-什么也看不见) · [查历史](#04-02-我只记得旧词-milk-能查到它去哪儿了吗) · [追一行](#04-03-找到了提交号还得切回去看文件吗)
- [05 分支与合并](#05-分支与合并)
  - [分叉](#05-01-两个人从同一版出发会有两份文件夹吗) · [分支名](#05-02-建了分支为什么星号还在-main-旁边) · [切换](#05-03-那行没交的-coffee-会跟着切过去吗) · [合并](#05-04-为什么合完分支却没多出一次提交)
- [06 远程与同步](#06-远程与同步)
  - [远程名](#06-01-origin-是大家约定的服务器吗) · [获取](#06-02-同事交了新版本我能先看看吗) · [拉取](#06-03-我决定接收这版时还要再-fetch-一次吗) · [推送](#06-04-为什么我能下载却推不上去)
- [07 撤销与恢复](#07-撤销与恢复)
  - [选工具](#07-01-我说的撤销到底想撤哪一层) · [还原文件](#07-02-撤出暂存会把我刚写的字删掉吗) · [移动分支](#07-03-刚提交太早还能把内容留在待交清单吗) · [抵消提交](#07-04-上线后发现错字为什么不删掉那次提交) · [清理与救援](#07-05-删掉的草稿都能从-reflog-找回来吗)
- [08 整理历史和临时工作](#08-整理历史和临时工作)
  - [变基](#08-01-两次修改能合成一条清楚的记录吗) · [选取补丁](#08-02-发布分支只缺一个修复也要合入整个开发分支吗) · [暂存草稿](#08-03-半成品还没写完怎么空出工作区) · [版本标签](#08-04-名字都指向提交为什么还要标签)
- [09 定位回归与维护仓库](#09-定位回归与维护仓库)
  - [二分排查](#09-01-一百个版本都可能出错要逐个试吗) · [并行工作树](#09-02-想同时打开两个分支必须重新克隆吗) · [子模块](#09-03-为什么主仓库有个目录进去却是空的) · [检索与导出](#09-04-想在旧版搜一个词还要切换分支吗) · [对象与维护](#09-05-文件到底有没有进刚才的提交)
- [10 现场恢复和团队约定](#10-现场恢复和团队约定)
  - [排障](#10-01-发生误操作先抢救哪一份) · [协作](#10-02-交接时怎样让别人看懂这次改动)

## 01 快照与四个工作区域

改完一行，按了保存，也按了提交。同事为什么还看不到？先沿着这行字走一遍。每到一处，问自己能不能从那里把它读回来。

### 01-01 保存过的文字到底在哪儿？

编辑器把字写到磁盘上的文件。Git 把这片可以直接编辑的地方叫工作区。`git add` 把你选中的版本记进暂存区，普通的 `git commit` 再把这份清单记成本地的一个版本。

我在 add 之后又改了一个字，提交会顺便带上吗？

不会。就像给作业拍照后又在纸上补了一笔，照片仍然是拍摄那一刻的内容。第 3 章会用同一文件的两个版本亲手验一次。

1. 工作区 Working Tree 是能直接编辑的文件。新文件尚未跟踪时常见 `Untracked`，已跟踪内容变动会显示 `Modified`。
2. `add` 将选中的版本放进索引 Index，通常对应 `.git/index`。`add -p` 还能按差异块挑选。`restore` 默认把指定路径的索引版本写回工作区。
3. `commit` 在本地仓库保存快照并推进当前分支。对象一般在 `.git/objects`。路径形式的 `reset` 可用提交更新索引，切换分支的 `switch` 或 `checkout` 还会调整检出的文件。
4. `push` 把已提交工作分享给远程，例如 GitHub、GitLab 或另一个本地仓库。`fetch` 取回对象并更新相应的远程跟踪引用，如 `origin/main`。
5. `clone` 建立一份新仓库。已有仓库要整合更新时，`pull` 先获取再按策略快进、合并或变基。`reset --hard` 还会覆盖索引和文件，详见第 7 章。

### 01-02 只改一行也要把整个项目再存一遍吗？

一次提交描述一份完整快照。内容相同的文件可以复用同一份数据，所以“能还原整棵目录”和“磁盘上多出整棵副本”是两回事。

那切分支为什么这么快？

先看分支指向哪次提交，再看那次提交引用了哪些目录和文件。移动分支名很便宜，切换时要实际写回多少文件则取决于差异。

本地仓库用内容标识对象，文件内容相同就能复用。用第 3 章的提交在第 9 章检查这些关联。

| 对象 | 记下什么 |
| --- | --- |
| Blob | 文件内容，不含文件名 |
| Tree | 目录条目、模式、名字和所指对象 |
| Commit | 根树、父提交、作者、提交者与说明 |
| Tag | 附注标签的目标和说明，目标通常是提交 |

分支是指向提交的引用。常见的松散引用位于 `.git/refs/heads/`，也可被打包或采用其他引用存储方式。HEAD 通常指向当前分支，直接指向提交时叫游离 HEAD。

怎么顺着父提交走？`HEAD~3` 沿第一父线回三代，等于 `HEAD^^^`。`HEAD^2` 则取合并提交的第二个父提交。记住 `~n` 数代数，`^n` 选第几个父提交。

`git log A..B` 看能从 B 到达而从 A 到不了的提交。`git log A...B` 看两边各自独有的提交。换成 `git diff A...B`，比较的是共同祖先到 B 的内容差异。

### 01-03 命令里的方括号也得敲吗？

先找动词，再找要替换的名字。比如 `git init [-b <name>]` 想表达的是“可以顺便给初始分支起名”。

文件名也叫 main 怎么办？

在接受路径的命令里，用 `--` 划清界限。比如 `git log -- main` 查名叫 main 的路径，`git log main` 通常查这个分支，名字冲突时还可能报歧义。

| 符号 | 是否输入 |
| --- | --- |
| `<...>` | 不输入 |
| `[...]` | 不输入 |
| `a \| b` | 不输入 |
| `...` | 不输入 |
| `--` | 要原样输入 |
| `@{n}` | 要原样输入 |

- `<...>`　用途　必填占位符　尖括号及里面的词只是一个代称，输入时要整段替换成你自己的真实值（如分支名、文件路径、提交哈希）。 例子　`<branch>` → `main`
- `[...]`　用途　可选内容　中括号里的参数或选项可写可不写。省略不写时使用默认行为，写的时候也不要带上中括号。 例子　`git init [-b <name>]` → `git init` 或 `git init -b main`
- `a | b`　用途　多选一（互斥）　竖线分隔多个备选项，一次只能从中选一个使用。 例子　`[--soft | --hard]` → `--soft`
- `...`　用途　可重复多项　表示前面的参数可以连续传入多个，彼此用空格隔开。 例子　`<file>...` → `a.js b.js`
- `--`　用途　参数/路径分隔符（例外）　明确告诉 Git `--` 后面全是文件路径而非分支名或选项，避免文件名和分支名冲突。 例子　`git restore -- main`（还原名为 main 的文件）
- `@{n}`　用途　引用日志编号（例外）　如 `stash@{0}`、`HEAD@{2}` 中的大括号是 Git 真实语法（Windows PowerShell 中建议加引号 `'stash@{0}'`）。 例子　`git stash apply 'stash@{0}'`（先核实条目归属，多个工作树共用暂储列表）

一句话速记　看到语法 `git config [--global | --local] <key> [<value>]` 时，脱掉所有 `[ ]`、`< >`、`|`，把占位词换成真实值，实际敲入终端的就是 `git config --global user.name "Alice"`（含空格的值用引号包裹）。

自测　同事说“已经 commit 了”，你能立即从服务器取到吗？

答案　还要确认他推到了哪个远程分支。提交只增加本地历史，上传成功后你才能从相应远端取回。

[返回篇内目录](#篇内目录) · [返回分类](00-README.md)

## 02 配置与建库

先做一个可以放心改错的练习仓库。后面第 3 至 6 章都在同一个目录做，其他示例按场景选读。

### 02-01 提交人写错了要重新登录吗？

命令　`git config`

提交上的姓名和邮箱是作者信息。服务器允许谁上传，由认证和仓库权限决定。改姓名并不会更换登录账号。

只想让这份作业用另一个邮箱呢？

在已经初始化的练习目录用 `--local`，再查值来自哪个文件。若输出和预想不同，检查更具体的配置和环境变量。

在可丢弃的新目录中开始。只创建一次，已有 git-class 目录就先换一个未使用的名字。以下命令用 Git Bash。

```bash
git init -b main git-class  # 在新目录建练习仓库
cd git-class
git config --local user.name "Learner"    # 只写练习仓库
git config --local user.email "learner@example.invalid"
git config --show-origin --get user.email
```

预期结果　输出含 `file:.git/config` 和 `learner@example.invalid`。位置格式随平台变化，实际协作时填自己的提交身份。

语法参考，替换占位符后按需选用

```text
git config [--system | --global | --local] <key> [<value>]
```

| 参数 | 作用域 / 类型 |
| --- | --- |
| `--system` | 系统级配置 |
| `--global` | 用户级配置 |
| `--local` | 仓库级配置 |
| `--worktree` | 工作树级 |
| `-l / --list` | 查询 |
| `--show-origin` | 调试 |
| `--show-scope` | 调试 |
| `--get <key>` | 查询 |
| `--unset <key>` | 删除 |
| `-e / --edit` | 交互编辑 |

- `--system`　作用于操作系统所有用户（通常位于 `/etc/gitconfig`），需要管理员权限，优先级最低。
- `--global`　作用于当前操作系统用户的所有仓库（`~/.gitconfig`），日常最常用。
- `--local`　默认级别。仅作用于当前仓库（`.git/config`），优先级高于 `--global`，适合为公司/个人项目配置不同邮箱。
- `--worktree`　启用 `extensions.worktreeConfig` 后可单独覆盖仓库级设置，否则等效于 `--local`。临时命令行设置仍可覆盖。
- `-l / --list`　列出当前生效的所有配置键值对（按覆盖顺序输出）。
- `--show-origin`　搭配 `--list` 使用，显示每条配置具体来自磁盘上的哪一个文件。
- `--show-scope`　显示每条配置所属的作用域（`system` / `global` / `local` / `command`）。
- `--get <key>`　精确读取指定配置项的当前最终生效值。
- `--unset <key>`　删除指定层级中的某个配置项。若有多个同名键需用 `--unset-all`。
- `-e / --edit`　使用默认编辑器直接打开对应层级的配置文件。

可选的全局设置。会影响当前用户的其他仓库，先记录原值，按团队约定选用，别整段执行。

```bash
# 1. 配置提交身份（必须）
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# 2. 默认主分支设为 main，拉取默认使用 rebase
git config --global init.defaultBranch main
git config --global pull.rebase true

# 3. 中文路径不转义为八进制、自动处理换行符（先核对 .gitattributes，Windows 常见 true，其他平台常见 input）
git config --global core.quotepath false
git config --global core.autocrlf input

# 4. 配置简短别名：git lg 查看图形化日志
git config --global alias.lg "log --oneline --graph --decorate --all"

# 5. 排查配置冲突来源
git config --list --show-origin --show-scope
```

预期结果　查配置来源时会出现作用域、文件和值。全局写入会影响其他仓库，练习只需前面的本地设置。

### 02-02 为什么空目录就能开始记版本？

命令　`git init`

`init` 建立保存历史所需的元数据。即使屏幕显示 `main`，这时还没有任何提交可以回看。

怎么确认自己没建到上一层目录？

查仓库顶层的绝对路径。路径不对就停下来检查，别急着把整个上级目录加入版本库。

沿用刚才的目录，不必再初始化一次。

```bash
git rev-parse --show-toplevel   # 找顶层目录
git status --short --branch     # 读当前分支和状态
```

预期结果　路径末尾是 git-class。英文环境的分支行类似 `## No commits yet on main`，没有首个提交。

语法参考，替换占位符后按需选用

```text
git init [-b <branch-name>] [--bare] [<directory>]
```

| 参数 | 说明 |
| --- | --- |
| `<directory>` | 目录路径 |
| `-b / --initial-branch=<name>` | 初始分支 |
| `--bare` | 裸仓库 |
| `--template=<dir>` | 模板目录 |
| `--shared[=<perm>]` | 权限共享 |
| `-q / --quiet` | 静默模式 |

- `<directory>`　可选。指定要初始化的目录名，不存在时自动创建。省略则初始化当前目录。
- `-b / --initial-branch=<name>`　显式指定初始分支名称（如 `-b main`），覆盖全局 `init.defaultBranch` 配置。
- `--bare`　创建不含工作区的纯对象仓库（通常命名为 `repo.git`），专用于作为远程中心服务器接收 `push`。
- `--template=<dir>`　从指定目录复制默认 hooks 或配置到新创建的 `.git` 目录中。
- `--shared[=<perm>]`　在多用户 Linux 服务器上设为组可写（`group` / `all` / 八进制权限如 `0660`）。
- `-q / --quiet`　仅输出错误与警告，隐藏常规初始化提示。

### 02-03 别人已经建好了我还要 init 吗？

命令　`git clone`

用 `clone` 把已有的历史和分支信息带回来，通常还会准备一份可编辑的文件。手动复制一份工作目录可能漏掉历史。

只想练习，没有账号能克隆吗？

能。第 3 章完成第一次提交后，从仓库的父目录克隆本地路径。进入副本查 `origin`，它会指向原练习目录。

下面是独立练习，可先跳过，等第 3 章提交后再执行。括号让切换目录只影响这一组命令。

```bash
(cd .. && git clone ./git-class git-copy)  # 目标目录须不存在
git -C ../git-copy remote -v                 # 核对副本的来源
```

预期结果　通常看到 origin 的 fetch 与 push 两行，指向 git-class。当前工作目录仍是原仓库。

语法参考，替换占位符后按需选用

```text
git clone [options] <repository-url> [<local-dir>]
```

| 参数 | 类型 |
| --- | --- |
| `-b / --branch <name>` | 检出分支 |
| `--depth <n>` | 浅克隆 |
| `--single-branch` | 单分支 |
| `--recurse-submodules` | 子模块 |
| `-o / --origin <name>` | 远程别名 |
| `--filter=blob:none` | 部分克隆 |
| `--bare / --mirror` | 镜像备份 |

- `-b / --branch <name>`　克隆后直接检出指定的分支或标签（而非远程默认分支）。
- `--depth <n>`　仅拉取最近 `n` 次提交历史（例如 `--depth 1`），极大减少大仓库下载体积与耗时。默认隐含 `--single-branch`。
- `--single-branch`　仅获取指定分支（或默认分支）的历史对象，不下载其他远程分支引用。可用 `--no-single-branch` 关闭。
- `--recurse-submodules`　克隆主仓库后自动递归初始化并检出所有嵌套的 Git 子模块（兼容写法 `--recursive`）。
- `-o / --origin <name>`　将默认远程仓库名从 `origin` 改为自定义名称（如 `upstream`）。
- `--filter=blob:none`　延迟下载文件内容（Blobless Clone）　完整保留提交树与目录历史，仅在真正检出文件时按需拉取文件内容，极适合超大单仓。
- `--bare / --mirror`　`--bare` 克隆裸仓库。`--mirror` 在此基础上完整映射所有 refs（含 tags、notes 等），用于仓库迁移。

示例

```bash
# 浅克隆指定分支到自定义目录
git clone --depth 1 -b release/v2 https://github.com/org/repo.git my-app

# 克隆带子模块的完整项目
git clone --recurse-submodules git@github.com:org/repo.git
```

预期结果　第一种得到 my-app 的浅历史，第二种还会初始化子模块。网址只是示意，不要直接运行。

自测　两个仓库同名同邮箱，是否意味着它们共用一个远程？

答案　提交身份和远程地址相互独立。分别运行 `git remote -v`，没有输出也可能是正常的本地仓库。

[返回篇内目录](#篇内目录) · [返回分类](00-README.md)

## 03 选择改动并提交

把练习文件想成只有一行的购物单。先记下 milk，再试着只交出 tea，把 coffee 留在草稿里。

### 03-01 文件名前两个位置都出现 M 是不是报错？

命令　`git status`

短状态的第一列比较暂存区和上次提交，第二列比较工作区和暂存区。两处都改过就会有两个 M。

新文件还没提交，为什么显示两个问号？

`??` 是未跟踪的整体标记。先让 Git 看见文件，再选进暂存区，就能看出两列各自的用途。

先在 git-class 内确认 list.txt 不存在。后续重定向只覆盖这份练习清单。

```bash
printf 'milk\n' > list.txt  # 新建一行购物单
git status --short
git add -- list.txt         # 选中这一版
git status --short
git commit -m "docs: start list"
```

两次短状态的预期输出。最后提交时另有一行包含 main、可变短编号与 start list。

```text
?? list.txt
A  list.txt
```

| 参数 | 说明 |
| --- | --- |
| `-s / --short` | 精简格式 |
| `-b / --branch` | 分支信息 |
| `-u[<mode>] / --untracked-files` | 未追踪粒度 |
| `--ignored[=<mode>]` | 忽略文件 |
| `--porcelain[=v2]` | 脚本解析 |

- `-s / --short`　以双列状态码输出　左列表示暂存区状态，右列表示工作区状态（`M` 修改，`A` 新增，`D` 删除，`R` 重命名，`??` 未追踪）。
- `-b / --branch`　搭配 `-s` 使用，在首行显示当前分支名及与远程跟踪分支的差异（如 `[ahead 2, behind 1]`）。
- `-u[<mode>] / --untracked-files`　控制未追踪文件展示方式　`no`（隐藏）、`normal`（默认，新目录只显示目录名）、`all`（展开显示新目录下的每个文件）。
- `--ignored[=<mode>]`　一并显示被 `.gitignore` 忽略的文件（`!!` 标记），便于排查为何某文件未被追踪。
- `--porcelain[=v2]`　输出跨版本稳定、无本地化语言干扰的机器可读格式，专供自动化脚本调用。

### 03-02 同一个文件能只交一半吗？

命令　`git add`

可以。用 `git add -p` 逐块挑选，`y` 收下，`n` 跳过，`s` 尝试把一大块拆开。不能拆时先退出，把改动分开再选。

选完才发现选多了怎么办？

有了首个提交后，用 `git restore --staged -- list.txt` 只撤销暂存。再看两个 diff，文件内容仍在磁盘上。

继续使用这张清单。先分两次保存，第二次保存后不再 add。

```bash
printf 'tea\n' > list.txt
git add -- list.txt         # 暂存 tea
printf 'coffee\n' > list.txt  # 只改磁盘
git status --short
git show :list.txt         # 看索引里的正文
```

预期结果如下。

```text
MM list.txt
tea
```

语法参考，替换占位符后按需选用

```text
git add [-A | -u | -p | -n | -f] [<pathspec>...]
```

| 参数 | 范围 |
| --- | --- |
| `<path>` | 指定路径 |
| `.` | 当前目录树 |
| `-A / --all` | 整个仓库 |
| `-u / --update` | 仅已追踪 |
| `-p / --patch` | 交互按块暂存 |
| `-n / --dry-run` | 预演模式 |
| `-f / --force` | 强制添加 |
| `-N / --intent-to-add` | 意图标记 |

- `<path>`　暂存单个文件、目录或通配符（如 `src/*.ts`）。
- `.`　暂存当前目录及其所有子目录中的新增、修改与删除（不包含上级目录改动）。
- `-A / --all`　不限定路径时，暂存全仓的新增、修改与删除，普通忽略文件除外。
- `-u / --update`　仅暂存已被 Git 追踪文件的修改和删除，忽略所有新建的未追踪文件。
- `-p / --patch`　逐块（Hunk）审查差异并决定是否暂存。交互指令　`y` 暂存、`n` 跳过、`s` 拆分更小块、`e` 手动编辑 diff、`q` 退出。用于将一个文件的多处修改拆成多个独立提交。
- `-n / --dry-run`　不真正写入暂存区，仅打印哪些文件将会被添加。
- `-f / --force`　强制暂存已被 `.gitignore` 规则忽略的文件。
- `-N / --intent-to-add`　在暂存区为新文件建立空占位条目，使其可出现在 `git diff` 中，而不立即暂存内容。

如果两处修改已经同时写进文件，还能只选第一处吗？

另开一个 Git Bash 窗口，在空目录中试。这里刻意让两处修改中间隔开八行，使用默认差异上下文。

```bash
git init -b main select-demo
cd select-demo
seq 1 10 > numbers.txt   # 先保存十行，每行一个数字
git add -- numbers.txt
git -c user.name=Student -c user.email=s@example.invalid commit -m "docs: ten lines"
sed -i '1s/1/one/;10s/10/ten/' numbers.txt  # 只在这个练习文件上原地改写
git add -p -- numbers.txt  # 第一块选 y，第二块选 n
git diff --cached -- numbers.txt
git diff -- numbers.txt
```

预期输出节选。第一份差异只有第一行变化。

```text
-1
+one
```

第二份差异留下了第十行。

```text
-10
+ten
```

若只看到一整块，先试 `s`。不能拆时按 `q` 退出并核对差异配置。做完回到刚才的窗口，原来的 git-class 仍保留 tea 和 coffee。

### 03-03 暂存区和工作区不同到底交哪份？

命令　`git commit`

普通提交读取暂存区。平时先用 `git status` 查范围，用 `git add` 挑内容，再核对 `git diff --cached` 的加减行，最后执行 `git commit`。

能不能直接用 commit -a 省一步？

这个练习不行。`-a` 会把已跟踪文件的新改动也带上，coffee 就会覆盖原来挑好的 tea。带路径的提交也要单独看语义。

保持 MM 状态。第一条命令若显示其他文件，先停下来检查。

```bash
git diff --cached -- list.txt   # 预期删除 milk，加入 tea
git commit -m "docs: choose tea"
git show HEAD:list.txt          # 看刚交出的内容
cat list.txt                    # 看工作区
git status --short
```

最后三条的预期输出。最后一行开头有一个空格，M 位于第二列。

```text
tea
coffee
 M list.txt
```

语法参考，替换占位符后按需选用

```text
git commit [-a] [-m "<msg>"] [--amend] [--no-edit]
```

| 参数 | 分类 |
| --- | --- |
| `-m <msg>` | 提交信息 |
| `-a / --all` | 自动暂存 |
| `--amend` | 修正上次提交 |
| `--no-edit` | 保持原说明 |
| `-v / --verbose` | 编辑时附差异 |
| `--allow-empty` | 空提交 |
| `-n / --no-verify` | 跳过钩子 |
| `-s / --signoff` | 签署声明 |
| `-S / --gpg-sign` | 数字签名 |
| `--fixup=<commit>` | 自动整理标记 |
| `--squash=<commit>` | 压缩合并标记 |
| `--date=<date>` | 指定作者时间 |

- `-m <msg>`　直接在命令行指定提交说明。多次传入 `-m "标题" -m "正文"` 会以空行分隔成多段。省略 `-m` 则打开编辑器撰写详细说明。
- `-a / --all`　自动把所有已追踪文件的修改和删除加入暂存区并提交（等价于 `git add -u` + `commit`）。不会包含新建的未追踪文件。
- `--amend`　替换最近一次提交，默认会带入已暂存内容。仅改说明可用 `--amend --only` 且不带路径，见第 10 章。不要改写已共享的提交。
- `--no-edit`　常与 `--amend` 连用（`git commit --amend --no-edit`），直接复用上次提交信息而不弹出编辑器。
- `-v / --verbose`　在提交消息模板底部附差异供核对，这份补丁不会写入提交说明。
- `--allow-empty`　允许在没有任何文件改动的情况下生成提交（常用于触发 CI/CD 流水线）。
- `-n / --no-verify`　跳过 `pre-commit` 与 `commit-msg` 本地校验钩子（如 ESLint/Husky），仅应急使用。
- `-s / --signoff`　在提交信息末尾自动追加 `Signed-off-by: Name <email>`（开源项目 DCO 协议要求）。
- `-S / --gpg-sign`　用已配置的密钥为提交签名。托管平台还需能验证签名和身份，才可能显示 Verified。
- `--fixup=<commit>`　创建一个前缀为 `fixup!` 的补丁提交，后续运行 `git rebase -i --autosquash` 时自动合并到目标提交并丢弃其提交信息。
- `--squash=<commit>`　类似 `--fixup`，生成 `squash!` 提交，变基时会保留并让你合并编辑两者的提交说明。
- `--date=<date>`　覆盖提交的 AuthorDate（如 `--date="2026-01-15 10:00:00"`）。

### 03-04 加入忽略名单，为什么还报修改？

命令　`git rm / git mv`

忽略规则主要决定新文件会不会被发现。已经列入版本的文件仍会被检查。先判断目标是本地也删掉、只让 Git 停止跟踪，还是换名字。

只在我电脑上保留配置可以吗？

可以先备份，再把规则写进 `.gitignore`，核对索引删除。提交后别人更新时原受跟踪文件可能被移除，要提前通知他们保存本地值。

只预览，不删除这张清单。

```bash
git mv -n list.txt order.txt     # 预览改名，保留现状
git check-ignore -v -- test.log  # 若有匹配，显示规则来源
```

预期结果　第一条显示拟移动的路径，list.txt 仍在。第二条无匹配时没有输出且退出码为 1。下面的 .env 与 dist 是单独的练习。

| 参数 | 适用指令 |
| --- | --- |
| `--cached` | git rm |
| `-r` | git rm |
| `-f / --force` | git rm / mv |
| `-n / --dry-run` | git rm / mv |

- `--cached`　常用　仅从暂存区和 Git 追踪中移除文件，保留本地工作区磁盘文件。适用于把误提交的 `.env` 或配置文件加入 `.gitignore` 后取消追踪。
- `-r`　递归移除整个目录及其下所有文件。
- `-f / --force`　强制删除有未提交修改的文件，或覆盖已存在的目标路径。
- `-n / --dry-run`　预演模式，仅展示将要删除/移动的文件列表，不执行实际操作。

#### 想停止跟踪，却要保留本机文件，怎么检查？

另用一个只有虚构数据的练习仓库。假设已提交根目录的 `.env` 和 `dist/demo.txt`，两者现在都还在，`.gitignore` 尚未包含以下规则。用假配置，避免把真密钥写入历史或显示在差异里。若已经泄露，先按第 10 章轮换。

1. 先把本机文件另存到仓库外，打开副本核对内容。通知使用这份历史的人也先备份，他们更新到删除记录时可能失去原文件。
2. 在仓库根目录运行 `git status --short` 和 `git ls-files -- .env dist/`。前者应为空，后者应只列出这两个文件。若有其他改动、未处理的暂存项或路径不符，停下。
3. 用编辑器在根目录的 `.gitignore` 末尾各加一行。若文件还不存在，先创建它。不要覆盖已有规则。

```text
/.env
/dist/
```

4. 先预演，再按行执行。任何一行失败或显示了计划外的路径都要停下。

```bash
git rm -rn --cached -- .env dist/  # 预演，只检查范围
git add -- .gitignore              # 让同事也能收到忽略规则
git rm -r --cached -- .env dist/   # 仅从索引移除
git diff --cached                  # 逐行复核待交补丁
git check-ignore -v -- .env dist/demo.txt
test -f .env && test -f dist/demo.txt && echo "local copies OK"
```

预期结果　补丁同时显示规则新增和两个路径删除。忽略检查应指向刚写的规则。看到下行，再逐个比对本地文件与备份内容。任一检查不符时不要提交。

```text
local copies OK
```

5. 仅在上述检查全部通过时提交，再查索引和磁盘。

```bash
git commit -m "chore: stop tracking .env and dist artifacts"
git ls-files -- .env dist/   # 已不在索引
git status --short           # 规则已提交，本地副本被忽略
```

预期结果　提交后两条查询都应为空。本地副本仍应与备份一致。若还没提交且想撤回暂存，在这次起点干净的练习中可用 `git restore --staged -- .gitignore .env dist/`，再用编辑器撤销自己新增的两行。

.gitignore 核心规则速查　`*.log` 匹配任意目录的 log 文件。`/build/` 仅匹配根目录的 build 文件夹。`doc/**/*.pdf` 匹配 doc 下任意层级 pdf。`!important.log` 例外不忽略（若父目录已被忽略，例外规则不会生效）。

自测　提交后状态仍是右侧一个 M，提交失败了吗？

答案　不一定。查 `git show HEAD:list.txt`，若读到 tea 而工作区是 coffee，正好证明本次只交了暂存的版本。

[返回篇内目录](#篇内目录) · [返回分类](00-README.md)

## 04 差异和历史检索

看到一行可疑代码，先判断它在草稿、待提交版本还是旧提交里。比较前把两端的名字写下来。

### 04-01 为什么刚 add 完再 diff 什么也看不见？

命令　`git diff`

默认 `git diff` 比较暂存区与工作区。两份刚刚变得相同，自然没有差异。改用 `--cached` 就能对照上次提交。

那 HEAD 会把新文件也列出来吗？

从未加入索引的普通新文件通常不会进入这份 diff。用 `git status --short` 补看问号开头的行。

继续比较购物单。

```bash
git diff -- list.txt          # 暂存区与工作区
git diff --cached -- list.txt # 最近提交与暂存区
```

预期结果　第一份补丁有 `-tea` 和 `+coffee`，第二份为空。路径、行号和对象号依实际文件而定。

四大对比基准

```bash
git diff                 # 工作区 vs 暂存区（尚未 add 的改动）
git diff --staged        # 暂存区 vs HEAD（已 add 待 commit 的改动，等同 --cached）
git diff HEAD            # HEAD 到工作区的净差异，通常不含未跟踪文件
git diff main...feature  # 三点语法：仅看 feature 自从 main 分叉以来的改动（PR 视角）
```

预期结果　依次看未暂存、已暂存、相对 HEAD 的最终变化，以及从共同祖先到 feature 的变化。最后一条需要 main 和 feature 都存在。

`git diff HEAD` 没输出，提交就一定没内容吗？

试用独立练习副本。假设 HEAD 和磁盘上的 list.txt 都只有一行 tea，行尾使用 LF，工作区和索引干净。先备份文件。以下命令会改写这份练习清单。

```bash
printf 'coffee\n' > list.txt
git add -- list.txt   # 只把 coffee 放入索引
printf 'tea\n' > list.txt
git diff HEAD -- list.txt      # 两端都是 tea
git diff --cached -- list.txt  # HEAD 到索引
git diff -- list.txt           # 索引到工作区
git status --short
```

预期结果　第一条差异为空。第二条把 tea 换成 coffee，第三条正好反过来。两次变化抵消了，索引仍能提交 coffee。最后一行如下。

```text
MM list.txt
```

| 参数 | 说明 |
| --- | --- |
| `--staged / --cached` | 暂存区对比 |
| `--stat` | 变更统计 |
| `--numstat` | 数字统计 |
| `--name-only` | 仅文件名 |
| `--name-status` | 状态+文件名 |
| `--word-diff` | 词级对比 |
| `-w / --ignore-all-space` | 忽略所有空白 |
| `-b / --ignore-space-change` | 忽略空白数量 |
| `-U<n> / --unified=<n>` | 上下文行数 |
| `-- <path>` | 限定路径 |

- `--staged / --cached`　比较暂存区与 `HEAD`（最新提交）之间的差异。
- `--stat`　不看具体代码行，只展示每个改动文件的增删行数统计图。
- `--numstat`　以机器友好的 `新增行\t删除行\t路径` 表格输出统计。
- `--name-only`　仅列出有变动的文件路径清单。
- `--name-status`　列出变动文件及其操作类型（`M`/`A`/`D`/`R`）。
- `--word-diff`　按词而非按整行高亮差异，阅读长文档或压缩文本时极清晰。
- `-w / --ignore-all-space`　忽略空格和缩进变化，格式化代码后查真实逻辑改动时必用。
- `-b / --ignore-space-change`　忽略空白字符数量变化（如两个空格变四个空格）。
- `-U<n> / --unified=<n>`　设置差异块上下显示的上下文行数（默认 3 行，`-U10` 显示 10 行）。
- `-- <path>`　用双横杠分隔参数与路径，仅对比特定文件或目录的差异。

### 04-02 我只记得旧词 milk 能查到它去哪儿了吗？

命令　`git log`

`git log -S` 会追查这个词出现次数改变的提交。加 `-p` 看补丁，就能分辨增加和删除。

只是把这行挪了个位置，次数没变呢？

试 `-G` 匹配变更行里的正则表达式。用路径、时间或作者缩小范围，浅克隆还要先确认历史是否齐全。

查已经提交过的内容。

```bash
git log -S milk --oneline -- list.txt  # 出现次数有变化的提交
```

预期结果　按时间回看会见到 choose tea 和 start list 两条。coffee 仍是草稿，查不到它的提交。

| 参数 | 分类 |
| --- | --- |
| `-n <num> / -<num>` | 数量限制 |
| `--oneline` | 排版 |
| `--graph` | 排版 |
| `--decorate` | 排版 |
| `--all` | 范围 |
| `-p / --patch` | 内容展开 |
| `--stat` | 文件摘要 |
| `--author=<pattern>` | 过滤作者 |

- `-n <num> / -<num>`　只显示最近 `num` 条提交（如 `git log -5`）。
- `--oneline`　每条提交压缩为一行显示（短哈希 + 标题），等价于 `--pretty=oneline --abbrev-commit`。
- `--graph`　在左侧绘制 ASCII 分支拓扑合并图，直观查看分叉与合流结构。
- `--decorate`　标注分支名、标签与 HEAD，自动显示与终端和配置有关。
- `--all`　显示所有分支和标签的历史，而不局限于当前分支。
- `-p / --patch`　附带显示每次提交的具体代码 diff 补丁。
- `--stat`　显示每次提交修改的文件列表及增删行数摘要。
- `--author=<pattern>`　按作者名或邮箱正则过滤（如 `--author="Alice"`）。

| 参数 | 分类 |
| --- | --- |
| `--grep=<pattern>` | 过滤信息 |
| `--since / --until` | 过滤时间 |
| `-S <string>` | 代码考古 (Pickaxe) |
| `-G <regex>` | 正则考古 |
| `-L <start>,<end>:<file>` | 行级演化追踪 |
| `--follow <file>` | 跨重命名追踪 |
| `--merges / --no-merges` | 合并过滤 |
| `--first-parent` | 主干视角 |

- `--grep=<pattern>`　匹配提交说明，默认区分大小写，加 `-i` 忽略大小写。
- `--since / --until`　按时间范围筛选，支持自然语言（如 `--since="2 weeks ago"`、`--until="2026-06-01"`）。别名 `--after` / `--before`。
- `-S <string>`　只查找“增删过某精确字符串（出现次数发生变化）”的提交，用于追查某个函数何时被引入或删除。
- `-G <regex>`　查找 diff 增删行中匹配正则表达式 `regex` 的所有提交。
- `-L <start>,<end>:<file>`　追踪指定文件第 `start` 到 `end` 行（或 `-L :funcName:file` 追踪整个函数）的完整历史演变。
- `--follow <file>`　追踪单个文件历史时，自动穿透文件重命名记录（不加此参数会在改名处中断）。
- `--merges / --no-merges`　仅显示合并提交，或完全过滤掉合并提交只看业务提交。
- `--first-parent`　遇到合并提交时仅沿第一父节点回溯，非常适合在 `main` 上只看每次合入的 PR 记录。

| 参数 | 分类 |
| --- | --- |
| `--pretty=format:"..."` | 自定义格式 |

- `--pretty=format:"..."`　常用占位符　`%H` 完整哈希、`%h` 短哈希、`%an` 作者、`%ar` 相对时间、`%ad` 日期、`%s` 标题、`%d` 引用名。

高阶考古示例

```bash
# 1. 查找哪个提交删除或新增了 "calculateTax" 字符串
git log -S "calculateTax" -p

# 2. 追踪 src/auth.ts 中第 40~85 行的前世今生
git log -L 40,85:src/auth.ts

# 3. 自定义表格化极简日志
git log -10 --date=short --pretty=format:"%h | %ad | %an | %s"
```

预期结果　有匹配时看到补丁、行演变或最多十条格式化记录。路径和行范围必须存在。

### 04-03 找到了提交号还得切回去看文件吗？

命令　`git show / git blame`

`git show 提交:路径` 可以直接读旧版本。`blame` 给的是每一行最后一次关联的修改记录。

看到名字就能断定是谁引入了问题？

格式调整、复制和移动都可能改变归属。再看那次提交的补丁、父版本和测试，才能判断行为是什么时候变的。

在加新提交之前查上一版。

```bash
git show HEAD~1:list.txt  # 只读历史
git blame HEAD -- list.txt   # 固定查看已提交版本
```

预期结果　第一条输出 milk，第二条显示 tea 所在行的提交号、作者和时间。首个提交可能带边界标记。

| 参数 | 指令 |
| --- | --- |
| `<commit>:<path>` | git show |
| `--stat / --name-only` | git show |
| `-s / --no-patch` | git show |
| `-L <start>,<end>` | git blame |
| `-w` | git blame |
| `-M / -C` | git blame |
| `-e / --date=short` | git blame |

- `<commit>:<path>`　直接打印某历史版本中某个文件的完整内容（无需切换分支，例如 `git show main~2:package.json`）。
- `--stat / --name-only`　仅看该提交涉及的文件列表与改动量，不展开冗长 diff。
- `-s / --no-patch`　仅显示提交元信息（作者、日期、说明），隐藏补丁内容。
- `-L <start>,<end>`　仅追溯文件的指定行区间（如 `git blame -L 100,130 app.js`）。
- `-w`　忽略纯空白字符调整（如缩进重构），穿透找到真正写业务代码的人。
- `-M / -C`　`-M` 检测文件内部移动/复制的代码行来源。`-C` 进一步检测从其他文件复制过来的代码行（连续写 `-C -C -C` 搜索全历史）。
- `-e / --date=short`　`-e` 显示作者邮箱而非姓名。`--date=short` 使用紧凑的 `YYYY-MM-DD` 日期格式。

自测　想看分支 feature 相对分叉点新增的内容，用哪一端作终点？

答案　用 `git diff main...feature`。把两个名字对调会改成看 main 一侧。

[返回篇内目录](#篇内目录) · [返回分类](00-README.md)

## 05 分支与合并

把第 3 章留在草稿里的 coffee 交到新分支。先确认没有其他修改，再观察 main 的位置何时改变。

### 05-01 两个人从同一版出发会有两份文件夹吗？

一个工作树一次呈现一份检出结果。两条分支可以先指向同一提交，各自提交之后才分开。

以后怎样把两份工作放回一起？

先认清谁来接收结果。合并时当前分支接收，变基时当前分支上的提交被重新应用。下面用相同的起点比较。

1. 共同起点是 C1。main 再提交 C2、C3，feature 从 C1 做出 F1、F2。两边这时都能追溯到 C1。
2. 若在 main 上做三方合并，新提交 M 的两个父提交是 C3 和 F2。F1、F2 的编号保留。发生冲突时先解决再继续，也可中止。
3. 若改在未共享的 feature 上执行 `git rebase main`，依次把 F1 和 F2 的改动放到 C3 后面，得到新的 F1′、F2′。遇到冲突逐次处理。成功后 feature 指向 F2′，main 仍指向 C3。
4. 旧 F1、F2 不再由这个分支直接保留，其他引用或本地日志仍可能找到它们。两种做法是不同选择。

### 05-02 建了分支，为什么星号还在 main 旁边？

命令　`git branch`

`git branch drinks` 只给当前提交增加一个名字。星号指向当前检出的分支，只有真正切过去才会移动。

怎样确认两个名字还指着同一版？

比较 `git branch -v` 的短编号。删除名字前还要确认有没有独有的提交和别的工作树在用。

当前 main 上只有购物单的未暂存变化，drinks 名字尚未使用。

```bash
git branch drinks    # 创建名字，先不切换
git branch -v
```

预期结果　两个分支的短编号相同，星号仍在 main 行。

| 参数 | 用途 |
| --- | --- |
| `(无参数)` | 列出本地 |
| `-r / --remotes` | 远程追踪 |
| `-a / --all` | 全部分支 |
| `-v / -vv` | 详情视图 |
| `-d / --delete <b>` | 安全删除 |
| `-D` | 强制删除 |
| `-m / -M [<old>] <new>` | 重命名 |
| `-c / -C [<old>] <new>` | 复制分支 |
| `-u / --set-upstream-to=<up>` | 绑定上游 |
| `--merged / --no-merged` | 清理筛选 |
| `--contains <commit>` | 反查归属 |

- `(无参数)`　列出所有本地分支，带 `*` 号的为当前检出分支。
- `-r / --remotes`　列出所有本地缓存的远程跟踪分支（如 `origin/main`）。
- `-a / --all`　同时列出本地分支与远程跟踪分支。
- `-v / -vv`　`-v` 显示各分支最新提交哈希与标题。`-vv` 额外显示上游跟踪分支名及领先/落后数（如 `[origin/main: gone]`）。
- `-d / --delete <b>`　有上游时检查是否已合入上游，否则检查 HEAD。先自行确认目标分支。
- `-D`　等价于 `--delete --force`，强删分支指针。分支自身的日志也会删除，其他日志不一定还能找回。
- `-m / -M [<old>] <new>`　重命名分支（省略 `old` 则重命名当前分支）。大写 `-M` 强制覆盖已存在的同名目标分支。
- `-c / -C [<old>] <new>`　复制分支指针及其配置/reflog 到新分支名。
- `-u / --set-upstream-to=<up>`　设置上游，例如 `git branch -u origin/dev` 让当前分支跟踪已有的 origin/dev。用 `git branch --unset-upstream` 解除。拉取与推送的默认目标要分开判断。
- `--merged / --no-merged`　筛选已合入或未合入指定提交的分支，省略提交时对照 HEAD。另查团队保留要求。
- `--contains <commit>`　查询哪些分支包含了某个指定的 Commit（排查某次修复是否已发版极有用）。

上游指向 dev，推送也一定发到 dev 吗？

假设本地 main 跟踪 origin/dev，只有一个远程 origin，拉取和推送都使用它。未设置单独的推送映射或其他覆盖选项。

1. 不带参数的 `git pull` 默认从 origin 获取，再按整合策略处理 dev 的更新。分叉、冲突或配置都可能使整合停下。
2. 不带参数的 `git push` 还要看推送配置。默认 `push.default=simple` 推回拉取来源时要求同名。这里 main 和 dev 不同，会拒绝。若上游改为 origin/main，名称检查才通过，权限和历史仍需另查。

怎样只查询、不发出任何提交？在符合上面条件的独立副本中执行。花括号里的名字是 Git 自己识别的查询语法。

```bash
git branch -vv  # 找当前分支和上游
git rev-parse --abbrev-ref '@{upstream}'
git rev-parse --abbrev-ref '@{push}'  # 查询推送所对应的本地跟踪引用
```

预期结果　前两行查询能确认 main 跟踪 origin/dev。第三行在此配置下无法确定 simple 的目标，返回非零。若主分支和上游同名且已获取对应引用，后两条可都输出 `origin/main`。换用独立推送远程或配置了 `remote.<名称>.push`，要重新检查实际映射。

### 05-03 那行没交的 coffee 会跟着切过去吗？

命令　`git switch / git checkout`

两个分支起点相同时通常可以带走。若切换会覆盖本地内容，Git 通常会拒绝。先保留草稿，再处理分支差异。

只想到旧版本看一眼呢？

`git switch --detach HEAD~1` 会临时让 HEAD 直接指向提交。若在此写了新提交，离开前用 `git switch -c 保留分支名` 给它留个名字。

确认只改了 list.txt。

```bash
git switch drinks   # 两个分支起点相同
git add -- list.txt
git commit -m "docs: choose coffee"
git switch main     # 回接收分支
cat list.txt
```

预期结果　回到 main 读到 tea。用 `git show drinks:list.txt` 仍能读到 coffee。

| 参数 | 指令 |
| --- | --- |
| `<branch>` | switch / checkout |
| `-c <new> [<start>]` | git switch |
| `-C <name> [<start>]` | git switch |
| `-` | switch / checkout |
| `-d / --detach <commit>` | git switch |
| `--orphan <new>` | git switch |
| `-t / --track <r/b>` | switch / checkout |
| `-m / --merge` | switch / checkout |

- `<branch>`　切换到已存在的本地分支。若本地不存在但唯一匹配某个远程分支，则自动创建并关联跟踪分支。
- `-c <new> [<start>]`　基于当前 `HEAD`（或指定的起点提交/分支）创建并立即切换到新分支。旧版等价 `git checkout -b <new>`。
- `-C <name> [<start>]`　若分支已存在则强制重置其指针位置并切换过去（等价 `checkout -B`）。
- `-`　快速切回上一次所在的分支（类似 shell 的 `cd -`，极高频）。
- `-d / --detach <commit>`　以游离 `HEAD` 方式检出某个历史提交或标签（仅供临时查看或测试）。
- `--orphan <new>`　切换到没有首个提交的独立分支，下一次提交没有父提交。`switch --orphan` 会移走已跟踪文件，先备份。例如用单独目录管理 gh-pages。
- `-t / --track <r/b>`　显式基于远程分支创建同名本地分支并建立上游跟踪关系。
- `-m / --merge`　若工作区存在未提交改动导致切换冲突，尝试以三方合并方式把改动带到目标分支。

### 05-04 为什么合完分支却没多出一次提交？

命令　`git merge`

若 main 仍是 drinks 的祖先，把 main 移到 drinks 的位置就够了。这叫快进。两边各有新提交时通常要比较共同起点和两端，称为三方合并。

两边都改了同一行怎么办？

先读两种改法各自解决的问题，编辑出最终内容并测试。仅删除冲突标记无法证明结果正确。比如 `<<<<<<< HEAD` 到 `=======` 是当前一侧，直到 `>>>>>>> feature` 是要合入的一侧。

从干净的 main 开始，若已有其他修改，先备份并停止练习。

```bash
git merge --ff-only drinks   # 只允许快进
git log -1 --oneline
cat list.txt
```

预期结果　常见提示为 Fast-forward，最新提交说明含 choose coffee，文件也变成 coffee。没有额外合并提交。

语法参考，替换占位符后按需选用

```text
git merge [--ff | --no-ff | --ff-only | --squash] [-m "<msg>"] <branch>
```

| 参数 | 策略说明 |
| --- | --- |
| `--ff` | 快进（默认） |
| `--no-ff` | 禁用快进 |
| `--ff-only` | 仅允许快进 |
| `--squash` | 压缩合并 |
| `--abort` | 中止合并 |
| `--continue` | 继续合并 |
| `-s <strategy>` | 合并引擎 |
| `-X <option>` | 冲突倾向 |
| `--allow-unrelated-histories` | 无关联合入 |

- `--ff`　如果当前分支自创建目标分支后无新提交，则直接将分支指针前移，不生成新的 Merge Commit。
- `--no-ff`　团队推荐　即使满足快进条件，也强制生成一个 Merge Commit，完整保留功能分支的分组边界，方便日后按单个节点整块回滚。
- `--ff-only`　若无法快进（存在分叉），直接报错中止，防止意外产生合并提交。
- `--squash`　将目标分支的所有改动压缩成工作区/暂存区的单次变更，不会自动 commit 也不记录合并父关系，需手动执行 `git commit`。
- `--abort`　尝试恢复合并前状态。合并前已有未提交改动时可能无法完整恢复。
- `--continue`　解决所有冲突并 `git add` 标记后，完成最终的合并提交。
- `-s <strategy>`　指定合并算法　现代默认 `ort`（替代旧 `recursive`）。`ours` 表示忽略对方所有改动仅记录合并拓扑。
- `-X <option>`　传给策略引擎的细粒度选项　`-X ours` 仅在冲突行自动采用当前分支版本。`-X theirs` 仅在冲突行采用对方分支版本。`-X ignore-all-space` 忽略空白冲突。
- `--allow-unrelated-histories`　允许合并两个没有共同祖先的独立仓库历史（例如本地新建仓库与 GitHub 带 README 的初始仓库首次合并）。

1. 执行 `git status`，找出未合并文件。
2. 逐处查看 `<<<<<<<`、`=======` 和 `>>>>>>>` 之间的两份内容，编辑出最终版本并移除标记。
3. 测试后用 `git add -- 已解决的路径` 标记结果，复查 `git diff --cached`。
4. 普通合并用 `git merge --continue` 或 `git commit`。需要放弃时先保存手工编辑，再考虑 `git merge --abort`。

自测　两个分支都前进了，执行 `git merge --ff-only drinks` 会偷偷生成合并提交吗？

答案　不会。发生分叉时它会拒绝，保留原分支位置，留给你决定如何整合。

[返回篇内目录](#篇内目录) · [返回分类](00-README.md)

## 06 远程与同步

没有网络也能模拟协作。用一个空的本地裸仓库扮演共享端，从同一份历史克隆出第二个工作目录。

### 06-01 origin 是大家约定的服务器吗？

命令　`git remote`

它是这份仓库里保存的一个简称，通常由克隆建立。两台电脑上的同名简称可能指向不同地址。

推送前怎么知道数据要去哪儿？

读 `git remote -v` 两行中的 fetch 和 push 地址。下面必须用新建的本地练习仓库，已有同名远程时停下核对。

确保当前位于 git-class 的 main，父目录下没有 class-hub.git 和 class-peer，且 `git remote` 为空。只连接本地练习目录。

```bash
git init --bare -b main ../class-hub.git  # 用不带工作区的仓库做共享端
git remote add origin ../class-hub.git
git remote -v
git push -u origin main   # 首次填入练习历史
git clone ../class-hub.git ../class-peer
```

预期结果　地址中应出现 class-hub.git。推送建立 main 的上游，第二个目录的 list.txt 也包含 coffee。

| 子命令 / 参数 | 用途 |
| --- | --- |
| `-v / --verbose` | 查看地址 |
| `add <name> <url>` | 添加远程 |
| `set-url <name> <url>` | 修改地址 |
| `rename <old> <new>` | 重命名 |
| `remove / rm <name>` | 移除关联 |
| `show <name>` | 详情诊断 |
| `prune <name>` | 清理陈旧引用 |

- `-v / --verbose`　列出所有远程仓库别名及其对应的 fetch 和 push URL。
- `add <name> <url>`　新增一个远程仓库引用（如 `git remote add upstream git@...`）。
- `set-url <name> <url>`　更换远程地址（如从 HTTPS 切换为 SSH，或仓库迁移域名）。加 `--push` 可单独设置推送地址。
- `rename <old> <new>`　重命名远程别名并同步更新本地对应的远程跟踪分支前缀。
- `remove / rm <name>`　移除远程仓库配置及其本地远程跟踪分支。
- `show <name>`　联网查询远程 HEAD 分支、各远程分支状态以及本地分支的拉取/推送映射关系。
- `prune <name>`　删除服务端已不存在但本地仍残留的 `origin/*` 跟踪引用（加 `--dry-run` 可先预览）。

### 06-02 同事交了新版本我能先看看吗？

命令　`git fetch`

`fetch` 下载对象，按映射更新本地的远程跟踪引用。普通配置下，正在编辑的文件和本地 main 不会因此自动前进。

看到 origin/main 更新了，怎么知道多了哪些提交？

从自己这端画一条界线，用 `HEAD..origin/main` 看对方有、自己还没有的提交。

用另一个目录模拟同事交一次新版本。以下操作只允许在刚创建的练习副本中做。

```bash
printf 'water\n' >> ../class-peer/list.txt   # 同事加一行
git -C ../class-peer add -- list.txt
git -C ../class-peer -c user.name=Peer -c user.email=peer@example.invalid commit -m "docs: add water"
git -C ../class-peer push origin main
git fetch origin    # 回到当前仓库视角，只获取
git log --oneline HEAD..origin/main
cat list.txt
```

预期结果　日志多一条 add water，但当前文件仍只有 coffee。获取后的差异保存在提交与跟踪引用里。

| 参数 | 说明 |
| --- | --- |
| `--all` | 全部远程 |
| `-p / --prune` | 同步清理 |
| `-t / --tags` | 拉取标签 |
| `--unshallow` | 转为完整克隆 |
| `--dry-run` | 预演 |

- `--all`　获取各远程更新，跳过配置为不参加全部获取的远程。
- `-p / --prune`　拉取前自动清理远程已删除的分支在本地的残留引用（推荐设为全局默认　`fetch.prune true`）。
- `-t / --tags`　一并下载远程仓库中的所有标签（默认仅下载可达提交上的标签）。
- `--unshallow`　将此前通过 `--depth` 浅克隆的仓库补全为完整历史仓库。
- `--dry-run`　报告将更新的引用，不据此保证没有任何网络或对象传输。

### 06-03 我决定接收这版时还要再 fetch 一次吗？

命令　`git pull`

刚取过可以直接合并 `origin/main`。`pull` 则把获取和整合放到一次操作里。先读状态并保存本地工作，再选策略。

怕不小心多出一条合并记录呢？

用 `--ff-only` 限制这一次。若它拒绝，比较双方历史，按团队约定决定合并还是重放自己的本地提交。

沿用上一步分支，没有另加本地提交。

```bash
git pull --ff-only origin main  # 把刚才看到的版本接进来
cat list.txt
```

预期结果如下。

```text
coffee
water
```

| 参数 | 说明 |
| --- | --- |
| `-r / --rebase` | 变基整合 |
| `--no-rebase` | 合并整合 |
| `--ff-only` | 仅快进 |
| `--autostash` | 自动暂储 |
| `-p / --prune` | 同步清理 |
| `--allow-unrelated-histories` | 无关联拉取 |

- `-r / --rebase`　拉取后使用 `rebase` 而非 `merge`，将本地未推送的提交平移到远程最新提交之上，避免无意义的 `Merge branch 'main' of ...` 节点。
- `--no-rebase`　强制使用传统的 `fetch + merge` 模式。
- `--ff-only`　仅当本地没有分叉时才快进更新，若有分叉则中止并由你决定 merge 或 rebase。
- `--autostash`　配合 `--rebase` 使用　工作区有未提交改动时自动 `stash`，拉取变基完成后再自动恢复改动。
- `-p / --prune`　透传给底层 `fetch`，顺带清理已删除的远程分支引用。
- `--allow-unrelated-histories`　首次与非空远程仓库同步时允许合并无共同祖先的历史。

### 06-04 为什么我能下载却推不上去？

命令　`git push`

读取权限不等于写入权限。也可能远端已经前进，服务器拒绝丢掉对方的提交。先查目标、权限与两边差异。

带了 lease 就可以放心覆盖了吗？

仍然会改写历史。隐式期望值可能被后台 fetch 更新。只有团队授权的个人分支才考虑指定已审阅的远端旧提交号，公共分支优先追加修正。

仍只对本地练习远程做预演。真实远程必须先确认权限、目标分支与待发内容。

```bash
git push --dry-run origin main  # 预演，不更新接收端
```

预期结果　同步后通常显示 Everything up-to-date。若出现意外分支或地址，停止并检查配置。

语法参考，替换占位符后按需选用

```text
git push [-u] [--force-with-lease] [<remote> [<local-ref>[:<remote-ref>]]]
```

| 参数 | 安全等级 |
| --- | --- |
| `-u / --set-upstream` | 常用 |
| `--force-with-lease` | 有条件改写 |
| `--force-if-includes` | 附加检查 |
| `-f / --force` | 极高危险 |
| `-d / --delete <b>` | 删除远程 |
| `--tags` | 推送全部本地标签 |
| `--follow-tags` | 推送关联标签 |
| `-n / --dry-run` | 预演 |
| `--no-verify` | 跳过钩子 |

- `-u / --set-upstream`　例如在 feat/login 上执行 `git push -u origin feat/login`，成功推送或已同步时可建立上游。以后能否省略参数，仍取决于远程、上游名称和推送配置，见第 5 章。
- `--force-with-lease`　只在远端旧值符合期望时允许改写。后台获取会改变隐式期望值。优先显式指定 `--force-with-lease=refs/heads/topic:已核实旧号`。
- `--force-if-includes`　与使用隐式期望值的 lease 合用，额外检查跟踪引用更新是否已纳入本地工作。显式指定期望号时无此附加作用。
- `-f / --force`　可能覆盖他人的提交，服务端规则仍可拒绝。在共享分支上避免使用。
- `-d / --delete <b>`　删除远程仓库上的指定分支或标签（例如 `git push origin --delete old-feat`）。
- `--tags`　请求推送所有本地标签。只推一个分支时，通常不会连带推送标签，也要核对 followTags 配置。
- `--follow-tags`　额外推送远端缺少且指向本次所推引用可达提交的附注标签，不附带轻量标签。
- `-n / --dry-run`　预演要更新的引用，不实际更新远程引用。权限、钩子和并发变化仍可能影响正式操作。
- `--no-verify`　跳过本地 `pre-push` 钩子检查。

自测　上次 fetch 后同事又推了一次，本地的 origin/main 会自己变化吗？

答案　它只记录本地最后获知的位置。再获取一次才能比较，编辑器也可能在后台帮你获取。

[返回篇内目录](#篇内目录) · [返回分类](00-README.md)

## 07 撤销与恢复

先停止继续改动，另存工作文件和未跟踪文件，记录当前提交号。分支备份只能保护已有提交，无法保存尚未记录的编辑。

### 07-01 我说的撤销到底想撤哪一层？

想把一份文件换回去，先找来源和目的地。想挪动分支，先问别人是否已经依赖这段历史。

如果只想把文件从待交清单撤下？

看下面的文件恢复。已经公布给团队的错误通常用一条新的反向提交修正。

| 指令 | 作用对象 | 是否改写提交历史 | 能否用于已推送的公共分支 | 核心用途 |
| --- | --- | --- | --- | --- |
| `git restore` | 工作区 / 暂存区文件 | 否 | 不涉及历史 | 丢弃本地文件修改，或将文件移出暂存区 |
| `git reset` | 分支指针 + 可选两区 | 是（回退指针） | 禁止（仅限本地未推提交） | 撤回最近几次本地提交，重新整理代码 |
| `git revert` | 生成新的反向 Commit | 否（向前追加） | 推荐，需验证 | 在已有历史后追加反向改动，先做冲突检查和回归测试。 |

### 07-02 撤出暂存会把我刚写的字删掉吗？

命令　`git restore`

`--staged` 只更新索引。省掉它时默认目标反而是工作区，可能覆盖还没保存到 Git 的内容。

能预览将丢什么吗？

先看 `git diff -- list.txt` 和 `git diff --cached -- list.txt`。需要保留的版本先另存，不要连跑下面的互斥示例。

确保 main 上的清单干净，只为本练习加一行。

```bash
printf 'juice\n' >> list.txt
git add -- list.txt
git restore --staged -- list.txt  # 只撤出暂存
git status --short
```

预期输出。juice 仍在磁盘，下面的还原示例会覆盖文件，备份后按需选一条。

```text
 M list.txt
```

| 参数 | 目标区域 |
| --- | --- |
| `(默认 / -W / --worktree)` | 工作区 |
| `-S / --staged` | 暂存区 |
| `-s / --source=<tree>` | 指定来源 |
| `-p / --patch` | 交互按块 |

- `(默认 / -W / --worktree)`　用暂存区覆盖工作区文件，永久丢弃该文件未暂存的本地编辑（因为从未进入 Git 对象库，无法用 reflog 找回）。
- `-S / --staged`　用 `HEAD` 覆盖暂存区（常用来撤销暂存），完整保留工作区的修改内容。
- `-s / --source=<tree>`　指定从某个历史提交、分支或标签恢复文件（例如 `git restore --source=HEAD~2 src/app.js`）。
- `-p / --patch`　逐块选择要丢弃或取消暂存的代码改动，不必整文件还原。

互相独立的操作，覆盖工作区前先另存文件

```bash
git restore app.js                     # 丢弃工作区 app.js 的未暂存改动
git restore --staged app.js            # 把 app.js 撤出暂存区，改动留在工作区
git restore -SW app.js                 # 同时重置暂存区和工作区到 HEAD 状态
git restore --source=v1.0 config.yml   # 从 v1.0 标签提取旧版 config.yml 到工作区
```

预期结果　只选一行。按顺序分别表示还原工作区、撤出暂存、两处一起还原、取出标签版本。

### 07-03 刚提交太早还能把内容留在待交清单吗？

命令　`git reset`

在未共享的普通分支上，先给当前提交建备份分支。`--soft` 只挪分支，索引不变。若开始时干净，原提交的改动就显示为已暂存。

我看到 reset 后面还有文件名，也是挪分支？

带路径的形式只重置所选索引项。`git reset HEAD -- list.txt` 不移动 HEAD。下面的模式比较说的是按提交重置。

以下操作只在独立练习分支做。先确认当前只有刚才新增的一行，且两个新分支名未占用。

```bash
git switch -c undo-lab
git add -- list.txt
git commit -m "docs: try juice"
git branch save-juice  # 给新提交留个名字
git reset --soft HEAD~1    # 只移动未共享的练习分支
git status --short
```

预期输出。M 在左列，save-juice 仍指向拥有 juice 的提交。

```text
M  list.txt
```

下面的硬重置会覆盖文件和索引，未备份时不要试。

语法参考，替换占位符后按需选用

```text
git reset [--soft | --mixed | --hard | --keep] [<commit>]
```

| 参数 | 影响区域（HEAD / 暂存区 / 工作区） |
| --- | --- |
| `--soft` | 只移动指针 |
| `--mixed` | 移动指针，重置索引 |
| `--hard` | 指针、索引、工作区 |
| `--keep` | 安全回退 |
| `--merge` | 中止残留 |

- `--soft`　仅移动当前提交指针，索引和工作区不变。适合把最近 3 次零碎提交撤回后重新合并成 1 次提交（`git reset --soft HEAD~3`）。
- `--mixed`　默认。移动分支并把索引重置到目标快照，保留工作区，便于重新挑选。
- `--hard`　覆盖索引和受跟踪文件，还可能覆盖妨碍检出的未跟踪路径。原提交可尝试从日志找，未提交编辑可能丢失。
- `--keep`　类似 `--hard`，但如果某个文件同时存在未提交本地改动且在回退区间内被修改，会拒绝覆盖以保护你的工作区改动。
- `--merge`　重置暂存区并更新工作区中目标提交与 HEAD 不同的文件，保留未暂存的独立改动。

### 07-04 上线后发现错字，为什么不删掉那次提交？

命令　`git revert`

别人可能已从它出发。`revert` 把相反的改动追加到历史，原提交和修正原因都能查到。

后来有人也改了同一行呢？

可能冲突。按现有需求合成最终结果并测试，再继续。撤销合并还要选对要保留的父线，并考虑将来再次合并的行为。

接上一步，先把暂存的练习改动形成提交。

```bash
git commit -m "docs: add juice"
git revert --no-edit HEAD    # 追加反向提交
git log -2 --oneline
```

预期结果　两条分别是撤销记录和原记录，文件恢复 coffee 与 water。额外的批量示例仅针对无合并的线性历史。

| 参数 | 说明 |
| --- | --- |
| `<commit>` | 单次/区间 |
| `-n / --no-commit` | 仅应用补丁 |
| `-m <parent-num>` | 回滚合并提交 |
| `--no-edit` | 默认说明 |
| `--abort / --continue / --skip` | 冲突控制 |

- `<commit>`　可传入单个哈希，或区间 `A..B`（按逆序依次生成多个反向提交，不含 A 含 B）。
- `-n / --no-commit`　将反向改动应用到暂存区和工作区但不立即提交。回滚多个连续提交并希望合并为 1 条 revert 提交时必用。
- `-m <parent-num>`　关键参数　Merge Commit 有两个父节点，Git 不知道应保留哪一条主线。通常传 `-m 1`（保留当时被合入的主分支，撤销合进来的特性分支改动）。
- `--no-edit`　跳过编辑器，直接使用默认生成的 `Revert "..."` 提交信息。
- `--abort / --continue / --skip`　遇到反向补丁冲突时用于放弃、继续或跳过当前提交。

回滚合并提交与批量回滚示例

```bash
# 1. 回滚一次错误的 Merge Commit（1 代表主干第一父节点）
git revert -m 1 a1b2c3d

# 2. 将连续 3 个错误提交合并为 1 次反向提交
git revert --no-commit HEAD~3..HEAD
git commit -m "revert: rollback unstable payment changes"
```

预期结果　第一例增加一个撤销合并的提交。第二例待人工核对并提交后只增加一个撤销提交。

### 07-05 删掉的草稿都能从 reflog 找回来吗？

命令　`git clean / git reflog`

引用日志记录的是本地引用移动。没有进过 Git 的新文件不会因删除而自动备份。`clean` 前要做同范围的干跑预览并另存文件。

误删的分支曾经提交过呢？

优先在其他分支、HEAD 日志和其他副本里找编号。先建救援分支，再决定是否要移动原分支。不要在救援途中做垃圾回收。

继续用练习仓库。先预览，随后只读历史。

```bash
git clean -nd    # 检查会被移除的未跟踪文件和目录
git reflog -5    # 看最近几次 HEAD 移动
```

预期结果　若没有额外文件，第一条没有输出。第二条含提交、撤销或重置等本机记录，编号和时间会变。

| 参数 | 指令 |
| --- | --- |
| `-n / --dry-run` | git clean |
| `-f / --force` | git clean |
| `-d` | git clean |
| `-x / -X` | git clean |
| `-i / --interactive` | git clean |
| `show [ref]` | git reflog |
| `--relative-date` | git reflog |

- `-n / --dry-run`　规则　每次运行 clean 前必须先加 -n 预览，列出将被删除的文件而不执行物理删除。
- `-f / --force`　确认执行删除（Git 默认开启 `clean.requireForce` 保护，不加 `-f` 会拒绝执行）。
- `-d`　连同未追踪的空目录与非空目录一并删除（常用组合　`git clean -fd`）。
- `-x / -X`　`-x` 连 node_modules、.env 等忽略项也删。`-X` 只删忽略项，其中也可能有配置和密钥，分别先用 `-ndx` 或 `-ndX` 预览并备份。
- `-i / --interactive`　进入交互式菜单，逐项筛选确认需要清理的文件。
- `show [ref]`　查本机引用的移动历史，如 `HEAD@{2}`。`HEAD@{n}` 中 n 从 0 起。常规记录默认过期阈值 90 天，不可达记录通常 30 天，可配置。可用性还取决于是否保留日志。
- `--relative-date`　以相对时间显示操作时刻（如 `HEAD@{12 minutes ago}`），快速定位误操作前一刻。

利用 reflog 挽救误 reset --hard 或误删分支

```bash
# 1. 查看本地指针历史，找到误操作前的哈希（例如 9f8e7d6 或 HEAD@{2}）
git reflog --relative-date

# 2. 优先从核实过的哈希建救援分支。硬重置是有覆盖风险的另一选择
# git reset --hard 9f8e7d6
git switch -c rescued-branch 9f8e7d6
```

预期结果　找到有效提交号后，救援分支指向它。工作未保存时先只用 `git branch rescued-branch 9f8e7d6` 保留引用。

自测　一个新文件从未 add 就被 clean 删除，首选查哪里？

答案　查编辑器本地历史、回收备份或文件系统快照。reflog 没有保存它的内容。

[返回篇内目录](#篇内目录) · [返回分类](00-README.md)

## 08 整理历史和临时工作

这四种操作解决四件不同的事。整理自己的提交、取一个修复、临时保存草稿、给版本起名。开始前记录原始提交并核实分享范围。

### 08-01 两次修改能合成一条清楚的记录吗？

命令　`git rebase`

只在自己尚未共享的分支试。交互式变基把要重放的提交按顺序列出来，保留第一条，把下一条标成 `squash` 可一起整理说明。

内容没变为什么提交号变了？

父提交和提交说明也是提交的一部分。重放后核对差异和测试结果，别只看标题。

先有 `save-juice` 和 `undo-lab`，工作区干净。创建私有副本，原始引用作为备份。

```bash
git switch -c replay-lab save-juice
git rebase main    # 这个例子本来就基于 main
git log -1 --oneline
```

预期结果　正常提示已经是最新基底，仍是 try juice。要观察真正的重放，可对照第 5 章双方都前进的情形。

语法参考，替换占位符后按需选用

```text
git rebase [-i] [--autosquash] [--autostash] <upstream>
git rebase --onto <newbase> <oldbase> <branch>
```

| 参数 | 说明 |
| --- | --- |
| `-i / --interactive` | 交互式变基 |
| `--onto <new> <old> <b>` | 精准移植片段 |
| `--autosquash` | 自动整理 |
| `--autostash` | 自动暂储 |
| `-r / --rebase-merges` | 保留内部合并 |
| `--continue` | 继续重放 |
| `--skip` | 跳过当前提交 |
| `--abort` | 取消 |

- `-i / --interactive`　打开编辑器列出待重放的提交清单，可逐条指定动作并拖拽调整提交顺序（例如 `git rebase -i HEAD~5` 整理最近 5 次提交）。
- `--onto <new> <old> <b>`　高阶利器　将分支 `b` 上“自 `old` 之后”的提交切片摘出来，直接嫁接到 `new` 之上（常用于误基于错分支开新分支后的剥离迁移）。
- `--autosquash`　配合 `git commit --fixup=<hash>` 使用，在 `-i` 模式下自动把补丁提交移动到目标提交下方并标为 `fixup`。
- `--autostash`　工作区不干净时自动暂储并在变基结束后自动恢复。
- `-r / --rebase-merges`　重放期间保留分支内部的 Merge Commit 结构，而不是全部拍平。
- `--continue`　解决当前重放提交的冲突并 `git add` 后继续下一条。
- `--skip`　丢弃当前产生冲突的这条提交，继续重放后续提交。
- `--abort`　完全中止变基并还原分支指针与工作区到变基前状态。

交互式变基（rebase -i）核心动作指令

| 动作指令 | 简写 |
| --- | --- |
| `pick` | p |
| `reword` | r |
| `edit` | e |
| `squash` | s |
| `fixup` | f |
| `drop` | d |
| `exec <cmd>` | x |

- `pick`　原样保留该提交及其提交说明。
- `reword`　保留代码改动，但暂停弹出编辑器修改提交说明。
- `edit`　重放完该提交后暂停，允许你修改文件、`commit --amend` 或拆分成多次提交后再 `rebase --continue`。
- `squash`　将该提交的改动合并到上方前一条提交中，并弹出编辑器合并编辑两者的提交说明。
- `fixup`　将该提交合并到上方前一条提交中，并直接丢弃当前这条提交说明（最常用于吸收“fix typo”类小补丁）。
- `drop`　删除这条提交（直接删除该行亦可）。
- `exec <cmd>`　在某条提交重放完成后自动执行一条 Shell 命令（如 `x npm test`），逐提交验证测试是否通过。

注意　不要对已经推送到公共主干（如 `main` / `develop`）且他人可能基于其工作的提交执行 `rebase`。变基仅限用于整理你自己的本地或个人 Feature 分支。

### 08-02 发布分支只缺一个修复也要合入整个开发分支吗？

命令　`git cherry-pick`

找到那次修复，先看差异和依赖，再在接收分支 `cherry-pick`。这样会尝试把这次改动应用到当前版本。

我想先检查再提交呢？

用 `-n`，审阅暂存差异并跑测试。单个补丁也可能依赖此前的接口，应用成功只说明文本能合上。

新建接收分支，不在共享分支上练习。

```bash
git switch -c backport-lab main
git cherry-pick -x save-juice  # 移入添加 juice 的那次改动
git log -1 --format=%B
```

预期结果　输出含 try juice 与来源提交号。若冲突则先看状态，处理后继续或中止，不能假定已成功。

| 参数 | 说明 |
| --- | --- |
| `<c1> <c2>` | 多点摘取 |
| `<A>..<B> / <A>^..<B>` | 区间摘取 |
| `-n / --no-commit` | 仅应用改动 |
| `-x` | 记录来源哈希 |
| `-e / --edit` | 编辑提交信息 |
| `-m <parent>` | 摘取合并提交 |
| `--continue / --skip / --abort` | 冲突控制 |

- `<c1> <c2>`　按列出顺序依次摘取多个离散提交。
- `<A>..<B> / <A>^..<B>`　`A..B` 摘取 (A, B] 左开右闭区间。加上 `^` 即 `A^..B` 表示 [A, B] 包含起点 A。
- `-n / --no-commit`　只把目标提交的变更应用到工作区和暂存区，不自动生成新提交（适合把多条摘取合并成一次提交）。
- `-x`　在自动生成的提交信息末尾追加 `(cherry picked from commit <hash>)`，跨发布分支修 Bug（Backport）时强烈推荐保留溯源线索。
- `-e / --edit`　提交前弹出编辑器允许修改复制过来的提交信息。
- `-m <parent>`　若目标是一个 Merge Commit，需指定以第几个父节点为基准计算差异（通常 `-m 1`）。
- `--continue / --skip / --abort`　发生冲突时的标准流程控制参数。

### 08-03 半成品还没写完，怎么空出工作区？

命令　`git stash`

单人练习可以用 `stash push -u` 连同未跟踪文件一起收好。忽略的文件仍留下。要长期保留时，用专门的分支记录更清楚。

两份工作树都在用，最新一条一定是我的吗？

同一仓库共享 stash。先识别自己的条目并记下对象号，用 `apply` 恢复后核对内容。共享环境优先用自己的临时分支和 WIP 提交。

下面只在单人练习仓库内做。先确认工作区干净，`draft.txt` 尚不存在且未被忽略。先在仓库外备份重要文件，尤其是忽略项。

```bash
printf 'soda\n' >> list.txt
printf 'draft\n' > draft.txt    # 新文件，故意不 add
git stash push -u -m "wip: soda"
git stash list
```

预期结果　列表中新增 wip: soda，工作区恢复干净。若没有新条目或消息不符，立即停止，不要取其他人的栈顶。核实后再查询。

```bash
git rev-parse 'stash@{0}'        # 记下这条记录的完整对象号
git stash show -p -u 'stash@{0}' # 同时检查跟踪改动与收进来的新文件
```

预期结果　补丁里既有 list.txt 新增的 soda，也有 draft.txt 的 draft。只用 `-p` 时，默认可能看不到未跟踪文件。被忽略的文件从一开始就没被这次 `push -u` 收进去。

确认分支、对象号和待恢复路径，没有同名新文件挡住时，用 `git stash apply 已核实的对象号`。预期两项都恢复，原条目保留。若有冲突先停止、核对已写入的文件和备份，不要重复应用或删除记录。

| 子命令 / 参数 | 说明 |
| --- | --- |
| `push -m "<msg>"` | 带备注暂储 |
| `-u / --include-untracked` | 含新建文件 |
| `-a / --all` | 含忽略文件 |
| `-k / --keep-index` | 保留已暂存 |
| `-p / --patch` | 交互按块暂储 |
| `list` | 列出栈清单 |
| `show [-p] [-u] [stash@{n}]` | 检查补丁及新文件 |
| `apply [stash@{n}]` | 恢复且保留条目 |
| `pop [stash@{n}]` | 恢复并弹出 |
| `--index` | 还原暂存状态 |
| `branch <new> [stash@{n}]` | 从暂储开新分支 |
| `drop / clear` | 删除与清空 |

- `push -m "<msg>"`　将当前已追踪文件的未提交改动存入栈顶，并附上易读备注（也可追加路径 `-- src/` 仅暂储特定文件）。
- `-u / --include-untracked`　默认 `stash` 不会保存未追踪的新建文件。加 `-u` 一并暂储新建文件，仍会排除忽略文件。
- `-a / --all`　连同未追踪文件以及 `.gitignore` 忽略的文件一并暂储并从工作区移除（慎用）。
- `-k / --keep-index`　让已暂存部分留在索引和工作区供测试，暂储记录本身仍可包含已暂存的改动。
- `-p / --patch`　逐块挑选把哪些改动放进 stash，其余留在工作区。
- `list`　查看当前保留的暂储条目（索引格式　`stash@{0}` 为最新）。
- `show [-p] [-u] [stash@{n}]`　默认看统计。`-p` 展开补丁，另加 `-u` 可以明确要求显示记录中保存的未跟踪文件。
- `apply [stash@{n}]`　将暂储改动应用回工作区，但不从 stash 列表删除（适合应用到多个分支）。
- `pop [stash@{n}]`　应用改动并从栈中删除该条目（如果应用时产生冲突，Git 会保留该条目防止数据丢失）。
- `--index`　搭配 `apply` 或 `pop` 使用，不仅恢复文件内容，还把原本已 `add` 的部分重新放回暂存区。
- `branch <new> [stash@{n}]`　从原基底建分支并应用暂储，降低冲突机会。指定的是暂储引用且应用成功时会移除该条目。
- `drop / clear`　前者删除指定条目，后者清空全部暂储。各工作树共用列表，序号会变化。核查或恢复都不需要删除，本练习保留记录。

### 08-04 名字都指向提交，为什么还要标签？

命令　`git tag`

分支随着工作前进，版本标签如 `v1.2.0` 通常固定在发布点。附注标签另存说明、打标人和时间，轻量标签更像一个简单名字。

现在就能在远端看见吗？

本地创建不会自动发布。先用 `git show` 看清目标，确需发布且有权限时才推送指定标签。

在已有提交上标记练习版本，确保标签名未使用。

```bash
git tag -a class-v1 -m "first exercise" HEAD   # 只标记已经提交的内容
git show --no-patch class-v1
```

预期结果　显示标签名、打标信息、说明和目标提交。尚未提交的 soda 不属于标签。

| 参数 | 说明 |
| --- | --- |
| `<tagname> [<commit>]` | 轻量标签 |
| `-a <tag> -m "<msg>"` | 附注标签（推荐） |
| `-s <tag>` | 签名标签 |
| `-l "<pattern>"` | 按通配符筛选 |
| `-d <tag>` | 删除本地标签 |
| `-f / --force` | 覆盖重打 |

- `<tagname> [<commit>]`　创建一个仅指向提交哈希的简单指针（不含打标者、日期与说明）。传 `commit` 可给历史提交补打标签。
- `-a <tag> -m "<msg>"`　在对象库生成完整 Tag 对象，包含打标人、时间戳、版本说明，支持签名验证，正式发布版本必用。
- `-s <tag>`　使用 GPG 密钥对附注标签签名。配合 `git tag -v <tag>` 验证签名真伪。
- `-l "<pattern>"`　按模式列出标签（如 `git tag -l "v2.*"`）。加 `--sort=-v:refname` 按语义化版本号倒序排列。
- `-d <tag>`　删除本地标签（删除远程需再执行 `git push origin --delete <tag>`）。
- `-f / --force`　强制将已有标签重新指向当前提交（已发布的公开版本慎改）。

自测　需要把一个补丁带回维护分支，又保留它来自哪里，可考虑什么？

答案　先检查依赖，再在维护分支用 `git cherry-pick -x 提交号`，核对生成的提交说明和测试。

[返回篇内目录](#篇内目录) · [返回分类](00-README.md)

## 09 定位回归与维护仓库

下面的工具可以分开学。定位回归时先写清什么叫“好”和“坏”，维护仓库时先确认还有谁在使用它。

### 09-01 一百个版本都可能出错要逐个试吗？

命令　`git bisect`

先找到一个确定正常和一个确定异常的提交。理想情况下用约 `log₂(N)` 次测试区分 N 个候选，复杂度为 `O(log N)`。每次测试中间版本，若通过就把正常边界推到这里，若失败就收回异常边界。

中间这版根本编译不了怎么办？

标为 `skip`。直到找到首次失败或只剩无法区分的候选。若故障时好时坏，先把复现条件固定再开始。

独立案例，需要正常标签 v2.1.0、已复现故障的 HEAD 和可信的测试脚本。先确认工作区干净且允许切换历史版本。

```bash
git bisect start HEAD v2.1.0  # 两端分别坏、好
git bisect log                # 检查边界，尚未分类的版本要运行测试
git bisect reset              # 此处只演示退出，完整自动版见后面
```

预期结果　有中间版本时 Git 会检出候选。结束后回到原始位置。正常记为 good，异常记为 bad，无法判断的版本记为 skip。

| 子命令 / 参数 | 说明 |
| --- | --- |
| `start [<bad> [<good>]]` | 启动二分 |
| `bad [<rev>]` | 标记坏版本 |
| `good [<rev>]` | 标记好版本 |
| `skip` | 跳过不可测提交 |
| `run <cmd> [args...]` | 脚本定位 |
| `reset [<commit>]` | 结束并还原 |

- `start [<bad> [<good>]]`　初始化二分会话，可直接传入已知坏版本与好版本（如 `git bisect start HEAD v1.0.0`）。
- `bad [<rev>]`　告诉 Git 当前检出版本（或指定版本）存在该 Bug。
- `good [<rev>]`　告诉 Git 该版本正常无 Bug。确定区间后 Git 自动检出中点提交供你测试。
- `skip`　如果中点提交编译失败无法测试，跳过它由 Git 自动挑选邻近提交。
- `run <cmd> [args...]`　退出码 0 表示 good，1 至 127 中除 125 外表示 bad，125 跳过，更高的异常退出码会中止。先排除脚本自身故障。
- `reset [<commit>]`　务必执行　退出二分状态并切回开始 `bisect` 前的原始分支。

自动二分的完整示例

```bash
git bisect start HEAD v2.1.0
git bisect run npm test -- auth.spec.ts
# Git 将自动测试约 log2(N) 次并打印 "xxxx is the first bad commit"
git bisect reset
```

预期结果　脚本能稳定分类时会报告 first bad commit。跳过版本可能只得到候选集。退出后检查 `git status`。

### 09-02 想同时打开两个分支必须重新克隆吗？

命令　`git worktree`

例如在 `../repo-hotfix` 并行修复。`worktree` 给另一个分支准备单独目录，通常共享对象、引用和 stash，各自保留 HEAD、索引和磁盘文件。

能直接用文件管理器删掉目录吗？

先确认里面没有需要的草稿和构建输入。用 `worktree remove` 正常注销，遗留记录先预览再清理。

在练习仓库确认路径与分支名空闲。

```bash
git worktree add -b class-review ../class-review main  # 另开一份文件
git worktree list
```

预期结果　列表会多出 class-review 行，原工作树仍在。结束前核对新目录没有待保留内容，再用 `git worktree remove ../class-review` 注销。

| 子命令 / 参数 | 说明 |
| --- | --- |
| `add <path> [<branch>]` | 创建工作树 |
| `add -b <new> <path> [<base>]` | 新建分支并挂载 |
| `add --detach <path> <rev>` | 游离挂载 |
| `list [--porcelain]` | 列出工作树 |
| `remove [-f] <path>` | 移除工作树 |
| `prune` | 清理孤立元数据 |
| `lock / unlock <path>` | 锁定防清理 |

- `add <path> [<branch>]`　新建关联工作树。默认拒绝在两处同时检出同一分支。
- `add -b <new> <path> [<base>]`　基于 `base` 创建新分支并直接在新目录展开工作树。
- `add --detach <path> <rev>`　以游离头指针在临时目录检出某历史版本做性能对比或构建。
- `list [--porcelain]`　查看当前仓库关联的所有工作树路径、哈希与所在分支。
- `remove [-f] <path>`　移除工作树及注册。先备份其中的改动与忽略文件，强制选项可能造成数据丢失。
- `prune`　如果你手动用系统命令删除了工作树文件夹，执行此命令清理 `.git/worktrees` 中的失效记录。
- `lock / unlock <path>`　防止存放于移动硬盘或网络盘的工作树被 `prune` 误清理。

### 09-03 为什么主仓库有个目录进去却是空的？

命令　`git submodule`

主仓库用特殊条目记录另一个仓库的提交号，`.gitmodules` 保存路径和地址等配置。刚克隆时内容可能尚未检出。

更新依赖后只交主仓库可以吗？

先确保子仓库的目标提交在协作者能访问的位置，再提交主仓库的指针变化。否则别人会拿到不存在或无法访问的版本。

先用一个已初始化的练习副本。假设主仓库的索引记下 lib 的提交 A，lib 目录里实际检出的是 B。两个字母都代表随仓库而变的完整提交号。

```bash
git submodule status --recursive           # 子目录当前检出的版本
git submodule status --cached --recursive  # 父仓库索引要求的版本
git ls-files --stage -- lib               # 160000 是子模块条目
```

预期结果　第一条显示 `+B`，加号表示与父索引不符。第二条看提交号部分，应为 A，有些版本仍会带加号。第三条的模式为 `160000`，对象号也为 A。没有子模块时这些查询可以为空。

| 子命令 / 参数 | 说明 |
| --- | --- |
| `add [-b <branch>] <url> [<path>]` | 引入子模块 |
| `update --init --recursive` | 拉取初始化 |
| `update --remote [--merge\|--rebase]` | 升级到最新 |
| `status [--cached] [--recursive]` | 实际检出或索引版本 |
| `foreach <cmd>` | 批量执行 |
| `sync [--recursive]` | 同步 URL |
| `deinit -- <path>` | 本机取消注册 |

- `add [-b <branch>] <url> [<path>]`　克隆外部仓库到指定路径并写入 `.gitmodules`。`-b` 指定追踪子模块的某个分支。
- `update --init --recursive`　初始化并递归更新，默认检出父索引记录的提交。先核对地址、更新策略、权限和本地文件。
- `update --remote [--merge|--rebase]`　改用所配置远程跟踪分支的版本，合并或变基前先保留本地工作。不会自动提交父仓库的指针。
- `status [--cached] [--recursive]`　前缀 `-` 表示未初始化，`+` 表示检出与父索引不一致，`U` 表示冲突。`--cached` 用于查父索引。
- `foreach <cmd>`　在已检出的子模块中逐一执行命令，例如 `git submodule foreach git status -s`。
- `sync [--recursive]`　将已注册子模块在 `.gitmodules` 中的地址同步到本机配置。
- `deinit -- <path>`　只在本机取消注册并移走子模块工作目录。不要加 `-f` 强行清掉本地改动。

#### 暂时不用 lib，要让整个项目都删掉它吗？

先把 lib 及其嵌套仓库里要保留的内容备份到仓库外，包括未跟踪和被忽略的文件。保留未发布提交的独立副本，确认能恢复。以下操作只在独立练习副本中做。

```bash
git status --short --ignore-submodules=none  # 主仓库是否还在报告 +B 对应的变化
git -C lib status --short --ignored --untracked-files=all
git -C lib branch -avv  # 核实有无只在本机的提交
```

预期结果　前两条应无输出，子模块检出应与父索引相符。若仍为 `+B`、有修改、出现 `??` 或 `!!`、有未保护的提交或命令失败，立即停下。对嵌套仓库逐一做同样检查。无输出也不能代替核对备份。

确认安全后只选一种目的。

1. 只清理本机副本。运行 `git submodule deinit -- lib`。预期再次查状态看到 `-`，项目的 `.gitmodules` 和父索引仍保留 lib。确认地址可信、提交可获取后，用 `git submodule update --init -- lib` 可重新检出 A。这样无法找回未保存的修改、新文件或忽略项。
2. 项目决定移除依赖。另从完整、干净的副本开始，先 `git rm -n -- lib` 预览，确认获得授权才执行 `git rm -- lib`。查看 `git diff --cached`，应见子模块条目删除、对应的 `.gitmodules` 段移除。核对无关内容没变后再评审提交。无需先做本地注销。

即使没加强制参数，清理工作目录也可能带走被忽略的文件。任一步不符合预期都停下，核对备份和本地状态，不能靠强制选项继续。

### 09-04 想在旧版搜一个词还要切换分支吗？

命令　`git grep / git archive`

`git grep` 可以直接检索命名的树。默认查工作区中受跟踪的文件，哪怕它后来匹配了忽略规则。

把同一版交给别人时怎么知道包含哪些文件？

先看 `git ls-tree` 的候选，再核对导出属性。`archive` 读指定树，不会随手把未跟踪草稿或仓库元数据带出去。导出命令仅供查阅。

使用 main 保存的清单。

```bash
git grep -n water main -- list.txt   # 指定版本和路径
git ls-tree -r --name-only main      # 预查树中的路径
```

预期结果　通常显示 `main:list.txt:2:water` 和 `list.txt`。实际导出还受 export-ignore 等属性影响。

| 参数 | 指令 |
| --- | --- |
| `-n / -i / -w` | git grep |
| `-l / -c` | git grep |
| `-E / -P` | git grep |
| `<rev> -- <path>` | git grep |
| `--format=zip\|tar.gz` | git archive |
| `-o / --output=<file>` | git archive |
| `--prefix=<dir/>` | git archive |

- `-n / -i / -w`　`-n` 显示行号。`-i` 忽略大小写。`-w` 仅匹配完整单词。
- `-l / -c`　`-l` 只列匹配文件名。`-c` 按文件统计匹配行数，同一行多次也只算一行。
- `-E / -P`　启用扩展正则（ERE）或 Perl 兼容正则（PCRE）。
- `<rev> -- <path>`　直接搜索历史提交或标签中的代码，无需检出（如 `git grep -n "TODO" v1.0 -- src/`）。
- `--format=zip|tar.gz`　指定导出归档格式（通常可直接由 `-o` 扩展名自动推断）。
- `-o / --output=<file>`　指定输出归档文件名（如 `git archive -o release-v1.zip --prefix=app-v1/ v1.0`）。
- `--prefix=<dir/>`　为压缩包内所有文件加上统一顶层目录前缀，防止解压后文件散落当前目录。

### 09-05 文件到底有没有进刚才的提交？

命令　`git cat-file`、`git rev-parse`、`git gc`、`git fsck`

先问 Git 当前提交指向什么类型，再沿着提交的根目录查文件。可以只读检查，不用打开对象库里的二进制文件。

仓库大了就立即清空旧对象吗？

不要。先查占用和引用，备份并排除并发写入和恢复需求。立即裁剪会缩短找回误删内容的机会。

仓库已有提交，以下命令均为只读。

```bash
git cat-file -t HEAD     # 对象种类
git cat-file -p HEAD     # 查看 tree、父提交和说明
git count-objects -v     # 松散对象和包的统计
```

预期结果　第一条输出 commit，第二条的 tree 指向根目录对象。统计中的 count 和 in-pack 随历史及维护操作而变。

| 指令与参数 | 角色 |
| --- | --- |
| `git cat-file -t / -p / -s <hash>` | 对象透视 |
| `git rev-parse --show-toplevel` | 脚本解析 |
| `git count-objects -vH` | 体积诊断 |
| `git gc [--aggressive] [--prune=now]` | 垃圾回收 |
| `git fsck --full [--lost-found]` | 完整性校验 |
| `git config core.hooksPath .githooks` | 钩子共享 |

- `git cat-file -t / -p / -s <hash>`　`-t` 查看底层对象类型（commit/tree/blob/tag）。`-p` 友好打印对象内部原始内容。`-s` 查看字节大小。
- `git rev-parse --show-toplevel`　输出当前仓库根目录绝对路径。`--short HEAD` 输出当前短哈希。`--abbrev-ref HEAD` 输出当前分支名。
- `git count-objects -vH`　以人类可读单位（MB/GB）统计松散对象与压缩包（packfile）占用的磁盘空间。
- `git gc [--aggressive] [--prune=now]`　压缩存储，清理过期不可达对象。`--aggressive` 更耗时。`--prune=now` 取消常见两周宽限，可能妨碍恢复并与并发写入冲突。
- `git fsck --full [--lost-found]`　扫描整个对象库检查哈希损坏与悬空对象（dangling commit/blob）。加 `--lost-found` 可将找回的悬空对象写入 `.git/lost-found/`。
- `git config core.hooksPath .githooks`　默认 .git/hooks 不随仓库分发。受控目录可提交，但每份克隆都要显式配置，只启用已审查的脚本。

自测　测试脚本退出 125 时，二分会把当前提交判断为坏的吗？

答案　会跳过它。若关键边界恰好不可测试，结果可能包含多个候选。

[返回篇内目录](#篇内目录) · [返回分类](00-README.md)

## 10 现场恢复和团队约定

先执行 `git status`，记下当前分支、远程目标和有无进行中的操作。另存目录里的工作，再按现象只选一条处理。下面是独立案例，不能当脚本顺序运行。

### 10-01 发生误操作先抢救哪一份？

先保留眼前还能读到的内容，包括忽略文件、未跟踪文件和冲突中的手工编辑。再找已知正确的提交号。

能把历史退回昨天吗？

先判断要救的是文件还是分支。每个案例都给出可观察的检查点，核实后再决定下一步。

#### 01 刚提交完发现漏改了一个文件，或者提交信息写错了（尚未 push）

仅限最后一次未共享的提交。先用 `git status --short` 和 `git diff --cached` 核对现有改动，保存原提交号，备份本地工作。以下两种做法只选一种。

只想改说明，但暂存区已经有下一次的改动，怎么办？

```bash
git rev-parse 'HEAD^{tree}'    # 先记下本次提交的文件树编号
git commit --amend --only -m "fix: 正确说明"  # 不传路径，排除已暂存改动
git rev-parse 'HEAD^{tree}'    # 再读同一个字段
git diff --cached              # 核对下一次的补丁还在
```

预期结果　两次树编号相同。`git log -1 --stat` 能看到新说明，提交号通常不同。原来准备给下次的补丁仍留在索引里。

如果要补文件，就先确认索引没有别的待交内容。只在补丁核对无误后才执行最后一行。

```bash
git add -- missed-file.ts
git diff --cached              # 应当只有这次要补的文件
git commit --amend --no-edit   # 纳入暂存内容，保留说明
```

预期结果　新提交含补上的文件，原说明不变。操作失败或结果不符时停下，不要接着执行另一套命令。

#### 02 不小心在 main 分支上写了代码并提交了，本应提交到新特性分支

能把提交留在新分支上，同时让 main 回到原来的位置吗？

可以。在同一个提交上先建分支并切过去，确认新名字指着全部误交的工作，再只移动已经离开的 main。这样不用覆盖工作区。

1. 仅限本人独占、只有一棵工作树的练习仓库。确认没有合并、变基等进行中的操作，没有其他程序改写仓库。先在仓库外保存并核对完整副本。已共享、分叉或不确定时停下。
2. 假设误提交前的正确位置恰好是本地已核实的 `origin/main`。它是本地记录，可能过期。先与可信的历史核对，不能凭名字判断。以下只读查询中任一项异常都要停下。

```bash
git worktree list
git status
git rev-parse refs/heads/main refs/remotes/origin/main  # 依次记下原提交和目标
git log --oneline origin/main..main                   # 应当只有想移走的提交
git diff --stat origin/main main                      # 核对范围
```

3. 用上面核实的两个完整编号替换下面引号内的中文。把整段交给 Git Bash，保留外层括号。`exit 1` 只退出这组操作。没有改占位符、同名分支已存在、工作区不干净或任何检查失败，都会在移动 main 前停止。

```bash
(
  original='原提交完整号'
  target='目标完整号'
  feature=feat/correct-branch
  check_clean() {
    state=$(git status --porcelain --ignored --untracked-files=all --ignore-submodules=none) || return 1
    test -z "$state"  # 暂存、工作区、未跟踪及忽略项均须为空
  }
  head_ref=$(git symbolic-ref -q HEAD) || exit 1
  test "$head_ref" = refs/heads/main || exit 1
  trees=$(git worktree list --porcelain) || exit 1
  test "$(grep -c '^worktree ' <<< "$trees")" = 1 || exit 1
  check_clean || exit 1
  before=$(git rev-parse --verify 'HEAD^{commit}') || exit 1
  base=$(git rev-parse --verify 'refs/remotes/origin/main^{commit}') || exit 1
  test "$original" = "$before" && test "$target" = "$base" || exit 1
  test "$original" != "$target" || exit 1
  git merge-base --is-ancestor "$target" "$original" || exit 1

  git switch -c "$feature" "$original" || exit 1  # 同名即停，禁止覆盖
  head_ref=$(git symbolic-ref -q HEAD) || exit 1
  test "$head_ref" = "refs/heads/$feature" || exit 1
  saved=$(git rev-parse --verify "refs/heads/$feature") || exit 1
  test "$saved" = "$original" || exit 1
  check_clean || exit 1

  # 作为一次事务核对三个引用。只要一处变了，就不移动 main
  git update-ref --stdin <<EOF || exit 1
verify refs/heads/$feature $original
verify refs/remotes/origin/main $target
update refs/heads/main $target $original
EOF
  git branch -v
)
```

预期结果　星号在 feat/correct-branch，短编号对应原提交。main 的短编号对应目标。用 `git rev-parse HEAD refs/heads/main` 核对完整编号，`git status --short` 应为空。成功后文件仍是原提交那一版。

为什么还要检查三次编号？创建新分支只能说明当时成功了。`git update-ref --stdin` 从接下来的几行读取要一起完成的检查和改动。最后一组 `verify` 与 `update` 要求备份、目标和 main 的旧值一起匹配才写入。若中途失败，可能已经切到了新分支。停下查 `git status`、`git branch -v` 和原始编号，保留已建分支，不要绕过检查重置或强删。

#### 03 误执行了 git reset --hard 或 git branch -D，提交和分支不见了

停止清理，在 HEAD 日志或其他副本里找原编号，先用 show 验证它。日志不保证保留。

```bash
git reflog                          # 找到消失前的哈希，例如 e4f5a6b
git switch -c recover e4f5a6b       # 用该哈希重建分支
```

预期结果　用 `git show --stat recover` 核对内容，不确定时先别移动其他分支。

#### 04 已经 push 到公共主干的某次提交引入了线上故障，需要立即回滚

不要在共享分支用 `reset + push -f` 改写历史。先核对分支、故障提交和正在使用它的版本。创建反向提交，验证后走团队发布流程。合并提交先查父线。只有确认第一父提交才是希望保留的主线时，才用 `git revert -m 1 合并提交号`。

```text
git revert <bad-commit-hash>        # 普通提交示意，合并提交须先选择要保留的父线
# 核对反向补丁，通过验证、获准直接推送后才考虑 git push origin main
```

预期结果　历史增加一条反向提交。先验证故障消失，再按团队流程评审和发布。

#### 05 分支 B 误基于未合入的分支 A 拉出，现在只想把 B 自己的提交迁移到 main 上

只改未共享的 B，先建备份，核实 A 上有没有 B 所依赖的改动。若 A 后续被改写，需先找真实分叉点。

```bash
# 先备份 branch-B，核实 branch-A 与 branch-B 的分叉位置
git rebase --onto main branch-A branch-B
```

预期结果　查 `git log main..branch-B` 与原补丁，B 独有的修改应保留。

#### 06 误把密码文件 / 大体积二进制提交进历史并推送了

密钥先立即吊销或轮换并检查使用情况，再通知维护者。改写历史会改变提交号，先隔离备份、暂停协作，核对所有旧路径。

git-filter-repo 是需另装的历史过滤工具。已有脚本可能还在使用旧的 `filter-branch`，两套参数不能混用。

不要直接用 `git push origin --force --all`，它可能覆盖他人的分支，也不负责所有标签和副本。可查 [GitHub 敏感数据处理说明](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)。

```bash
# 仅在团队协调后，对全新隔离克隆做演练。工具可能移除 origin
git filter-repo --invert-paths --path secrets.env
# 检查该路径是否仍在可见历史里
git log --all -- secrets.env
```

预期结果　在处理过的副本中查该路径的引用和提交。还需协调旧克隆、分叉、标签、缓存和备份。局部检查通过不能证明秘密已消失。

#### 07 合并或变基解决冲突到一半改乱，想直接放弃重来

先用 status 核对正在进行的操作并另存冲突中的修改。中止会丢弃本轮解决过程，不保证恢复开始前所有未提交的编辑。

```bash
git merge --abort                   # 放弃正在进行的 merge
git rebase --abort                  # 放弃正在进行的 rebase
git cherry-pick --abort             # 放弃正在进行的 cherry-pick
```

预期结果　只运行和当前操作匹配的一行。再看 status，确认中止并对照已保留的编辑。

#### 08 把本地配置文件加入 .gitignore 后，Git 依然一直在追踪它

忽略名单挡不住已在索引里的文件。另用没有其他改动的练习仓库，假设已提交只含假数据的 config.local.json。事先通知协作者另存本地配置，在仓库外备份并打开核对。若存过密钥先轮换。

1. 用 `git status --short` 确认起点干净，用 `git ls-files -- config.local.json` 确认文件已跟踪。编辑根目录 `.gitignore`，单独加一行 `/config.local.json`。
2. 按行执行，任何失败或出现计划外改动就停止。

```bash
git rm -n --cached -- config.local.json  # 先预览
git add -- .gitignore                  # 规则也要提交
git rm --cached -- config.local.json   # 保留磁盘文件
git diff --cached
git check-ignore -v -- config.local.json
test -f config.local.json && echo "local copy OK"
```

预期结果　补丁中只有忽略规则新增和配置文件删除。检查规则命中，看到 `local copy OK` 后再比对本地文件和备份。内容不同或有任何疑问都不要提交。

3. 只在核对通过后执行。

```bash
git commit -m "chore: stop tracking local config"
git ls-files -- config.local.json  # 应无输出
git status --short                 # 应无输出
```

提交后再次检查本地副本。停止跟踪不会清掉旧提交中的内容。

#### 09 忘记切分支，在当前分支改了一堆未提交代码，想带到其他分支

新分支可直接 `git switch -c 新名字`。目标已存在时，先保留草稿。以下仅用于自己的独立练习，真实共享工作树优先用独立分支上的 WIP 提交。

```text
git stash push -u -m "wip: move to target"
git stash list                    # 必须确认新条目和自己的消息
git stash show -p -u 'stash@{0}'  # 同时检查未跟踪文件
git rev-parse 'stash@{0}'         # 记下核实过的对象号
git switch target-branch          # 切换失败就停下
git stash apply <已核实的对象号>  # 替换整个占位符，保留恢复记录
```

预期结果　目标分支可看到工作改动。若有冲突先解决并核对，保留原暂储记录。

#### 10 本地改乱了，想丢弃一切改动，把已跟踪内容恢复到 origin/main

以下操作可丢失文件和未发布工作。先把目录另存，给原提交建备份引用，核对分支、远端和清理范围。重置后再重新预览，任何异常都应停止。

```bash
git fetch origin
git status -sb                  # 确认当前分支和本地改动
git log --oneline origin/main..HEAD
git clean -nd                   # 先预览和备份，确认后才逐条考虑后两行
# git reset --hard origin/main
# git clean -fd
```

预期结果　对照 `git status -sb` 和 `git rev-parse HEAD origin/main`。两个编号相同不代表忽略文件或子模块也完全相同。

### 10-02 交接时怎样让别人看懂这次改动？

把“一次解决一个问题”落实到提交说明和分支范围。写明改变了什么，正文交代原因和验证办法。

团队都得选同一种分支模型吗？

看发布和维护方式。只维护一个线上版本和同时维护多个旧版，所需的长期分支数可能不同。

格式　`<type>[(<scope>)]: <description>`

`feat` 新功能 · `fix` 修复缺陷 · `docs` 文档 · `refactor` 重构（无行为变化）· `perf` 性能优化 · `test` 测试 · `chore` 构建与工具配置 · `style` 代码格式。

破坏性变更在类型后加 `!`（如 `feat!: drop v1 API`）。

例如购物单只改了一行文档，`git log -1 --format=%s` 显示的是当前提交的第一行。在提交 tea 后立刻查，预期看到 `docs: choose tea`。

- GitHub Flow 以 main 为长期分支，短期分支通过拉取请求（PR）评审后合入，适合持续部署。
- Trunk-Based 强调频繁、小步合入主干。未完成功能可用功能开关（Feature Flag）隐藏。
- Git Flow 可用于多版本并行维护。适合客户端/基础库等需同时维护多个历史发布版本的项目。

自测　把密钥从最新文件删掉就能继续用它吗？

答案　立即吊销或轮换，查使用记录并通知维护者。再协调历史、缓存和其他副本的处理。改写提交无法让已泄露的值重新保密。

[返回篇内目录](#篇内目录) · [返回分类](00-README.md)

进一步核对版本差异时，可参考 [git reset](https://git-scm.com/docs/git-reset)、[git reflog](https://git-scm.com/docs/git-reflog) 和 [git push](https://git-scm.com/docs/git-push)。

[选课](../../README.md) · [总目录](../README.md) · [分类目录](00-README.md)
