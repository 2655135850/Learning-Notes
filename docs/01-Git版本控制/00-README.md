# 01 Git 版本控制

[选课](../../README.md) · [总目录](../README.md) · [学习路线](#01-选择路线) · [阶段起点](#02-从指定阶段开始) · [按症状查找](#03-按症状查找)

一张购物单写过 milk、tea 和 coffee。你能先说出下一次提交里是哪杯饮料，再去同事的电脑上查证吗？全程只用本机临时目录。`git-class` 是你的仓库，`class-hub.git` 代收提交，`class-peer` 扮演同事。

先修只需会打开 Git Bash、复制一条命令、按回车和看文件。不要求有账号、网络或编程基础。练完能审阅一组改动、处理同一行的冲突，并判断误操作后还有哪一份内容可救。

## 01 选择路线

第一次学，按 01、02、03、08、09、10、11 连做即可。保留 03 的 coffee 草稿，直接转到 [08 带走草稿](08-把草稿带到分支.md)，接着用同一目录做 09 至 11。跳过各课的独立起点和变式。要做 [04 按块选择](04-按块挑选改动.md)，另开窗口准备干净的 tea。其余课按需用[阶段起点](#02-从指定阶段开始)单独进入。要系统学习就按下列编号读，离开主线后用同名起点重新准备。

### 01-01 如何控制下一次提交？

- [01 建仓与提交身份](01-建仓与提交身份.md)　核对仓库顶层、配置来源和作者
- [02 提交第一张购物单](02-提交第一张购物单.md)　读懂 `??`、`A` 和首个提交
- [03 读懂三份差异](03-读懂三份差异.md)　解释 `MM`，预言哪个版本会交出去
- [04 按块挑选改动](04-按块挑选改动.md)　把第十行留到下一次
- [05 忽略文件与停止跟踪](05-忽略文件与停止跟踪.md)　留下本机配置，交出删除记录
- [06 从提交找到文件对象](06-从提交找到文件对象.md)　沿 HEAD、树和 blob 验证正文
- [07 追查一行文字的来历](07-追查一行文字的来历.md)　辨别新增、移除和最后一次编辑

### 01-02 怎样与同事交接？

先能读两列状态与两份补丁，再练分支和协作。

- [08 把草稿带到分支](08-把草稿带到分支.md)　分清创建、切换与游离 HEAD
- [09 判断能否快进合并](09-判断能否快进合并.md)　验证快进与分叉的边界
- [10 用本地仓库模拟协作](10-用本地仓库模拟协作.md)　让同事收到更新，自己先看再接收
- [11 处理推送拒绝与合并冲突](11-处理推送拒绝与合并冲突.md)　用三份原文解决同一行的争议

### 01-03 该救文件还是救提交？

先会看分支和差异。涉及已分享的版本，先学 10，确认其他人能否看到它。

- [12 从指定版本还原文件](12-从指定版本还原文件.md)　分开恢复索引与磁盘
- [13 修正最后一次提交](13-修正最后一次提交.md)　只改说明，保住下一次的补丁
- [14 撤回本地提交并保留改动](14-撤回本地提交并保留改动.md)　比较 soft、mixed 和带路径的 reset
- [15 找回消失的提交](15-找回消失的提交.md)　从本机日志给丢失的版本重新命名
- [16 抵消已共享的改动](16-抵消已共享的改动.md)　核对反向补丁和合并的父线
- [17 把误交的提交移出主分支](17-把误交的提交移出主分支.md)　先保存再有条件地移动 main

### 01-04 如何整理和复用改动？

先完成 08 至 11，能解释分叉、合并、冲突与上游。

- [18 把私有分支移到正确起点](18-把私有分支移到正确起点.md)　用 `rebase --onto` 选取范围，练习继续与中止
- [19 合并零碎提交](19-合并零碎提交.md)　用交互式变基整理并核对文件树
- [20 暂存和找回半成品](20-暂存和找回半成品.md)　按对象号恢复自己的 stash
- [21 挑拣一个修复](21-挑拣一个修复.md)　检查跨分支补丁的依赖与出处
- [22 核对并分享版本标签](22-核对并分享版本标签.md)　从同事的副本验证附注标签

### 01-05 怎样定位和交付问题？

先能识别提交号、判断当前分支、保护未提交内容。

- [23 二分定位首次出错的版本](23-二分定位首次出错的版本.md)　让可重复的测试给出首个坏提交
- [24 用工作树并行检查](24-用工作树并行检查.md)　保住草稿，安全移除第二个目录
- [25 核对子模块的版本](25-核对子模块的版本.md)　查清子仓实际版本和父仓要求
- [26 清理前排查遗漏与泄露](26-清理前排查遗漏与泄露.md)　区分清理、损坏、泄露与历史维护
- [27 交接一组可评审的改动](27-交接一组可评审的改动.md)　从评审范围写出验证和回退办法

[返回开头](#01-git-版本控制)

## 02 从指定阶段开始

### 02-01 到哪一步可以直接动手？

入门的第一遍请从[建仓](01-建仓与提交身份.md)亲手做。跳读时在新开的独立 Git Bash 窗口使用下方函数，每次调用都新建一个临时目录，旧练习留在原处。它只复现课程的几个关键状态，不会清空你之前的目录。

| 参数 | 初始状态 |
| --- | --- |
| `empty` | main 尚无提交，身份已配好 |
| `milk` | 第一版只有 milk |
| `tea` | 第二版只有 tea，无草稿 |
| `coffee` | main 已接收 coffee，无远端 |
| `team` | 本人、同事、本地共享端均为 coffee |
| `water` | 同事加了第二行 water，三方同步 |

除第一行以外都在干净的 main 上。起点只复现所需提交与文件，像 drinks 这样的已用分支名不会保留。文中输出都是预期或节选，路径、编号、时间、语言、计数和传输提示可能变。看加减行和引用关系。命令示例以 Git for Windows 2.55.0 的 Git Bash 为准，未逐版验证旧版。

1. 专门开一个普通 Git Bash 窗口，确认 `/tmp` 是可信、可写的本机临时目录。不要在知识库、工作项目、脚本或有其他任务的窗口运行。函数会清除本窗口中的 `CDPATH` 和继承的 Git 设置，隔离个人配置、忽略规则和属性，只允许本地文件传输。仅打开自己刚创建的可信目录。
2. 整块复制到这个窗口，回车只定义函数。调用时先按不区分大小写的方式检查导出的 Git 变量名。参数不对、发现外部索引等覆盖设置、建仓失败或顶层与索引路径任一不符，都会用 `exit 1` 退出这个专用 Shell，阻止后面的命令写进原目录。不要把它放在括号、管道或命令替换里，否则退出和换目录只影响子进程。
3. 单独输入所选课程的一条起点命令，例如 `git_lesson tea`。确认末行是对应的 `READY`，才在同一窗口继续。连做只核对上一课留下的状态，不重复调用。若窗口退出，排除问题后另开普通窗口从头准备。安全检查原理见[第 01 课](01-建仓与提交身份.md#01-安排练习目录)。

```bash
git_lesson() {
  test "$#" = 1 || exit 1
  local stage=$1 drink xdg work physical want here top
  local LC_ALL=C.UTF-8 names key raw index_path peer peer_top
  case "$stage" in
    empty|milk|tea|coffee|team|water) ;;
    *) echo '请选择表中的阶段' >&2; exit 1 ;;
  esac
  # 只枚举已导出的名字，按大写判断，用原名清除
  unset CDPATH || exit 1
  names=$(compgen -e) || exit 1
  while IFS= read -r key; do
    case "${key^^}" in
      GIT_DIR|GIT_WORK_TREE|GIT_COMMON_DIR|GIT_INDEX_FILE|\
      GIT_OBJECT_DIRECTORY|GIT_ALTERNATE_OBJECT_DIRECTORIES|\
      GIT_TEMPLATE_DIR|GIT_CONFIG|GIT_CONFIG_COUNT|GIT_CONFIG_PARAMETERS|\
      GIT_GRAFT_FILE|GIT_SHALLOW_FILE|GIT_NAMESPACE|GIT_QUARANTINE_PATH)
        echo '检测到外部 Git 覆盖设置，停止练习' >&2
        exit 1 ;;
      GIT_*) unset -v "$key" || exit 1 ;;
    esac
  done <<< "$names"
  export GIT_CONFIG_NOSYSTEM=1 GIT_ATTR_NOSYSTEM=1 || exit 1
  export GIT_CONFIG_GLOBAL=/dev/null GIT_PAGER=cat || exit 1
  export GIT_ALLOW_PROTOCOL=file GIT_TERMINAL_PROMPT=0 || exit 1

  # 每次只用 mktemp 本次创建的绝对路径
  LAB=$(mktemp -d /tmp/git-class.XXXXXXXX) || exit 1
  [[ $LAB == /tmp/git-class.???????? ]] || exit 1
  [[ -d $LAB && ! -L $LAB ]] || exit 1
  xdg=$(cygpath -am "$LAB/xdg") || exit 1
  export XDG_CONFIG_HOME="$xdg" || exit 1
  work="$LAB/git-class"
  mkdir -- "$work" || exit 1
  cd -P -- "$work" || exit 1

  # 先以同一盘符格式比较预期路径和物理目录
  want=$(cygpath -am "$work") || exit 1
  physical=$(pwd -P) || exit 1
  here=$(cygpath -am "$physical") || exit 1
  test -n "$want" && test "$here" = "$want" || exit 1
  if git rev-parse --git-dir >/dev/null 2>&1; then
    echo '练习目录落在已有仓库内，停止' >&2
    exit 1
  fi
  # 只在刚验过的目录建仓，再比对 Git 报告的顶层
  test . -ef "$work" || exit 1
  git init -q -b main "$work" || exit 1
  top=$(git rev-parse --show-toplevel) || exit 1
  test "$top" = "$want" || exit 1
  # 顶层正确还不够，索引也必须在新仓内
  test -d .git && test ! -L .git || exit 1
  test ! -e .git/index && test ! -L .git/index || exit 1
  raw=$(git rev-parse --path-format=absolute --git-path index) || exit 1
  index_path=$(cygpath -m -- "$raw") || exit 1
  test "$index_path" = "$here/.git/index" || exit 1
  git config --local user.name Learner || exit 1
  git config --local user.email learner@example.invalid || exit 1

  # 逐版写入单行清单，达到所需状态就停
  if test "$stage" != empty; then
    for drink in milk tea coffee; do
      printf '%s\n' "$drink" > list.txt || exit 1
      git add -- list.txt || exit 1
      if test "$drink" = milk; then
        git commit -qm 'docs: start list' || exit 1
      else
        git commit -qm "docs: choose $drink" || exit 1
      fi
      if test "$drink" = "$stage"; then break; fi
    done
  fi

  # 只连接这个新目录中的本地共享端
  if test "$stage" = team || test "$stage" = water; then
    mkdir -- "$LAB/class-hub.git" || exit 1
    git init -q --bare -b main "$LAB/class-hub.git" || exit 1
    git remote add origin ../class-hub.git || exit 1
    git push -qu origin main || exit 1
    git clone -q "$LAB/class-hub.git" "$LAB/class-peer" || exit 1
    peer=$(cygpath -am "$LAB/class-peer") || exit 1
    test ../class-peer -ef "$LAB/class-peer" || exit 1
    peer_top=$(git -C ../class-peer rev-parse --show-toplevel) || exit 1
    test "$peer_top" = "$peer" || exit 1
    # 克隆会创建同事自己的索引，写身份前也要核对位置
    raw=$(git -C ../class-peer rev-parse \
      --path-format=absolute --git-path index) || exit 1
    index_path=$(cygpath -m -- "$raw") || exit 1
    test "$index_path" = "$peer/.git/index" || exit 1
    git -C ../class-peer config user.name Peer || exit 1
    git -C ../class-peer config user.email peer@example.invalid || exit 1
  fi
  if test "$stage" = water; then
    printf 'water\n' >> ../class-peer/list.txt || exit 1
    git -C ../class-peer add -- list.txt || exit 1
    git -C ../class-peer commit -qm 'docs: add water' || exit 1
    git -C ../class-peer push -q origin main || exit 1
    git fetch -q origin || exit 1
    git merge -q --ff-only origin/main || exit 1
  fi

  git rev-parse --show-toplevel || exit 1
  git status -sb || exit 1
  if test "$stage" != empty; then cat list.txt || exit 1; fi
  echo "READY $stage"
}
```

预期示例　单独执行 `git_lesson tea` 后，先有路径，末尾应为随机临时目录下的 `git-class`，接着是以下三行。

```text
## main
tea
READY tea
```

### 02-02 哪些情况必须停下？

- 没有本轮对应的 `READY`、目录不对、状态或内容不符、意外报错都停下。不要接着执行 02 或其他课的写入。检查终端启动设置，排除原因后另开窗口从头准备。不要打印环境变量值或跳过检查。`git_lesson: command not found` 表示本窗口还没载入函数。
- 逐行做，读完预期再继续。`>` 会改写同名文件，`>>` 会追加。只使用自己的假数据，先检查目标名空闲。额外材料先另存到仓库外并打开核对。分支备份只保留提交，索引版本、未跟踪和忽略项另存。临时目录会被系统回收，不能长期存资料。
- 切换、整合、清理前检查 `git status` 及 `git status --short --ignored -uall`。除课内刚做出的变化外，应当没有其他文件或进行中的操作。推送前核对 `git remote -v`，只允许本轮的 `class-hub.git`。此处的“发布”均指模拟。
- 需要结束时先保存想留的材料，退出练习窗口。确认没有其他使用者或待救数据后，只在文件管理器中按实际记录的随机路径处理本轮目录。不要按通配符批量删除。

[返回开头](#01-git-版本控制)

## 03 按症状查找

| 我看到了什么 | 先看哪里 |
| --- | --- |
| 作者或邮箱不对 | [配置来源](01-建仓与提交身份.md)、[修正边界](13-修正最后一次提交.md) |
| diff 为空却还有 M | [三份内容](03-读懂三份差异.md)、[按块选择](04-按块挑选改动.md) |
| 忽略后还显示修改 | [先查跟踪](05-忽略文件与停止跟踪.md) |
| 旧词找不到或版本突然坏了 | [逐行追查](07-追查一行文字的来历.md)、[二分](23-二分定位首次出错的版本.md) |
| 切换会覆盖文件或处于 detached HEAD | [保留分支](08-把草稿带到分支.md)、[保留草稿](20-暂存和找回半成品.md) |
| 同事看不见、上游不对 | [收发方向](10-用本地仓库模拟协作.md) |
| 推送被拒、两个分支都改了同一行 | [读冲突三份内容](11-处理推送拒绝与合并冲突.md) |
| 想撤出暂存或退掉未分享的提交 | [还原](12-从指定版本还原文件.md)、[移动分支](14-撤回本地提交并保留改动.md) |
| 误重置、误删分支、误交到 main | [日志救援](15-找回消失的提交.md)、[安全移交](17-把误交的提交移出主分支.md) |
| 公共版本出错或只缺一个修复 | [抵消](16-抵消已共享的改动.md)、[挑拣](21-挑拣一个修复.md) |
| 基底选错、提交太碎 | [移植](18-把私有分支移到正确起点.md)、[整理](19-合并零碎提交.md) |
| 标签不见、分支已被占用、依赖目录空 | [标签](22-核对并分享版本标签.md)、[工作树](24-用工作树并行检查.md)、[子模块](25-核对子模块的版本.md) |
| 清理会丢什么、疑似泄露密钥 | [先保护现场](26-清理前排查遗漏与泄露.md) |
| 不知道送审哪些改动 | [交接](27-交接一组可评审的改动.md) |

[返回开头](#01-git-版本控制) · [选课](../../README.md) · [总目录](../README.md)
