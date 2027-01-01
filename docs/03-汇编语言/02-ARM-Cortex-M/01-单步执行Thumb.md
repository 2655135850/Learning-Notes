# 01 单步执行Thumb

[本线目录](00-README.md) · [汇编入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

同样是 32 位 ARM 处理器，把老教程里的 ARM 指令原样搬到 Cortex-M3 上，为什么汇编器当场报错？没有开发板，又怎样像看慢动作回放一样，逐条盯住 `PC`、`R0` 和状态标志位的变化？

学完本课，你要能把第一段 Thumb 源码汇编、链接并导出为二进制机器码，再用 CPU 模拟器逐条指令核对 `PC`、`R0` 和 `APSR`（`NZCV` 标志位）。学习前会读十六进制、能区分内存地址与地址里存的值即可。本线统一采用 Cortex-M3（Armv7-M）和 GNU Arm Binutils 2.44 语法或更新兼容版（本线核对环境为 GNU Arm Binutils 2.47.20260726），配合 Python 3.12 与 Unicorn 2.1.4 复现普通指令结果；手头没有工具也可以完全靠纸笔跟踪。实验直接把机器码装进模拟器内存，不涉及板级启动入口、时钟和外设，未做真机测试。

## 篇内目录

- [01 问题与起点](#01-问题与起点)
  - [Thumb 混合编码](#01-01-cortex-m-能执行-arm-状态的指令吗) · [UAL 与标志后缀](#01-02-ual-里的-s-后缀和伪指令分别管什么)
- [02 动手与观察](#02-动手与观察)
  - [构建与模拟环境](#02-01-没有开发板怎样准备源码和模拟环境) · [逐指令轨迹](#02-02-逐条单步后应该看到什么轨迹)
- [03 原理与排查](#03-原理与排查)
  - [寄存器与 xPSR](#03-01-通用寄存器和-xpsr-各自看哪里) · [常见报错排查](#03-02-单步卡在首行或报非法指令怎么排查)
- [04 练习与答案](#04-练习与答案)
  - [练习](#04-01-只把减数改为-6四个标志怎么变) · [核对解答](#04-02-核对答案与推导)

## 01 问题与起点

### 01-01 Cortex-M 能执行 ARM 状态的指令吗？

不能。Cortex-M 全系列**只支持 Thumb 指令状态**，完全去掉了传统的 32 位 ARM 状态。

可以把老款全功能 ARM 处理器想成一位精通两套速记法的译员：一套是每条固定 32 位的传统 ARM 编码，另一套是为了省内存设计的精简 Thumb 编码。面向单片机的 Cortex-M 系列为了省面积、降功耗，只保留了 Thumb 这一套。

初学者最容易混淆的地方在于：**CPU 寄存器是 32 位宽**，不等于**每条机器指令都占 4 个字节**。Thumb 支持 **16 位（2 字节）和 32 位（4 字节）混合编码**——简单高频的动作发一条 2 字节短口令就够了，能大幅压缩代码体积；遇到复杂运算或访问高寄存器时，才用 4 字节长口令。你可以先猜一猜：下一章的 `movs r0, #5`、`subs r0, #5` 和 `b done` 三条指令，写进内存后各自占 2 字节还是 4 字节？

不同 Cortex-M 内核能听懂的 Thumb 子集也不完全一样，选指令前先核对目标芯片属于哪一档：

| 内核范围 | 选指令时先确认 |
| --- | --- |
| M0/M0+（Armv6-M） | 常用指令多为 16 位编码，BL 等有 32 位编码 |
| M3（Armv7-M） | 有更丰富的 32 位编码、位域及独占访问 |
| M4/M7（Armv7E-M） | 在 v7-M 基础上增加 DSP 类指令，FPU 能力按实现 |
| M23/M33（Armv8-M） | 分别看 Baseline、Mainline 指令表与实现扩展 |

举个具体例子：16 位短编码里只给寄存器编号留了 3 个比特，最多只能直接点名 `r0`～`r7`（低寄存器）。如果你用 `-mcpu=cortex-m0` 去汇编 `movs r8, #1`，就会因高寄存器及可用编码限制报错失败；而 Cortex-M3 具备对应的 32 位宽编码，就能顺利通过。具体指令支持以 [Arm Cortex-M0 DUI0497](https://developer.arm.com/documentation/dui0497/a/)、[Cortex-M3 DUI0552](https://developer.arm.com/documentation/dui0552/a/) 和 [Arm 内核文档目录](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/cortex-m-resources) 为准。

### 01-02 UAL 里的 S 后缀和伪指令分别管什么？

读第一段源码前，先认清两个最常见的新面孔：**UAL 语法里的 `S` 后缀**，以及**以英文句点开头的伪指令**。

1. **为什么 `movs` 和 `subs` 末尾多了字母 `s`**：**UAL**（Unified Assembler Language，统一汇编语法）要求你明明白白写清“这条指令要不要更新状态标志”。把状态标志想成算盘旁边的四盏指示灯（负、零、进位、溢出）：不带 `s` 只改结果不碰灯；带上 `s` 才会把本次结果的特征亮到灯上，后面的条件跳转才能看灯决定走向。
2. **句点开头的伪指令不是机器码**：像 `.syntax unified`、`.thumb`、`.text`、`.global`、`.thumb_func` 都是写给汇编器和链接器的“后台备注”，本身不会占哪怕 1 字节的机器码。其中 `.thumb_func` 格外重要——它告诉工具链“紧跟着的标号是一个 Thumb 函数入口”，让链接器在填写函数地址时把最低位（bit 0）置 1，这样 CPU 跳过去时才知道要继续保持 Thumb 状态。

[返回篇内目录](#篇内目录)

## 02 动手与观察

### 02-01 没有开发板怎样准备源码和模拟环境？

我们用 GNU 工具链把汇编变成纯机器码，再用 Unicorn 模拟器在电脑里虚拟出一颗 Cortex-M3 内核，每执行一条指令就暂停打印一次现场。

1. 在知识库之外新建一个独立的空练习目录（不要拿知识库目录做实验），把下面的汇编保存为 `run.s`。本线第 02～04 课各建一个独立空目录，只需替换当课的 `run.s`，就能直接复用本节的构建命令和 `step_thumb.py`。第 05 课混编按[当课步骤](05-按AAPCS32混编.md#02-动手与观察)重建两个目标文件并观察栈，第 06 课异常入口使用自己的观察步骤。
2. 在练习目录中依次执行下列 PowerShell 命令：`as` 生成目标文件，`ld` 把代码定在 `0x1000` 并指定入口 `run`，`objdump -d` 核对每条指令的实际地址和编码宽度，`nm -n` 确认 `run` 和 `done` 的地址，`objcopy` 抽出纯代码段 `run.bin`。
3. 把下面的 Python 脚本保存为同目录下的 `step_thumb.py`。如果本机已有 Python 3.12 环境，建议在该目录建一个专用虚拟环境并安装 `unicorn==2.1.4`，再执行 `python step_thumb.py`。这段脚本只用于本路线的普通 Thumb 指令题；第 06 课的中断与异常使用真实异常入口或纸上推演。

保存为 `run.s`：

```asm
    .syntax unified          @ 启用 ARM/Thumb 统一汇编语法
    .thumb                   @ 按 Thumb 指令集编码后续代码
    .text                    @ 放入只读代码段
    .global run              @ 导出入口符号，供链接器 -e run 定位
    .thumb_func              @ 标记 run 为 Thumb 函数入口
run:
    movs r0, #5      @ 先写入确定的数
    subs r0, #5      @ 变为零并更新标志
done:
    b done           @ 供断点观察
```

在练习目录中执行构建命令：

```powershell
arm-none-eabi-as -mcpu=cortex-m3 -mthumb -g -o run.o run.s     # 汇编为带调试信息的目标文件
arm-none-eabi-ld -Ttext=0x1000 -e run -o run.elf run.o         # 把代码段定在 0x1000 并设入口为 run
arm-none-eabi-objdump -d run.elf                               # 反汇编查看每条指令地址与机器码长度
arm-none-eabi-nm -n run.elf                                    # 按地址顺序列出符号表，核对 run 与 done
arm-none-eabi-objcopy -O binary -j .text run.elf run.bin       # 提取纯代码段二进制供模拟器加载
```

保存为 `step_thumb.py` 后，运行 `python step_thumb.py`：

```python
from pathlib import Path
import subprocess

from unicorn import Uc, UC_ARCH_ARM, UC_MODE_MCLASS, UC_MODE_THUMB
from unicorn.arm_const import (
    UC_ARM_REG_PC, UC_ARM_REG_SP, UC_ARM_REG_XPSR, UC_ARM_REG_R0,
    UC_ARM_REG_R1, UC_ARM_REG_R2, UC_ARM_REG_R3,
)

symbols = {}
for line in subprocess.check_output(
    ["arm-none-eabi-nm", "-n", "run.elf"], text=True
).splitlines():
    fields = line.split()
    if len(fields) == 3:
        symbols[fields[2]] = int(fields[0], 16) & ~1  # 清掉 bit 0 的 Thumb 标记，保留真实指令地址

cpu = Uc(UC_ARCH_ARM, UC_MODE_THUMB | UC_MODE_MCLASS)  # 创建 Cortex-M Thumb 模拟器实例
base = 0x1000
cpu.mem_map(base, 0x1000)                              # 映射 4 KB 代码空间
cpu.mem_write(base, Path("run.bin").read_bytes())      # 写入纯机器码
cpu.mem_map(0x20000000, 0x1000)    # 留一页实验 RAM
cpu.reg_write(UC_ARM_REG_SP, 0x20001000)               # 栈顶设在实验 RAM 最高处
registers = (UC_ARM_REG_R0, UC_ARM_REG_R1, UC_ARM_REG_R2, UC_ARM_REG_R3)
for _ in range(100):              # 输错循环也可停止
    pc = cpu.reg_read(UC_ARM_REG_PC) or symbols["run"]  # 首次取 run 地址，后续读当前 PC
    if pc == symbols["done"]:                           # 走到 done 前停住，不执行死循环
        break
    cpu.emu_start(pc | 1, 0, count=1)  # 最低位声明 Thumb 入口
    values = " ".join(f"{cpu.reg_read(reg):08X}" for reg in registers)
    flags = cpu.reg_read(UC_ARM_REG_XPSR) >> 28 & 0xF   # 右移 28 位提取高 4 位 NZCV
    print(f"{pc:04X}: {values} NZCV={flags:04b}")
else:
    raise RuntimeError("100 步内未到 done，请查循环或输入")
```

注意脚本里两处和“最低位（bit 0）”打交道的小细节：读取 `nm` 符号地址时用 `& ~1` 清掉 bit 0，是为了得到 `0x1000`、`0x1004` 这样干净的指令地址用于比较；而调用 `emu_start(pc | 1, ...)` 时把 bit 0 置 1，是因为 ARM 架构规定跳进 Thumb 代码必须把目标地址 bit 0 设为 1。

### 02-02 逐条单步后应该看到什么轨迹？

现在回头核对你在第一章的预测。看一眼 `arm-none-eabi-objdump -d run.elf` 就会发现：`movs r0, #5` 在 `0x1000`，`subs r0, #5` 在 `0x1002`，`done: b done` 在 `0x1004`——三条常用指令全部都是 **16 位短编码**，各占 2 字节！

运行 `python step_thumb.py` 后，每一行日志的格式都是：`刚执行的指令地址: R0 R1 R2 R3 NZCV=四位二进制`。因为脚本只在停到 `done` 前打印，所以你会看到两行输出（前缀分别是 `1000:` 和 `1002:`），预期变化如下：

| 指令 | 预期 |
| --- | --- |
| MOVS | r0=5，N=0、Z=0，C 和 V 保持初值 |
| SUBS | r0=0，N=0、Z=1、C=1、V=0 |
| B done | 调试脚本在执行前停止，PC=0x1004 |

为什么 `subs r0, #5` 把 5 减 5 算成 0 之后，`C` 居然是 **1** 而不是 0？这是 ARM 初学者最容易卡壳的点：在 ARM 硬件里，减法 `A - B` 是靠补码加法 `A + (~B) + 1` 实现的，因此**减法时的 `C = 1` 表示“够减、没有借位”**，**`C = 0` 才表示“不够减、发生了借位”**。5 减 5 刚好够减，没有借位，结果又恰好为 0，所以第二行末尾会亮出 `NZCV=0110`（`N=0, Z=1, C=1, V=0`）。

[返回篇内目录](#篇内目录)

## 03 原理与排查

### 03-01 通用寄存器和 xPSR 各自看哪里？

在 Cortex-M3 里，CPU 内部的常用寄存器分成两类：干活的“抽屉”和报状态的“仪表盘”。

1. **通用与专用角色寄存器**：`R0`～`R12` 是 13 个通用寄存器，日常用来放运算数、地址和临时变量（其中 `R0`～`R7` 叫低寄存器，绝大多数 16 位短指令都能直接用；`R8`～`R12` 叫高寄存器，通常需要 32 位编码或专门的传输指令）。`R13`、`R14`、`R15` 分别承担 `SP`（栈指针）、`LR`（链接寄存器，存函数返回位置）和 `PC`（程序计数器，指着当前指令）三个固定角色。
2. **三合一状态仪表盘 xPSR**：不要把状态寄存器当成黑盒，它只是把三块状态拼在同一个 32 位字里，需要看什么就看对应那一段：
   - **APSR**（应用状态寄存器，高 4 位 bit 31～28）：存放算术逻辑指令更新的四盏灯——**`N`**（Negative，结果的 bit 31 为 1，按有符号看为负）、**`Z`**（Zero，结果全部 32 位为 0）、**`C`**（Carry，无符号加法有进位，或减法无借位）、**`V`**（oVerflow，有符号加减结果超出 32 位有符号范围）。脚本里 `UC_ARM_REG_XPSR >> 28 & 0xF` 取出来的正是它。
   - **IPSR**（中断状态寄存器，低 9 位）：显示当前正在处理几号异常。普通线程代码运行时它是 0，进入中断后它会变成对应的异常号（第 06 课会专门检查它）。
   - **EPSR**（执行状态寄存器）：包含 Thumb 状态位（`T` 位，Cortex-M 正常执行必须保持为 1）等执行状态信息。

看 ST 的 Cortex-M3 具体实现细节时，可对照 [PM0056 Rev 7 第 2、3 章](https://www.st.com/resource/en/programming_manual/pm0056-stm32f10xxx20xxx21xxxl1xxxx-cortexm3-programming-manual-stmicroelectronics.pdf)。

### 03-02 单步卡在首行或报非法指令怎么排查？

日志不对劲时，别急着重装环境，按下面四类症状从第一次偏差查起：

1. **汇编阶段就报错（如高寄存器或指令不支持）**：核对命令行有没有漏写 `-mcpu=cortex-m3 -mthumb`，再看 `run.s` 首行有没有 `.syntax unified`。如果你把目标改成了 `-mcpu=cortex-m0`，要先查 Armv6-M 是否支持该条指令及高寄存器编码。
2. **单步反复打印第一行，或者跑满 100 步报错未到 `done`**：依次检查三处——第一，跑 `arm-none-eabi-nm -n run.elf` 确认符号表里同时存在 `run` 和 `done` 且地址不同；第二，核对链接命令里的 `-Ttext=0x1000 -e run` 与脚本里的 `base = 0x1000` 是否一致；第三，确认改完 `run.s` 后已经完整重跑了 `as`、`ld` 和 `objcopy`，没有拿着旧 `run.bin` 和新 `run.elf` 混跑。
3. **模拟器报非法指令或异常中断**：先查源码里有没有漏掉 `.thumb_func` 和 `.thumb`；再查脚本 `cpu.emu_start(pc | 1, 0, count=1)` 中的 `| 1` 是否被删掉；最后检查取指地址是否落在已映射的 `0x1000`～`0x1FFF` 范围内。
4. **把指令地址和结果看错行**：记住 `step_thumb.py` 打印的行首地址是**刚刚执行完**的那条指令，后面的 `R0`～`R3` 和 `NZCV` 是它**执行之后**的新值，不是执行前的值。先拿 `objdump -d run.elf` 核对每条指令的地址，再逐行对齐。

确认输出只有 `1000` 和 `1002` 两行且 `1002` 行 `R0=00000000`、`NZCV=0110`，就可以做下面的独立练习。

[返回篇内目录](#篇内目录)

## 04 练习与答案

### 04-01 只把减数改为 6，四个标志怎么变？

在第 02 章使用的独立练习目录中，把 `run.s` 的 `subs r0, #5` 改为 `subs r0, #6` 并保存，保留 `movs r0, #5` 和其他所有行不变。

运行前先在纸上写下你的预测：第二条指令 `subs r0, #6` 执行完后，`R0` 的 8 位十六进制值是多少？`N`、`Z`、`C`、`V` 四盏灯分别是 0 还是 1？（回想减法时 `C` 代表有没有借位，以及 `5 - 6 = -1` 在 32 位有符号范围里有没有溢出。）

写完预测后，逐条运行以下命令（每条成功后再执行下一条）：

```powershell
arm-none-eabi-as -mcpu=cortex-m3 -mthumb -g -o run.o run.s     # 用改后的 run.s 重新汇编
arm-none-eabi-ld -Ttext=0x1000 -e run -o run.elf run.o         # 重新链接生成 run.elf
arm-none-eabi-objcopy -O binary -j .text run.elf run.bin       # 导出新机器码 run.bin
python step_thumb.py                                           # 单步模拟并打印日志
```

这会依次更新 `run.o`、`run.elf` 和 `run.bin`。脚本从 `run.elf` 读取符号，从新导出的 `run.bin` 读取指令。观察前缀为 `1002` 那一行的 `R0` 和 `NZCV`，再翻到下一节核对。

### 04-02 核对答案与推导

预期在 `1002` 这一行看到 `R0 = FFFFFFFF`，`NZCV = 1000`（即 `N=1`、`Z=0`、`C=0`、`V=0`）。

逐项推导如下：

1. **数值 `FFFFFFFF`**：5 减 6 等于 `-1`，用 32 位补码保留低 32 位，得到的正是 32 个二进制 1，写成十六进制即 `FFFFFFFF`。
2. **`N = 1`（负）**：结果的最高位（bit 31）是 1，按有符号补码看它是负数，所以 `N` 置 1。
3. **`Z = 0`（非零）**：`FFFFFFFF` 不等于 0，所以 `Z` 为 0。
4. **`C = 0`（发生借位）**：按无符号数看 `5 < 6`，不够减、需要借位；在 ARM 减法规则里“有借位对应 `C = 0`”，所以 `C` 变回 0。
5. **`V = 0`（无有符号溢出）**：在 32 位有符号整数范围内（`-2147483648` 到 `+2147483647`），5 减 6 得到 `-1` 完全装得下，没有发生正负号算反的溢出，所以 `V` 为 0。

复查方法：如果 `1002` 行仍然输出 `00000000` 和 `NZCV=0110`，先检查 `run.s` 是否已经保存，再确认上面四条命令里的 `objcopy` 没有漏跑。后续第 02～04 课各自新建独立空目录即可，不需要回改本目录文件。

[返回篇内目录](#篇内目录)

[本线目录](00-README.md) · [汇编入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

[下一课　02 逐元素计算数组和](02-逐元素计算数组和.md)
