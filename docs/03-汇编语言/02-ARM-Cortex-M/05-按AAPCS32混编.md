# 05 按AAPCS32混编

[本线目录](00-README.md) · [汇编入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

使 C 传入五个整数给汇编，并从调用点验证寄存器、栈参数和返回值。

以 Cortex-M3、GNU as UAL、Arm EABI 的基础 AAPCS32 为例，参照 2025Q1。先读[栈帧与函数返回](../01-通用基础与语法/05-栈帧与函数返回.md)。实训需 arm-none-eabi-gcc、GNU Arm Binutils，以及装有 Unicorn 2.1.4 的 Python 3.12。

## 篇内目录

- [问题与起点](#01-问题与起点)
  - [第五个参数没有 R4 可以放吗？](#01-01-第五个参数没有-r4-可以放吗)
- [动手与观察](#02-动手与观察)
  - [怎样从 C 的调用点跟到汇编入口？](#02-01-怎样从-c-的调用点跟到汇编入口)
- [原理与排查](#03-原理与排查)
  - [只在 C 里算错，首先看哪条约定？](#03-01-只在-c-里算错首先看哪条约定)
- [练习与答案](#04-练习与答案)
  - [如果先压两个寄存器，哪里读第五参？](#04-01-如果先压两个寄存器哪里读第五参)

## 01 问题与起点

### 01-01 第五个参数没有 R4 可以放吗？

先预测 `add5(2,3,5,7,11)` 的传参位置。前四个机器字用 r0～r3，第五个从入口 SP 所指的栈槽读取。r0～r3、r12 是可被调用者改写的寄存器。r4～r8、r10、r11、SP 由被调用者保持，r9 依据平台约定。公共接口 SP 应为八字节对齐，随时满足四字节对齐。见 [AAPCS32 2025Q1 第 6 章](https://github.com/ARM-software/abi-aa/blob/2025Q1/aapcs32/aapcs32.rst)。

[返回篇内目录](#篇内目录)

## 02 动手与观察

### 02-01 怎样从 C 的调用点跟到汇编入口？

1. 在独立空目录保存下方三个文件。外壳 run 调用 C 的 check，check 再调用手写的 add5。done 是停止位置。
2. 完整执行构建命令，从当前 `check.c` 生成 `check.o`，把它与当前 `run.o` 重链成 `run.elf`，并从这个 ELF 导出新的 `run.bin`。用反汇编和符号表对照观察地址。
3. 运行本课的 Python 脚本，观察 add5 入口的 SP 和栈首字、取参地址、返回 check 的位置和 done。变体修改后再运行同一组构建命令。

```c
extern unsigned add5(unsigned, unsigned, unsigned, unsigned, unsigned);

unsigned check(void)
{
    return add5(2, 3, 5, 7, 11) + 1u;  /* C 收到结果后再加一 */
}
```

```asm
    .syntax unified
    .thumb
    .text
    .global run
    .thumb_func
run:
    bl check
done:
    b done

    .global add5
    .type add5, %function
    .thumb_func
add5:
    adds r0, r0, r1
    adds r0, r0, r2
    adds r0, r0, r3
load_fifth:
    ldr r1, [sp]         @ 未改 SP，直接读取第 5 个参数
    adds r0, r0, r1
    bx lr
    .size add5, .-add5
```

保存为 `trace_aapcs.py`。模拟器从 `run` 开始，按 ELF 中的符号定位指令。

```python
import subprocess
import sys
from pathlib import Path

from unicorn import Uc, UC_ARCH_ARM, UC_MODE_MCLASS, UC_MODE_THUMB, UC_HOOK_CODE
from unicorn.arm_const import (
    UC_ARM_REG_LR, UC_ARM_REG_PC, UC_ARM_REG_R0, UC_ARM_REG_R1,
    UC_ARM_REG_R2, UC_ARM_REG_R3, UC_ARM_REG_SP,
)

symbols = {}
for line in subprocess.check_output(
    ["arm-none-eabi-nm", "-n", "run.elf"], text=True
).splitlines():
    fields = line.split()
    if len(fields) == 3:
        symbols[fields[2]] = int(fields[0], 16) & ~1

cpu = Uc(UC_ARCH_ARM, UC_MODE_THUMB | UC_MODE_MCLASS)
cpu.mem_map(0x1000, 0x1000)
cpu.mem_write(0x1000, Path("run.bin").read_bytes())
cpu.mem_map(0x20000000, 0x1000)
stack_top = 0x20001000
cpu.reg_write(UC_ARM_REG_SP, stack_top)
offset = 8 if "--pushed" in sys.argv[1:] else 0
observations = {}


def word(address):
    return int.from_bytes(cpu.mem_read(address, 4), "little")


def observe(uc, address, size, data):
    sp = uc.reg_read(UC_ARM_REG_SP)
    if address == symbols["add5"]:
        regs = (UC_ARM_REG_R0, UC_ARM_REG_R1, UC_ARM_REG_R2, UC_ARM_REG_R3)
        args = [uc.reg_read(reg) for reg in regs]
        assert args == [2, 3, 5, 7] and sp % 8 == 0 and word(sp) == 11
        observations["slot"] = sp
        observations["resume"] = uc.reg_read(UC_ARM_REG_LR) & ~1
        print(f"{address:04X} add5: r0-r3={args} SP=0x{sp:08X} [SP]={word(sp)}")
    elif address == symbols["load_fifth"]:
        slot = sp + offset
        assert slot == observations["slot"] and word(slot) == 11
        print(f"{address:04X} load: SP=0x{sp:08X} slot=0x{slot:08X} value={word(slot)}")
    elif address == observations.get("resume"):
        value = uc.reg_read(UC_ARM_REG_R0)
        assert value == 28 and sp == observations["slot"]
        observations["returned"] = True
        print(f"{address:04X} check resumes: r0={value} SP=0x{sp:08X}")


cpu.hook_add(UC_HOOK_CODE, observe)
cpu.emu_start(symbols["run"] | 1, symbols["done"], count=100)
pc = cpu.reg_read(UC_ARM_REG_PC)
sp = cpu.reg_read(UC_ARM_REG_SP)
value = cpu.reg_read(UC_ARM_REG_R0)
assert observations.get("returned") and pc == symbols["done"]
assert value == 29 and sp == stack_top
print(f"{pc:04X} done: r0={value} SP=0x{sp:08X}")
```

构建及观察命令。

```powershell
arm-none-eabi-gcc -mcpu=cortex-m3 -mthumb -O1 -ffreestanding -g -S check.c -o check.s
arm-none-eabi-as -mcpu=cortex-m3 -mthumb -g -o check.o check.s
arm-none-eabi-as -mcpu=cortex-m3 -mthumb -g -o run.o run.s
arm-none-eabi-ld -Ttext=0x1000 -e run -o run.elf run.o check.o
arm-none-eabi-objdump -dr run.elf
arm-none-eabi-nm -n run.elf
arm-none-eabi-objcopy -O binary -j .text run.elf run.bin
python trace_aapcs.py
```

观察时先找 add5 入口的 2、3、5、7。前三条 ADDS 的 r0 依次为 5、10、17。LDR 从栈取 11，加到 r0 后用 BX LR 返回 check。C 再加一并回到 done。两个版本的实测记录见下文。

原版用 arm-none-eabi-gcc 16.2.0、GNU Arm Binutils 2.47.20260726 和 Unicorn 2.1.4 实测如下。工具版本和选项变化时，以本次反汇编和脚本输出为准。

```text
1006 add5: r0-r3=[2, 3, 5, 7] SP=0x20000FF0 [SP]=11
100C load: SP=0x20000FF0 slot=0x20000FF0 value=11
1026 check resumes: r0=28 SP=0x20000FF0
1004 done: r0=29 SP=0x20001000
```

[返回篇内目录](#篇内目录)

## 03 原理与排查

### 03-01 只在 C 里算错，首先看哪条约定？

比对 C 原型、目标文件符号和调用前寄存器。若汇编入口执行 `push {r4,lr}`，第 5 个参数的位置应按新 SP 加 8。只用 r0 的简单返回值与 64 位返回（r0/r1，按数据布局解释）不同。64 位参数需偶数编号寄存器对。例如首参为 32 位、次参为 64 位时，次参可用 r2/r3，r1 留空。编译器硬浮点规则、栈传递结构和 C++ 名字修饰要按当前原型与目标选项重新核对。间接跳转遇 INVSTATE 时对照 Thumb 函数标记与指针位 0，并查该内核是否提供相应故障寄存器。

[返回篇内目录](#篇内目录)

## 04 练习与答案

### 04-01 如果先压两个寄存器，哪里读第五参？

在 add5 开头插入 `push {r4,lr}`，结尾改成 `pop {r4,pc}`。要让返回值保持 29，原 LDR 怎样改？改好后重跑本课的完整构建命令，将最后一行换成 `python trace_aapcs.py --pushed`。

答案　改成 `ldr r1,[sp,#8]`。两个槽占 8 字节，入口 SP 比当前 SP 大 8。POP 恢复 r4、返回 PC 和 SP。

用同一工具链重建变体后实测如下。取参指令处的 SP 已减 8，参数槽的地址仍是 `0x20000FF0`。

```text
1006 add5: r0-r3=[2, 3, 5, 7] SP=0x20000FF0 [SP]=11
100E load: SP=0x20000FE8 slot=0x20000FF0 value=11
1028 check resumes: r0=28 SP=0x20000FF0
1004 done: r0=29 SP=0x20001000
```

[返回篇内目录](#篇内目录)

[本线目录](00-README.md) · [汇编入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)
