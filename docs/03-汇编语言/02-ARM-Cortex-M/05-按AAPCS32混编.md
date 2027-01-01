# 05 按AAPCS32混编

[本线目录](00-README.md) · [汇编入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

C 代码里写了一句 `add5(2, 3, 5, 7, 11)`，转身交给手写汇编去算总和。前四个整数都能放进 `r0`～`r3`，为什么第五个参数 `11` 不顺手放进 `r4`，而是偏要塞进内存栈里？汇编算完后，又该把结果放在哪里还给 C？

学完本课，你要能让 C 通过标准调用约定传入五个无符号整数给汇编函数，并从调用点亲自验证寄存器参数、栈参数、栈对齐和返回值。本课以 Cortex-M3、GNU as UAL 和 Arm EABI 的基础 **AAPCS32**（参照 2025Q1 规范）为准。动手前建议先读[栈帧与函数返回](../01-通用基础与语法/05-栈帧与函数返回.md)。实训需要 `arm-none-eabi-gcc`（实测 16.2.0）、GNU Arm Binutils（实测 2.47.20260726），以及装有 Unicorn 2.1.4 的 Python 3.12。全部结果在模拟器中核对，未做真机测试。

## 篇内目录

- [01 问题与起点](#01-问题与起点)
  - [传参寄存器与栈槽](#01-01-第五个参数没有-r4-可以放吗) · [混编外壳与函数标记](#01-02-为什么还要写一个汇编外壳去调-c)
- [02 动手与观察](#02-动手与观察)
  - [准备源码与脚本](#02-01-怎样准备混编源码与跟踪脚本) · [跟踪调用点与实测](#02-02-怎样从-c-的调用点跟到汇编入口)
- [03 原理与排查](#03-原理与排查)
  - [压栈偏移与宽参数](#03-01-压栈偏移与宽参数传递有哪些隐蔽坑) · [混编算错排查](#03-02-只在-c-里算错首先看哪条约定)
- [04 练习与答案](#04-练习与答案)
  - [练习](#04-01-如果先压两个寄存器哪里读第五参) · [核对解答](#04-02-核对答案与推导)

## 01 问题与起点

### 01-01 第五个参数没有 R4 可以放吗？

不行！按照 ARM 的跨语言函数调用合同 **AAPCS32**，第 5 个参数必须放进内存栈里，不能放进 `r4`。

可以把 C 编译器和手写汇编想成两家异地协作的团队：只要双方都严格遵守同一份交接规范（AAPCS32），编译出来的目标文件就能严丝合缝地互相调用。你可以先预测一下 `add5(2, 3, 5, 7, 11)` 五个数字各自会落到哪里：

1. **前 4 个 32 位机器字走寄存器 `r0`～`r3`**：`r0 = 2`、`r1 = 3`、`r2 = 5`、`r3 = 7`。
2. **第 5 个及以后的参数上栈**：刚踏进 `add5` 入口的那一刻，第 5 个参数 `11` 就摆在当前栈指针 `SP` 指着的栈顶槽 `[sp]` 里。
3. **为什么不能用 `r4` 传参**：因为合同把通用寄存器划成了“公共草稿区”和“私人保管区”两类，各有各的规矩：

| 寄存器或规则 | 合同归属 | 谁负责保存与怎么用 |
| --- | --- | --- |
| `r0`～`r3`、`r12` | 调用者保存 | 可被被调用函数随意改写；`r0` 还用于带回简单 32 位返回值 |
| `r4`～`r8`、`r10`、`r11`、`SP` | 被调用者保存 | 被调用函数若要改动，必须先压栈保存，返回前原样恢复 |
| `r9` | 平台相关 | 依据具体平台 ABI 约定（裸机常按被调用者保存处理） |
| `SP` 栈对齐 | 公共接口约束 | 跨公共函数接口必须满足 8 字节对齐，运行期间随时满足 4 字节对齐 |

之所以要求跨公开函数调用时 **`SP` 必须 8 字节对齐**（`SP % 8 == 0`），是为了让双字读写指令（如 `LDRD`/`STRD`）和 64 位数据在任何函数里都能安全对齐访问。完整规则见 [AAPCS32 2025Q1 第 6 章](https://github.com/ARM-software/abi-aa/blob/2025Q1/aapcs32/aapcs32.rst)。

### 01-02 为什么还要写一个汇编外壳去调 C？

因为在没有开发板和 C 运行库的独立裸机模拟器里，得有一个明确的“起跑门”和“终点线”。

本课用三段极短的代码串起一条完整调用链：

1. 汇编外壳 `run` 调用 C 函数 `check`。
2. `check` 按 AAPCS32 准备好 5 个参数，调用手写汇编 `add5`。
3. `add5` 算出总和 `28` 放进 `r0` 返回给 `check`。
4. `check` 再加 `1` 得到 `29`，返回到 `done` 停下。

另外注意 `run.s` 里贴在 `add5` 身上的几个伪指令标签：`.global add5` 把名字公开给 C 链接器；`.type add5, %function` 和 `.thumb_func` 告诉工具链这是一个 Thumb 函数（保证生成正确的跳转与 bit 0 标记）；`.size add5, .-add5` 标出函数字节长度，方便反汇编和调试器识别。

[返回篇内目录](#篇内目录)

## 02 动手与观察

### 02-01 怎样准备混编源码与跟踪脚本？

1. 在知识库外新建一个独立空目录，把下面三份源码分别保存为 `check.c`、`run.s` 和 `trace_aapcs.py`。
2. 完整执行下方 PowerShell 构建命令：把 `check.c` 编译为汇编 `check.s` 并汇编为 `check.o`，把 `run.s` 汇编为 `run.o`，一起链接成 `run.elf`，再导出纯机器码 `run.bin`。用 `objdump -dr` 和 `nm -n` 核对函数地址和重定位位置（顺手还可以打开 `check.s`，直接偷看 GCC 编译器是怎么准备 5 个参数和 8 字节栈帧的）。
3. 运行 `python trace_aapcs.py`。后面做第 04 章变体练习修改源码后，同样要完整重跑同一组构建命令，确保 `check.o`、`run.o`、`run.elf` 和 `run.bin` 同步刷新。

保存为 `check.c`：

```c
/* 声明外部手写汇编函数，5 个 32 位无符号参数，返回 32 位无符号和 */
extern unsigned add5(unsigned, unsigned, unsigned, unsigned, unsigned);

unsigned check(void)
{
    return add5(2, 3, 5, 7, 11) + 1u;  /* C 收到结果后再加一 */
}
```

保存为 `run.s`：

```asm
    .syntax unified          @ 启用统一汇编语法
    .thumb                   @ 按 Thumb 指令集编码
    .text                    @ 放入代码段
    .global run              @ 导出入口符号
    .thumb_func              @ 标记 run 为 Thumb 函数
run:
    bl check                 @ 外壳调用 C 函数 check
done:
    b done                   @ 停机观察点

    .global add5             @ 向 C 目标文件公开 add5 符号
    .type add5, %function    @ 声明符号类型为函数
    .thumb_func              @ 标记 add5 为 Thumb 入口
add5:
    adds r0, r0, r1          @ r0 = 参数1 + 参数2
    adds r0, r0, r2          @ r0 += 参数3
    adds r0, r0, r3          @ r0 += 参数4
load_fifth:
    ldr r1, [sp]         @ 未改 SP，直接读取第 5 个参数
    adds r0, r0, r1          @ r0 += 参数5，结果留在 r0 返回
    bx lr                    @ 返回 C 调用方 check
    .size add5, .-add5       @ 记录函数体积供工具链使用
```

保存为 `trace_aapcs.py`。模拟器从 `run` 开始，按 ELF 符号在四个检查点（`add5` 入口、`load_fifth` 取第 5 参处、返回 `check` 续行点、终点 `done`）自动挂钩并断言核对：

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
        symbols[fields[2]] = int(fields[0], 16) & ~1  # 去掉 Thumb 最低位，保留真实指令地址

cpu = Uc(UC_ARCH_ARM, UC_MODE_THUMB | UC_MODE_MCLASS)  # 创建 Cortex-M3 模拟器
cpu.mem_map(0x1000, 0x1000)                            # 映射代码区
cpu.mem_write(0x1000, Path("run.bin").read_bytes())    # 载入混编纯机器码
cpu.mem_map(0x20000000, 0x1000)                        # 映射 4 KB 栈 RAM
stack_top = 0x20001000
cpu.reg_write(UC_ARM_REG_SP, stack_top)                # 初始 SP 满足 8 字节对齐
offset = 8 if "--pushed" in sys.argv[1:] else 0        # 第 04 章压入两寄存器时偏移为 8
observations = {}


def word(address):
    # 按 ARM 小端序从内存读取 4 字节无符号字
    return int.from_bytes(cpu.mem_read(address, 4), "little")


def observe(uc, address, size, data):
    sp = uc.reg_read(UC_ARM_REG_SP)
    if address == symbols["add5"]:
        regs = (UC_ARM_REG_R0, UC_ARM_REG_R1, UC_ARM_REG_R2, UC_ARM_REG_R3)
        args = [uc.reg_read(reg) for reg in regs]
        # 核对前四参、入口 SP 八字节对齐及栈顶第五参
        assert args == [2, 3, 5, 7] and sp % 8 == 0 and word(sp) == 11
        observations["slot"] = sp
        observations["resume"] = uc.reg_read(UC_ARM_REG_LR) & ~1
        print(f"{address:04X} add5: r0-r3={args} SP=0x{sp:08X} [SP]={word(sp)}")
    elif address == symbols["load_fifth"]:
        slot = sp + offset
        # 确认当前读槽地址仍指向入口时的第五参槽
        assert slot == observations["slot"] and word(slot) == 11
        print(f"{address:04X} load: SP=0x{sp:08X} slot=0x{slot:08X} value={word(slot)}")
    elif address == observations.get("resume"):
        value = uc.reg_read(UC_ARM_REG_R0)
        # 返回 check 时 r0 应为 28，SP 应恢复到入口值
        assert value == 28 and sp == observations["slot"]
        observations["returned"] = True
        print(f"{address:04X} check resumes: r0={value} SP=0x{sp:08X}")


cpu.hook_add(UC_HOOK_CODE, observe)
cpu.emu_start(symbols["run"] | 1, symbols["done"], count=100)  # 从 run 起跑至 done 停下
pc = cpu.reg_read(UC_ARM_REG_PC)
sp = cpu.reg_read(UC_ARM_REG_SP)
value = cpu.reg_read(UC_ARM_REG_R0)
assert observations.get("returned") and pc == symbols["done"]
assert value == 29 and sp == stack_top                         # 最终返回 29 且栈完全平衡
print(f"{pc:04X} done: r0={value} SP=0x{sp:08X}")
```

构建及观察命令：

```powershell
arm-none-eabi-gcc -mcpu=cortex-m3 -mthumb -O1 -ffreestanding -g -S check.c -o check.s  # 编译 C 为汇编以便查看传参细节
arm-none-eabi-as -mcpu=cortex-m3 -mthumb -g -o check.o check.s                         # 汇编生成 check.o
arm-none-eabi-as -mcpu=cortex-m3 -mthumb -g -o run.o run.s                             # 汇编生成 run.o
arm-none-eabi-ld -Ttext=0x1000 -e run -o run.elf run.o check.o                         # 链接 C 与汇编目标文件
arm-none-eabi-objdump -dr run.elf                                                      # 反汇编并核对重定位与指令地址
arm-none-eabi-nm -n run.elf                                                            # 查看各符号最终地址
arm-none-eabi-objcopy -O binary -j .text run.elf run.bin                               # 导出纯代码段二进制
python trace_aapcs.py                                                                  # 运行模拟器并验证四个观测点
```

### 02-02 怎样从 C 的调用点跟到汇编入口？

顺着程序运行的四个观测点，一步一步看懂 C 和汇编怎么默契交接：

1. **进入 `add5`（入口地址 `1006`）**：`r0`～`r3` 正好装着 `[2, 3, 5, 7]`。原来起点 `SP` 是 `0x20001000`，`check` 为了保存自己的返回地址、给第 5 个参数腾槽位并且保持 8 字节对齐，把 `SP` 往下减了 16 字节变成 `0x20000FF0`，并把 `11` 放进了 `[0x20000FF0]`。
2. **累加前四项并读取第 5 参（`load_fifth`，`100C`）**：前三条 `adds` 把 `r0` 依次算成 `5`、`10`、`17`。因为本版 `add5` 没有修改 `SP`，`ldr r1, [sp]` 直接从 `0x20000FF0` 取出 `11` 并加到 `r0`，得到 `28`。
3. **返回 `check` 续行点（`1026`）**：`bx lr` 跳回 `check` 里 `bl add5` 的下一条指令。此时 `r0 = 28`，`SP` 原封不动保持 `0x20000FF0`。
4. **回到终点 `done`（`1004`）**：C 代码把 `r0` 加上 `1u` 变成 `29`，收起自己的 16 字节栈帧把 `SP` 恢复回 `0x20001000`，顺利返回 `done`。

原版用 arm-none-eabi-gcc 16.2.0、GNU Arm Binutils 2.47.20260726 和 Unicorn 2.1.4 实测如下。工具版本和选项变化时，以本次反汇编和脚本输出为准。

```text
1006 add5: r0-r3=[2, 3, 5, 7] SP=0x20000FF0 [SP]=11
100C load: SP=0x20000FF0 slot=0x20000FF0 value=11
1026 check resumes: r0=28 SP=0x20000FF0
1004 done: r0=29 SP=0x20001000
```

[返回篇内目录](#篇内目录)

## 03 原理与排查

### 03-01 压栈偏移与宽参数传递有哪些隐蔽坑？

把简单 5 个 `unsigned` 跑通之后，真实混编工程里最容易栽跟头的往往是下面四条扩展规则：

1. **入口一压栈，栈参数的偏移马上变大**：本例 `add5` 是不调用别的函数、也没动 `r4`～`r11` 的叶子函数，所以 `[sp]` 直接就是第 5 参。但只要汇编入口执行了 `push {r4, lr}`，栈向下生长 8 字节，原来第 5 个参数所在内存地址并没有动，它相对新 `SP` 的位置就变成了 `[sp, #8]`！
2. **64 位返回值与 64 位参数的偶数配对**：32 位简单返回值只放 `r0`，但 64 位返回值要占 `r0` 和 `r1`（小端下低字在 `r0`、高字在 `r1`，具体按数据布局解释）。传入 64 位参数时更要注意对齐：AAPCS32 规定 64 位参数必须从**偶数编号的寄存器对**（`r0/r1` 或 `r2/r3`）开始放！例如第 1 参是 32 位放进 `r0`，第 2 参是 64 位时，它不会拆进 `r1/r2`，而是直接跳去用 **`r2/r3`**，把 `r1` 留空！
3. **硬浮点、结构体与 C++ 名字修饰**：在带 FPU 并开启硬浮点 ABI 的工程中，浮点参数会走浮点寄存器；按值传递结构体可能拆进多个寄存器或改由隐藏指针传回；如果调用方是 `.cpp` 源文件，C++ 会对函数名做名字修饰，必须在声明处加 `extern "C"`。遇到这些情形，务必结合当前原型与目标编译选项重新看反汇编确认。
4. **间接跳转与 `INVSTATE` 故障**：如果通过函数指针跳进手写汇编却触发了 `INVSTATE`（非法状态）故障，几乎都是因为汇编入口漏写了 `.thumb_func` 导致函数指针最低位（bit 0）成了 0。排障时顺便查目标内核手册，确认该芯片是否提供对应的故障状态寄存器。

### 03-02 只在 C 里算错，首先看哪条约定？

汇编单测没问题、一接进 C 就算错或崩溃时，按四步排查：

1. **先核对 C 原型与目标文件符号**：对照 `check.c` 里的 `extern` 声明和 `run.s` 的参数个数、位宽是否一致；用 `arm-none-eabi-nm -n run.elf` 确认 `add5` 已被正确导出并链接进同一个 ELF。
2. **再看调用点的真实汇编**：打开生成的 `check.s` 或 `objdump -dr run.elf`，直接检查 C 编译器在 `bl add5` 之前把哪几个参数装进了 `r0`～`r3`、往 `[sp]` 写了什么，别靠猜。
3. **核对被调用者保存寄存器和 `SP` 平衡**：检查汇编函数里有没有顺手改写了 `r4`～`r8`、`r10`、`r11` 却没成对 `push`/`pop`；检查每个返回出口上的 `SP` 是否和入口完全一致且满足 8 字节对齐。
4. **检查第 5 参偏移和旧产物残留**：若入口做过 `push` 或 `sub sp`，核对 `ldr` 偏移是否同步加上了压栈总字节数；每次改完 `run.s` 或 `check.c`，确认已完整重跑构建命令更新了 `run.elf` 和 `run.bin`。

[返回篇内目录](#篇内目录)

## 04 练习与答案

### 04-01 如果先压两个寄存器，哪里读第五参？

在本课独立练习目录中修改 `run.s` 的 `add5` 函数：

1. 在 `add5:` 入口第一行插入 `push {r4, lr}`（模拟需要借用 `r4` 或再调子函数时的标准保存动作）。
2. 把结尾的 `bx lr` 改为 `pop {r4, pc}`。

思考并先写出你的预测：要让最终 `done` 处的返回值依然保持 `29`，且 `trace_aapcs.py` 的全部断言顺利通过，原来 `load_fifth:` 下方的 `ldr r1, [sp]` 必须改成什么？执行到 `load_fifth` 那一刻，`SP` 会变成多少、第 5 个参数 `11` 仍然躺在哪个绝对地址？

改好 `run.s` 后，重跑本课的完整构建命令，只把最后一行运行命令换成 `python trace_aapcs.py --pushed`，再对照下一节核对。

### 04-02 核对答案与推导

需要把 `ldr r1, [sp]` 改成 **`ldr r1, [sp, #8]`**。

逐步推导如下：

1. **入口栈状态**：刚进 `add5` 时，`SP = 0x20000FF0`，C 调用方把第 5 个参数 `11` 存在 `[0x20000FF0]`。
2. **压入两个寄存器让 `SP` 减 8**：Cortex-M 栈向低地址增长。执行 `push {r4, lr}` 会把两个 4 字节寄存器（共 8 字节）压进栈，`SP` 从 `0x20000FF0` 降为 `0x20000FE8`（依旧保持 8 字节对齐），低槽 `0x20000FE8` 存原 `r4`，高槽 `0x20000FEC` 存原 `lr`。
3. **相对新 `SP` 偏移 `+8`**：第 5 个参数依然稳稳躺在 `0x20000FF0`，而 `0x20000FF0 - 0x20000FE8 = 8`，所以必须写 `ldr r1, [sp, #8]` 才能读到 `11`。如果忘了加 `#8`，`ldr r1, [sp]` 会错把刚压进去的原 `r4` 当成第 5 个参数读走！
4. **对称出栈返回**：结尾 `pop {r4, pc}` 一次性恢复 `r4`、把刚才保存的原 `lr` 装回 `pc` 返回 `check`，并自动把 `SP` 加回 8 恢复为 `0x20000FF0`。

用同一工具链重建变体后实测如下。取参指令处的 SP 已减 8，参数槽的地址仍是 `0x20000FF0`。

```text
1006 add5: r0-r3=[2, 3, 5, 7] SP=0x20000FF0 [SP]=11
100E load: SP=0x20000FE8 slot=0x20000FF0 value=11
1028 check resumes: r0=28 SP=0x20000FF0
1004 done: r0=29 SP=0x20001000
```

[返回篇内目录](#篇内目录)

[本线目录](00-README.md) · [汇编入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

[上一课　04 带边界检查的查表](04-带边界检查的查表.md) · [下一课　06 异常入口与中断返回](06-异常入口与中断返回.md)
