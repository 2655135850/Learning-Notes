# 05 用 GNU 工具还原复位入口

[专题目录](00-README.md) · [STM32 入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

把 `Reset_Handler` 前两行声明删掉，汇编还能成功吗？先预测向量字和函数机器码各会不会变。学完要能指出哪个文件、哪个偏移最先暴露错误。

环境为 Windows 上的 PowerShell 7、GNU Arm Binutils 2.47.20260726，目标为 Cortex-M3。先读[向量字](02-从向量字找到第一条指令.md)和[段与符号](03-选对启动文件并读懂段与符号.md)。没装工具可直接用文中的实测节选。这里只做离线练习 A，GNU as 模拟 Keil 四条指令的布局，`demo_main` 只原地跳转，没有真正的 C 运行库。

## 篇内目录

- [01 从源码生成两个文件](#01-从源码生成两个文件)
  - [准备](#01-01-怎样避免覆盖我的工程) · [源码](#01-02-怎样让入口刚好位于偏移-0x144) · [构建](#01-03-目标文件和-elf-有什么不同)
- [02 从字节还原跳转](#02-从字节还原跳转)
  - [对照](#02-01-能从向量直接找到文字池吗) · [重定位](#02-02-链接器怎么知道哪一个字要填函数地址)
- [03 四组 Thumb 标志对照实验](#03-四组-thumb-标志对照实验)
  - [练习](#03-01-只留全局声明还能正确启动吗) · [答案](#03-02-哪一位会变而哪条指令不变)

## 01 从源码生成两个文件

### 01-01 怎样避免覆盖我的工程？

在知识库外新建一个空目录，如 `C:\Temp\F103Vectors-A`，在其中打开 PowerShell。只在新目录操作。命令会创建或覆盖 `vectors.o` 与 `vectors.elf`，已有同名文件请另选空目录。下面的文件只有两个有效向量，没有完整异常处理，禁止烧录。结束后只需保留想要的练习结果。

```powershell
# 确认练习目录为空且工具已在 PATH 中
Get-Location
Get-ChildItem -Force
arm-none-eabi-as --version
arm-none-eabi-ld --version
arm-none-eabi-objdump --version
```

预期显示所选路径、空的文件列表和三件工具的版本信息。汇编器目标应含 `arm-none-eabi`。找不到命令就先检查工具路径，别误用电脑本机的 x86 汇编器。

### 01-02 怎样让入口刚好位于偏移 0x144？

把以下完整内容保存为 UTF-8 无 BOM 的 `vectors.s`。先找两条 `.word`，再找三个 `.org`。前者填什么数，后者管放在哪里。

```asm
.syntax unified
.cpu cortex-m3
.thumb

.equ Stack_Size, 0x400
.bss
.balign 8
Stack_Mem:
    .space Stack_Size
__initial_sp:

.text
.balign 4
__Vectors:
    .word __initial_sp   @ 第一个字留给主栈
    .word Reset_Handler  @ 第二个字填复位入口

.org 0xEC
.thumb_func
demo_main:
    b .

.org 0x144
.global Reset_Handler
.type Reset_Handler, %function
.thumb_func
Reset_Handler:
    ldr r0, =SystemInit
    blx r0   @ 调用后继续执行下一行
    ldr r0, =demo_main
    bx r0    @ 进入示意主循环
.size Reset_Handler, . - Reset_Handler
    nop
    nop
    .ltorg

.org 0x210
.thumb_func
SystemInit:
    bx lr
```

汇编后预期 `.bss` 用 `.balign 8` 对齐，`.space` 预留 `0x400` 字节。`.text` 同时放表和代码，节内偏移 `0xEC` 是 `demo_main`，`0x144` 是复位代码，`0x210` 是直接返回的 `SystemInit`。

`.org` 向前推进本节位置，中间填充。这是刻意固定的实验布局。`.size` 用当前位置的点减入口，记录函数长度，本例四条指令共 8 字节。两条 `nop` 在跳转之后，占掉四字节，`.ltorg` 在此排出待存放的常量，形成文字池。

### 01-03 目标文件和 ELF 有什么不同？

依次运行。若命令报错或 `$LASTEXITCODE` 非零，在该步停止，避免继续读上一次的旧产物。

```powershell
# 汇编并链接到指定的 Flash 和 SRAM 地址
arm-none-eabi-as -mcpu=cortex-m3 -mthumb -o vectors.o vectors.s
arm-none-eabi-ld -Ttext=0x08000000 -Tbss=0x20000260 -e Reset_Handler -o vectors.elf vectors.o
# 查看向量原始字节，再定位入口
arm-none-eabi-objdump -s -j .text --stop-address=0x08000008 vectors.elf
arm-none-eabi-objdump -d --start-address=0x08000144 --stop-address=0x08000158 vectors.elf
```

预期 `vectors.o` 还保留待填的引用，`vectors.elf` 已按指定基址完成链接。`-Ttext`、`-Tbss` 给出两个节的地址，`-e` 只记载 ELF 入口，硬件复位照样读向量表。文件大小、路径和输出空格可随版本变化。

[返回篇内目录](#篇内目录)

## 02 从字节还原跳转

### 02-01 能从向量直接找到文字池吗？

先按 [02 课的算法](02-从向量字找到第一条指令.md)读前八字节，再到第二项去掉 Thumb 位的位置查指令。上面两条 objdump 命令的实测节选如下，省略格式和部分注释。

```text
Contents of section .text:
 8000000 60060020 45010008

08000144 <Reset_Handler>:
 8000144: 4802      ldr  r0, [pc, #8]
 8000146: 4780      blx  r0
 8000148: 4802      ldr  r0, [pc, #8]
 800014a: 4700      bx   r0
 800014c: bf00      nop
 800014e: bf00      nop
 8000150: 08000211  .word 0x08000211
 8000154: 080000ed  .word 0x080000ed
```

1. 左边的 `8000000` 省了前导零。后面是字节流，得到栈顶 `0x20000260 + 0x400 = 0x20000660`，入口指针 `0x08000145`。
2. 在 `0x08000144` 看见半字 `4802`，原始字节为 `02 48`。这里的 `ldr` 从 `0x08000148 + 8` 读到 `0x08000211`，接着 `blx` 才调用该函数。
3. 第二条 `ldr` 的基准改成 `0x0800014C`，加 8 落在 `0x08000154`。读出的 `0x080000ED` 指向 `demo_main`。反汇编打印的 `.word` 已经是数值，无需倒序。

### 02-02 链接器怎么知道哪一个字要填函数地址？

换回链接前的 `.o`，读取重定位项。这些记录指出最终链接时哪些位置要按哪个符号修正。

```powershell
# 查看链接前尚待处理的引用
arm-none-eabi-objdump -r vectors.o
```

实测节选

```text
OFFSET   TYPE              VALUE
00000000 R_ARM_ABS32       .bss
00000004 R_ARM_ABS32       Reset_Handler
00000150 R_ARM_ABS32       SystemInit
00000154 R_ARM_ABS32       demo_main
```

偏移 0 的本地栈顶可以表示为 `.bss` 加节内偏移 `0x400`。偏移 4 按 `Reset_Handler` 处理。`0x150` 和 `0x154` 对应两个文字池位置。不要对已经正确标记的 Thumb 函数再手工加 1。

若看不到表头，先用 `arm-none-eabi-objdump -h vectors.elf` 确认本实验的表就在 `.text`。正式工程可能另有 `.isr_vector`。若文字池位置不同，核对 `.org`、`nop` 和 `.ltorg` 以及实际生成的指令宽度。

[返回篇内目录](#篇内目录)

## 03 四组 Thumb 标志对照实验

### 03-01 只留全局声明还能正确启动吗？

把原文件备份到另一个练习目录。每次从完整副本开始，仅修改紧挨 `Reset_Handler:` 的 `.type Reset_Handler, %function` 和 `.thumb_func`。其他函数前的声明、开头 `.thumb` 和 `.global Reset_Handler` 都保留。

1. 依次测试两条都在、仅有 `.type`、仅有 `.thumb_func`、两条都没有。
2. 每轮重复本课四条构建与查看命令，记录第五个字节和首条机器码，再比较。
3. 独立变式，恢复两条声明，把 `-Tbss` 改成 `0x20004C00`。预测第一项和第二项各怎么变。

### 03-02 哪一位会变而哪条指令不变？

GNU Arm Binutils 2.47.20260726 文件实测如下。

| Reset_Handler 前保留的声明 | 第 5 至 8 字节 | 链接后的表项值 |
| --- | --- | --- |
| 两条都保留 | `45 01 00 08` | `0x08000145` |
| 只留 .type Reset_Handler, %function | `45 01 00 08` | `0x08000145` |
| 只留 .thumb_func | `45 01 00 08` | `0x08000145` |
| 两条都去掉 | `44 01 00 08` | `0x08000144`，缺少状态标志 |

`.type` 指定 ELF 函数类型，`.thumb_func` 明确标出下一个 Thumb 函数。这里单留其中任一条均能得到奇数，四组首条仍为 `4802`。没有两条时仍生成 ELF，入口状态已经无效。`.global` 只管可见性。工具链换版本时以最后链接的字节为准，参阅 [GNU as 的 Arm 指示符](https://sourceware.org/binutils/docs/as/ARM-Directives.html)。

变式只移动了 `.bss`，所以首字变成 `0x20005000`，第二字仍为 `0x08000145`。两次看到相同的指令地址也不能省掉最低位检查。

[返回篇内目录](#篇内目录) · [专题目录](00-README.md) · [STM32 入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

[上一课　从栈顶核算堆栈边界](04-从栈顶核算堆栈边界.md) · [下一课　单步跟踪 Keil 复位函数](06-单步跟踪Keil复位函数.md)
