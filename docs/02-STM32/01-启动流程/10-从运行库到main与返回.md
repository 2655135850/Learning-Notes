# 10 从运行库到 main 与返回

[专题目录](00-README.md) · [STM32 入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

调试器已经停在 `__main`，为什么你写的第一行还没运行？先预测在这一刻看 `g_baud`，能不能要求它已经等于 115200。

本课要根据实际调用链判断应用接手的位置，并说清 main 返回后 PC 去哪。以 STM32F103C8T6、Keil MDK 5 传统 ARMASM 配 Arm C 库与 ST CMSIS Device F1 v4.3.3 GCC 模板配常见 newlib 为例。先会读 [07 的地址清单](07-用链接脚本核对加载与运行地址.md)和 [08 的两个循环](08-跟踪GNU的复制与清零.md)，以下可用纸笔核对。

## 篇内目录

- [01 找到应用接手的时刻](#01-找到应用接手的时刻)
  - [调用顺序](#01-01-两条路径在哪一步分开) · [库边界](#01-02-勾选-microlib-后为什么看不到回调) · [构造函数](#01-03-怎么知道是哪个初始化函数拦住了-main)
- [02 跟到 main 的第一条和最后一条](#02-跟到-main-的第一条和最后一条)
  - [内存](#02-01-怎样确认运行库做完了该做的事) · [返回](#02-02-执行-return-会回到复位之前吗)
- [03 做一次交叉预测](#03-做一次交叉预测)
  - [练习](#03-01-同一行早期赋值两边都会丢失吗) · [推导](#03-02-为什么先后顺序足以解释差异)

## 01 找到应用接手的时刻

### 01-01 两条路径在哪一步分开？

硬件只经复位向量进入 `Reset_Handler`。后面的动作由实际链接的启动代码和库决定。对照 [ARMASM](https://github.com/STMicroelectronics/cmsis-device-f1/blob/v4.3.3/Source/Templates/arm/startup_stm32f103xb.s) 和 [GNU](https://github.com/STMicroelectronics/cmsis-device-f1/blob/v4.3.3/Source/Templates/gcc/startup_stm32f103xb.s) 两份文件，按列从上往下读。

| 次序 | 本例 ARMASM | 本例 GNU |
| --- | --- | --- |
| 1 | 调 `SystemInit` 并返回 | 搬 `.data` |
| 2 | 跳入 `__main` | 清 `.bss` |
| 3 | 分散加载与清零 | 调 `SystemInit` 并返回 |
| 4 | 运行库入口与所需初始化 | 调 `__libc_init_array` |
| 5 | 库调用 main | `bl main` |

对左列，在 `__main` 刚入口时还不能要求 `g_baud` 有效。常见的 `__scatterload` 按链接器提供的源、目标、长度和处理方式工作。能看到的动作可能是 `__scatterload_copy`、解压和 `__scatterload_zeroinit`。之后 `__rt_entry` 等负责堆栈、库和必要的构造初始化。库版本、优化及 MicroLIB 可能改变内部符号。参阅 [Arm 对加载和运行库职责的说明](https://developer.arm.com/community/arm-community-blogs/b/tools-software-ides-blog/posts/building-an-elf-image-for-an-armv8-fixed-virtual-platform-2065554406)。

对右列，在 `SystemInit` 入口就应完成两个循环。按 [newlib 的 init.c](https://github.com/mirror/newlib-cygwin/blob/master/newlib/libc/misc/init.c) 读 `__libc_init_array`，它可遍历 `.preinit_array`，按配置调用 `_init`，再遍历 `.init_array`。这些数组保存函数指针，C++ 全局对象的构造可能发生在这里。别把复制和清零再算一次。

### 01-02 勾选 MicroLIB 后为什么看不到回调？

传统 ARMASM 模板按构建时的条件汇编只保留一支。`:DEF:` 检查指定名字是否已定义。下段放在栈、堆定义和代码段之后，按本例双区模型节选。

```asm
        ALIGN
        IF :DEF:__MICROLIB
        EXPORT __initial_sp       ; 精简库直接使用边界
        EXPORT __heap_base
        EXPORT __heap_limit
        ELSE
        IMPORT __use_two_region_memory
        EXPORT __user_initial_stackheap
__user_initial_stackheap
        LDR R0, =Heap_Mem               ; 堆起点
        LDR R1, =(Stack_Mem+Stack_Size) ; 空栈指针
        LDR R2, =(Heap_Mem+Heap_Size)   ; 堆上界
        LDR R3, =Stack_Mem              ; 栈下界
        BX  LR
        ALIGN
        ENDIF
        END
```

按 [04 课布局 A](04-从栈顶核算堆栈边界.md)，预期标准库双区回调若被 `__user_setup_stackheap` 等调用，返回前依次得到以下四个数。

```text
R0 = 0x20000060
R1 = 0x20000660
R2 = 0x20000260
R3 = 0x20000260
```

最后两个值相等，因为堆上界正好接栈下界。这个接口有专门的寄存器约定。MicroLIB 分支则导出三个符号，不应强求回调存在。查 Target 的 Use MicroLIB、实际汇编选项和 map，确认选到哪一支。该阶段与硬件最初从向量装入 MSP 的时刻不同。

### 01-03 怎么知道是哪个初始化函数拦住了 main？

假设 `.init_array` 起点 `0x08001000`，终点 `0x08001008`，里面按顺序存 `0x08000381` 和 `0x080003C1`，两处均为本例可执行函数入口指针。

1. 用大小除以 4，得到两个调用。按 Thumb 入口规则，断在 `0x08000380` 和 `0x080003C0`。
2. 若只到第一处，查它是否返回。若卡在依赖外设的等待，检查该外设是否直到 main 才初始化。若两处都返回，再查运行库回到谁、是否调用 main。
3. 若本应有构造而数组为空，查实际链接脚本的边界符号、排序与 `KEEP`，以及含构造函数的对象是否进入镜像。纯 C 工程没有此类函数也可能正常。

这是独立纸上例子。[练习 B](08-跟踪GNU的复制与清零.md)中的库函数只是替身，没有这两项。

[返回篇内目录](#篇内目录)

## 02 跟到 main 的第一条和最后一条

### 02-01 怎样确认运行库做完了该做的事？

假设没有构造函数或其他代码提前改动变量。先断在 main 首条指令，再断在下列 C 赋值后。源行可能已经越过函数序言，必要时看反汇编。

```c
g_baud = 9600;  /* 仅写运行时变量，观察 SRAM */
```

预期 Flash 在 `0x08001240` 始终保存 `00 C2 01 00`，SRAM 的 `0x20000000` 从 `00 C2 01 00` 变成 `80 25 00 00`。`g_rx_buf` 的 64 个零不会因这个赋值改变。正常重新复位并走完初始化，再到 main 又是 115200。

如果读到别的值，在初始化结束和 main 之间加断点，或对实际 SRAM 地址设写观察点。先证明哪个时刻发生改变，再判断是漏搬、后续构造改写，还是看错镜像。

### 02-02 执行 return 会回到复位之前吗？

裸机复位没有供应用返回的原调用者。常驻固件通常在主循环工作。若程序允许 main 返回，先看调用它的那条指令。

练习 B 的反汇编节选如下。这里的 `main` 是演示替身，整个函数不调用别人。

```asm
    bl main        @ 位于 0x08000172，指令长四字节
after_main:
    bx lr          @ 位于 0x08000176
```

1. `bl` 记下 `LR = 0x08000177`，PC 到 `0x08000190`。替身写完 9600 后用 `bx lr` 返回。
2. 这时 `PC = 0x08000176`，LR 没变，该处再执行 `bx lr` 又回到自己。看起来“停住了”，但 main 已经执行完。
3. 真正的 main 可能调用其他函数，最后把栈里的返回地址直接弹进 PC，此时 LR 可能是别的值。若返回处仍为 `bx lr`，它会按当时 LR 跳转，甚至引发故障。必须同时核对返回指令、PC、LR。

Keil 的 `BX R0` 把控制权交给库，main 返回后的处理取决于库的退出路径，可能停在循环或请求调试器服务。若断在 `BKPT 0xAB`，按[半主机排查](13-定位main之前的启动故障.md#02-从最后一个断点缩小范围)看调用栈。不要把 GNU 样本的结局套过去。

[返回篇内目录](#篇内目录)

## 03 做一次交叉预测

### 03-01 同一行早期赋值两边都会丢失吗？

设独立变量 `g_reason` 在普通清零区，`SystemInit` 末尾写 1，此后除启动清零外无人再写。比较上述两列在 main 入口的结果。另设 GNU 的 `bl main` 后面是位于 `0x08000200` 的 `bx lr`，main 为不改 LR 的叶函数，预测返回点。

### 03-02 为什么先后顺序足以解释差异？

左列先写 1 随后被清零，main 读到 0。右列清零在先，随后写入的 1 可以保留到 main。另题的 LR 为 `0x08000201`，返回后在 `0x08000200` 自跳。若叶函数条件不成立，回到反汇编重新核实 LR。

[返回篇内目录](#篇内目录) · [专题目录](00-README.md) · [STM32 入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

[上一课　在 SystemInit 核对时钟](09-在SystemInit核对时钟.md) · [下一课　从中断号追到处理函数与返回](11-从中断号追到处理函数与返回.md)
