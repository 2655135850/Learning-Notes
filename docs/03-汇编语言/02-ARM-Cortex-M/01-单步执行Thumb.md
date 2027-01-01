# 01 单步执行Thumb

[本线目录](00-README.md) · [汇编入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

把第一段 Thumb 源码变成目标码，再逐指令核对 PC、R0 和 APSR。

用 Cortex-M3（Armv7-M），GNU Arm Binutils 2.44 语法，或更新兼容版。实验将字节装进 CPU 模拟器，不涉及板级入口和外设。用 Python 3.12、Unicorn 2.1.4 可以复现；纸上也可跟踪。

## 篇内目录

- [问题与起点](#01-问题与起点)
  - [Cortex-M 能执行 ARM 状态的指令吗？](#01-01-cortex-m-能执行-arm-状态的指令吗)
- [动手与观察](#02-动手与观察)
  - [没有开发板怎样看到每一步？](#02-01-没有开发板怎样看到每一步)
- [原理与排查](#03-原理与排查)
  - [该看哪个程序状态寄存器？](#03-01-该看哪个程序状态寄存器)
- [练习与答案](#04-练习与答案)
  - [只把减数改为 6，四个标志怎么变？](#04-01-只把减数改为-6四个标志怎么变)

## 01 问题与起点

### 01-01 Cortex-M 能执行 ARM 状态的指令吗？

Cortex-M 只使用 Thumb 指令状态。先猜下面三条指令各占多少字节。Thumb 有 16 位和 32 位编码，CPU 寄存器宽度与某条指令的编码长度是两件事。

| 内核范围 | 选指令时先确认 |
| --- | --- |
| M0/M0+（Armv6-M） | 常用指令多为 16 位编码，BL 等有 32 位编码 |
| M3（Armv7-M） | 有更丰富的 32 位编码、位域及独占访问 |
| M4/M7（Armv7E-M） | 在 v7-M 基础上增加 DSP 类指令，FPU 能力按实现 |
| M23/M33（Armv8-M） | 分别看 Baseline、Mainline 指令表与实现扩展 |

例如用 `-mcpu=cortex-m0` 汇编 `movs r8,#1` 会因高寄存器及可用编码限制失败，而 Cortex-M3 有对应宽编码。具体以 [Arm Cortex-M0 DUI0497](https://developer.arm.com/documentation/dui0497/a/)、[Cortex-M3 DUI0552](https://developer.arm.com/documentation/dui0552/a/) 和 [Arm 内核文档目录](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/cortex-m-resources) 为准。

[返回篇内目录](#篇内目录)

## 02 动手与观察

### 02-01 没有开发板怎样看到每一步？

1. 新建独立空练习目录。保存下面源文件为 `run.s`。本线 02～04 可各建一个独立目录，以当课的 `run.s` 复用下列构建命令和脚本。05 混编按[当课步骤](05-按AAPCS32混编.md#02-动手与观察)重建两个对象并观察栈，06 的异常入口使用自己的观察步骤。
2. 执行下列命令，`objdump` 看指令与地址，`nm` 确认运行入口和 done。
3. 把 Python 脚本也存入该目录。已有 Unicode Python 环境时，可在目录里建专用虚拟环境并装 `unicorn==2.1.4`。脚本把代码放在 `0x1000`，在 done 前停止。

```asm
    .syntax unified
    .thumb
    .text
    .global run
    .thumb_func
run:
    movs r0, #5      @ 先写入确定的数
    subs r0, #5      @ 变为零并更新标志
done:
    b done           @ 供断点观察
```

```powershell
arm-none-eabi-as -mcpu=cortex-m3 -mthumb -g -o run.o run.s
arm-none-eabi-ld -Ttext=0x1000 -e run -o run.elf run.o
arm-none-eabi-objdump -d run.elf
arm-none-eabi-nm -n run.elf
arm-none-eabi-objcopy -O binary -j .text run.elf run.bin
```

保存为 `step_thumb.py`，执行 `python step_thumb.py`。这段脚本只用于本路线的普通 Thumb 指令题；中断课使用真实的异常入口或纸上推演。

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
        symbols[fields[2]] = int(fields[0], 16) & ~1

cpu = Uc(UC_ARCH_ARM, UC_MODE_THUMB | UC_MODE_MCLASS)
base = 0x1000
cpu.mem_map(base, 0x1000)
cpu.mem_write(base, Path("run.bin").read_bytes())
cpu.mem_map(0x20000000, 0x1000)    # 留一页实验 RAM
cpu.reg_write(UC_ARM_REG_SP, 0x20001000)
registers = (UC_ARM_REG_R0, UC_ARM_REG_R1, UC_ARM_REG_R2, UC_ARM_REG_R3)
for _ in range(100):              # 输错循环也可停止
    pc = cpu.reg_read(UC_ARM_REG_PC) or symbols["run"]
    if pc == symbols["done"]:
        break
    cpu.emu_start(pc | 1, 0, count=1)  # 最低位声明 Thumb 入口
    values = " ".join(f"{cpu.reg_read(reg):08X}" for reg in registers)
    flags = cpu.reg_read(UC_ARM_REG_XPSR) >> 28 & 0xF
    print(f"{pc:04X}: {values} NZCV={flags:04b}")
else:
    raise RuntimeError("100 步内未到 done，请查循环或输入")
```

| 指令 | 预期 |
| --- | --- |
| MOVS | r0=5，N=0、Z=0，C 和 V 保持初值 |
| SUBS | r0=0，N=0、Z=1、C=1、V=0 |
| B done | 调试脚本在执行前停止，PC=0x1004 |

[返回篇内目录](#篇内目录)

## 03 原理与排查

### 03-01 该看哪个程序状态寄存器？

R0～R12 为通用寄存器，SP、LR、PC 分别对应 R13～R15 的角色。xPSR 中 APSR 记录算术条件，IPSR 记录当前异常号，EPSR 含 Thumb 状态等执行信息。看模拟日志时前缀地址是刚被执行的位置。单步若重复第一行，先核对符号表、运行入口和返回条件；若遇非法指令，先核对目标、Thumb 标记和取指地址。ST 的 Cortex-M3 实现可对照 [PM0056 Rev 7 第 2、3 章](https://www.st.com/resource/en/programming_manual/pm0056-stm32f10xxx20xxx21xxxl1xxxx-cortexm3-programming-manual-stmicroelectronics.pdf)。

[返回篇内目录](#篇内目录)

## 04 练习与答案

### 04-01 只把减数改为 6，四个标志怎么变？

在第 02 章使用的独立练习目录中，把 `run.s` 的 `subs r0, #5` 改为 `subs r0, #6` 并保存，保留 `movs r0, #5`。先预测第二条指令的结果，再逐条运行以下命令。每条成功后再执行下一条。

```powershell
arm-none-eabi-as -mcpu=cortex-m3 -mthumb -g -o run.o run.s
arm-none-eabi-ld -Ttext=0x1000 -e run -o run.elf run.o
arm-none-eabi-objcopy -O binary -j .text run.elf run.bin
python step_thumb.py
```

这会依次更新 `run.o`、`run.elf` 和 `run.bin`。脚本从 `run.elf` 读取符号，从新导出的 `run.bin` 读取指令。查看 `1002` 那一行的 R0 和 NZCV。

答案　5−6 保存低 32 位得到 `FFFFFFFF`，负、非零、需借位、无有符号溢出，因此 NZCV=1000。

[返回篇内目录](#篇内目录)

[本线目录](00-README.md) · [汇编入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)
