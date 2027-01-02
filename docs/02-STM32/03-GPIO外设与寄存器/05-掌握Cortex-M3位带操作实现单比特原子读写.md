# 05 掌握 Cortex-M3 位带操作实现单比特原子读写

[专题目录](00-README.md) · [STM32 入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

学过 8051 单片机的同学都很怀念 `sbit LED = P1^0; LED = 0;` 这种指哪打哪的爽快语法；在 STM32F103 的很多项目代码里，你也一定会见到极其相似的 **`PCout(13) = 0;`** 或 **`if (PAin(0) == 0)`**！先猜一猜：Cortex-M3 是一颗 32 位 RISC 处理器，根本没有 8051 的位寻址指令，那 `PCout(13) = 0` 底层究竟往哪一个神奇的地址写了数，凭什么能做到像 `BSRR` 一样**单条指令、不干扰同组其他 15 只脚**？

这一课的目标是：彻底搞懂 ARM Cortex-M3（PM0056）标志性的 **位带操作（Bit-Band）**硬件映射原理，亲手推导出别名地址换算公式并化简成位运算宏，写出 `PAout`/`PAin`/`PCout`/`PCin` 宏定义，并把 **`ODR`、`BSRR`、位带操作**三者的速度、原子性与跨系列移植边界彻底对比清楚。学习前需完成[第 04 课 ODR 与 BSRR 原子操作](04-输出控制ODR与BSRR原子及多脚同步.md)。

## 篇内目录

- [01 什么是位带？为什么一个字节能膨胀成八个 32 位字](#01-什么是位带为什么一个字节能膨胀成八个-32-位字)
  - [两块位带区间](#01-01-stm32f103-里哪两块地址支持位带操作) · [别名公式推导](#01-02-一步步推出任意寄存器任意一位的别名地址)
- [02 用 C 指针宏封装 PAout、PAin 与原子性原理](#02-用-c-指针宏封装-paoutpain-与原子性原理)
  - [经典位带宏写法](#02-01-pcout13--0-背后到底展开成了什么-c-代码) · [三类写法横向对比](#02-02-odrbsrr-和位带到底该选哪一个跨芯片能用吗)
- [03 用标准 C 核验位带别名地址与读写映射模拟](#03-用标准-c-核验位带别名地址与读写映射模拟)
  - [地址换算验证代码](#03-01-怎样用代码核对-gpioc-odr-第-13-位的精确别名门牌)
- [04 独立手算两只引脚的位带别名地址并判断移植性](#04-独立手算两只引脚的位带别名地址并判断移植性)
  - [练习](#04-01-算出-gpioa-idr0-和-gpiob-odr5-的别名地址) · [核对解答](#04-02-核对答案与推导)

## 01 什么是位带？为什么一个字节能膨胀成八个 32 位字

### 01-01 STM32F103 里哪两块地址支持位带操作？

**位带（Bit-Band）**是 Cortex-M3 内核在总线上玩的一手“空间换便利”绝活：既然 32 位地址空间高达 4 GiB、空闲门牌多得用不完，硬件工程师干脆划出两块 **32 MiB 的“位带别名区（Bit-Band Alias）”**，把原本 **1 MiB 位带区（Bit-Band Region）** 里的**每一个 bit**，都单独膨胀映射成别名区里的**一整个 32 位字（4 字节）**！

- 原本 1 字节有 8 个 bit -> 膨胀后在别名区占据 `8 × 4 = 32` 字节。
- 原本 1 MiB 区域 -> 膨胀后刚好占满 `1 MiB × 32 = 32 MiB` 别名区。

核对 [stm32f103xb.h](../../../resources/STM32F103C8T6/assets/stm32f103xb.h) 中的 `SRAM_BB_BASE` 与 `PERIPH_BB_BASE` 常量，STM32F103 支持位带的两块区间如下：

| 区域类型 | 位带原区（1 MiB） | 位带别名区（32 MiB） | 覆盖的实际资源 |
| --- | --- | --- | --- |
| **SRAM 位带** | `0x20000000`～`0x200FFFFF` | `0x22000000`～`0x23FFFFFF` | STM32F103C8T6 全部 20 KiB 片内 SRAM 均落在此区内！ |
| **外设位带** | `0x40000000`～`0x400FFFFF` | `0x42000000`～`0x43FFFFFF` | 涵盖 APB1、APB2（含全部 `GPIOA`～`GPIOD`、`AFIO`）与 `RCC` 等绝大多数外设！ |

当你往某个 bit 对应的别名地址写入 **`0x00000001`**（只看最低位 LSB）时，Cortex-M3 总线硬件会在底层**原子锁定该总线周期**，把原地址里对应的那 1 个 bit 置 `1`，**其他 31 个 bit 原封不动**；写入 **`0x00000000`** 就把那 1 个 bit 清 `0`；读取该别名地址，直接返回 **`0` 或 `1`**，连移位和按位与都省了！

### 01-02 一步步推出任意寄存器任意一位的别名地址

公式一点也不玄乎，按小学生算房间号的思路三步推出（以**外设区**为例，`alias_base = 0x42000000`）：

1. 先算目标字节距离外设区起点 `0x40000000` 偏移了多少字节：`byte_offset = addr - 0x40000000`（等价于 `addr & 0x000FFFFF`）。
2. 因为每 1 个原字节在别名区膨胀成 `32` 字节（`8 bit × 4 字节`），所以该字节的第 0 位在别名区的偏移是 `byte_offset × 32`（即 `byte_offset << 5`）。
3. 再往后数 `bit_number` 个 32 位字（每个占 `4` 字节），加上 `bit_number × 4`（即 `bit_number << 2`）。

合起来就是 PM0056 官方手册里的标准公式：

```text
通用公式：
  alias_addr = alias_base + (byte_offset * 32) + (bit_number * 4)

同时兼容 SRAM(0x2000xxxx -> 0x22xxxxxx) 与 外设(0x400xxxxx -> 0x42xxxxxx) 的统一位运算宏：
  alias_addr = (addr & 0xF0000000) + 0x02000000 + ((addr & 0x000FFFFF) << 5) + (bit << 2)
```

立刻代入 **`GPIOC->ODR`（`0x4001100C`）的第 13 位（`PC13`）** 手算验算一遍：
- `addr & 0xF0000000 + 0x02000000` = `0x42000000`
- `byte_offset` = `0x0001100C`
- `byte_offset << 5`（乘 32，十六进制乘 `0x20`）= `0x00220180`
- `bit << 2`（`13 × 4 = 52`）= `0x00000034`
- 相加：`0x42000000 + 0x00220180 + 0x00000034` = **`0x422201B4`**！

也就是说，往地址 `0x422201B4` 写 `0`，硬件就会精准、原子地把 `GPIOC->ODR` 的 bit 13 清 `0`！

[返回篇内目录](#篇内目录)

## 02 用 C 指针宏封装 PAout、PAin 与原子性原理

### 02-01 PCout(13) = 0 背后到底展开成了什么 C 代码？

只要把上面推出来的公式写成 4 行 C 宏，你就亲手造出了国内 STM32F1 教材里随处可见的 `PAout` / `PAin` / `PCout` 神器：

```c
/* STM32F103 Cortex-M3 经典位带操作宏（基址与偏移核对自 stm32f103xb.h） */
#include <stdint.h>

/* 1. 算别名地址并解引用为可读可写的 volatile uint32_t 左值 */
#define BITBAND_ADDR(addr, bit) \
    (((addr) & 0xF0000000UL) + 0x02000000UL + (((addr) & 0x000FFFFFUL) << 5) + ((bit) << 2))
#define MEM_ADDR(addr)          (*(volatile uint32_t *)(addr))
#define BIT_ADDR(addr, bit)     MEM_ADDR(BITBAND_ADDR((addr), (bit)))

/* 2. 各 GPIO 端口的 ODR(偏移 0x0C) 与 IDR(偏移 0x08) 绝对地址 */
#define GPIOA_ODR_ADDR  (0x40010800UL + 0x0CUL) /* 0x4001080C */
#define GPIOB_ODR_ADDR  (0x40010C00UL + 0x0CUL) /* 0x40010C0C */
#define GPIOC_ODR_ADDR  (0x40011000UL + 0x0CUL) /* 0x4001100C */

#define GPIOA_IDR_ADDR  (0x40010800UL + 0x08UL) /* 0x40010808 */
#define GPIOB_IDR_ADDR  (0x40010C00UL + 0x08UL) /* 0x40010C08 */
#define GPIOC_IDR_ADDR  (0x40011000UL + 0x08UL) /* 0x40011008 */

/* 3. 单比特原子读写快捷宏（n 范围 0 ~ 15） */
#define PAout(n)   BIT_ADDR(GPIOA_ODR_ADDR, (n))
#define PAin(n)    BIT_ADDR(GPIOA_IDR_ADDR, (n))
#define PBout(n)   BIT_ADDR(GPIOB_ODR_ADDR, (n))
#define PBin(n)    BIT_ADDR(GPIOB_IDR_ADDR, (n))
#define PCout(n)   BIT_ADDR(GPIOC_ODR_ADDR, (n))
#define PCin(n)    BIT_ADDR(GPIOC_IDR_ADDR, (n))
```

当你写下 `PCout(13) = 0;` 时，预处理阶段编译器直接把整串常量折叠算死为 `(*(volatile uint32_t *)0x422201B4UL) = 0;`，运行期零算术开销！而读 `if (PAin(0) == 0U)` 更是直接返回精确的 `0` 或 `1`，连 `!= 0U` 的位掩码陷阱都一并省去了！

**特别留心一条原子性细节**：写 `PCout(13) = 0;` 或 `PCout(13) = 1;` 是总线级原子操作；但如果你写 `PCout(13) = !PCout(13);`（翻转），CPU 仍然要先读一次再取反写回——如果其他中断改的是 `PC14` 则完全安全（因为硬件写别名地址只动 bit 13），但如果有两个上下文同时翻转**同一只 `PC13`**，仍需注意同步。

### 02-02 ODR、BSRR 和位带到底该选哪一个？跨芯片能用吗？

学会了全部三种操作方式，一定要清楚它们的**边界与工程选型**，不要迷信某一种：

| 操作方式 | 原子性 | 单次改多只脚 | 代码写法特点 | 跨芯片系列移植性 |
| --- | --- | --- | --- | --- |
| **`ODR` 直接赋值或按位改** | 按位改**非原子**（中断易踩踏） | 适合全端口重写，局部改不安全 | `ODR` 读改写 | 全系列通用 |
| **`BSRR` 置位/清零** | **天生原子**（单条写指令） | **极强！**一条指令同步改多脚 | `GPIOC->BSRR = 1UL << 29` | **STM32 全家桶 100% 通用（F0/F1/F4/G0/H7）** |
| **Cortex-M3 位带** | **总线级原子**（仅单 bit） | 一次只能改 1 个 bit | `PCout(13) = 0`（极简洁） | **受限！Cortex-M0/M0+（F0/G0）和 Cortex-M7（F7/H7）均不支持硬件位带** |

因此，资深工程师的选型非常清晰：
- **写通用底层驱动库或考虑未来迁移到 STM32G0 / H7**：首选 **`BSRR`**，又快又原子还全系列通吃！
- **在 F1 / F4 专属项目写软件模拟时序**（如模拟 SPI、单总线 DS18B20）或快速读写 SRAM 布尔标志：使用**位带操作**非常简洁直观。

[返回篇内目录](#篇内目录)

## 03 用标准 C 核验位带别名地址与读写映射模拟

### 03-01 怎样用代码核对 GPIOC->ODR 第 13 位的精确别名门牌？

下面这段标准 C99 程序同时核验多个外设与 SRAM 位带别名地址，并在内存中模拟“向别名地址写 `0`/`1` 自动翻转原字节对应比特”的行为：

```c
/* 标准 C99 校验：核对 STM32F103 位带别名公式并模拟单比特原子翻转 */
#include <stdint.h>
#include <stdio.h>

#define BITBAND_ADDR(addr, bit) \
    (((addr) & 0xF0000000UL) + 0x02000000UL + (((addr) & 0x000FFFFFUL) << 5) + ((bit) << 2))

/* 模拟硬件位带引擎：根据别名地址反推原字节偏移与 bit 号并执行单比特写入 */
static void sim_bitband_write(uint32_t *base_word_reg, uint32_t reg_addr, uint32_t alias_addr, uint32_t val)
{
    uint32_t alias_base  = (reg_addr & 0xF0000000UL) + 0x02000000UL;
    uint32_t bit_index   = (alias_addr - alias_base - ((reg_addr & 0x000FFFFFUL) << 5)) >> 2;
    if ((val & 0x1UL) != 0U) {
        *base_word_reg |= (1UL << bit_index);
    } else {
        *base_word_reg &= ~(1UL << bit_index);
    }
}

int main(void)
{
    uint32_t pc13_odr_alias = BITBAND_ADDR(0x4001100CUL, 13U); /* GPIOC->ODR bit 13 */
    uint32_t pa0_idr_alias  = BITBAND_ADDR(0x40010808UL,  0U); /* GPIOA->IDR bit 0  */
    uint32_t sram_bit3      = BITBAND_ADDR(0x20000100UL,  3U); /* SRAM 0x20000100 bit 3 */

    uint32_t sim_gpioc_odr = 0x00000000UL;
    sim_bitband_write(&sim_gpioc_odr, 0x4001100CUL, pc13_odr_alias, 1UL);
    uint32_t after_set = sim_gpioc_odr;
    sim_bitband_write(&sim_gpioc_odr, 0x4001100CUL, pc13_odr_alias, 0UL);
    uint32_t after_clr = sim_gpioc_odr;

    printf("PCout(13) alias   = 0x%08lX\n", (unsigned long)pc13_odr_alias);
    printf("PAin(0)   alias   = 0x%08lX\n", (unsigned long)pa0_idr_alias);
    printf("SRAM bit3 alias   = 0x%08lX\n", (unsigned long)sram_bit3);
    printf("Sim GPIOC->ODR: set->0x%08lX, clr->0x%08lX\n",
           (unsigned long)after_set, (unsigned long)after_clr);
    return 0;
}
```

实测输出（本机 w64devkit GCC 16.2.0 以 `-std=c99` 编译运行验证）：

```text
PCout(13) alias   = 0x422201B4
PAin(0)   alias   = 0x42210100
SRAM bit3 alias   = 0x2200200C
Sim GPIOC->ODR: set->0x00002000, clr->0x00000000
```

[返回篇内目录](#篇内目录)

## 04 独立手算两只引脚的位带别名地址并判断移植性

### 04-01 算出 GPIOA->IDR0 和 GPIOB->ODR5 的别名地址？

请纯纸笔完成以下两题：

1. 已知 `GPIOB_BASE = 0x40010C00`，`ODR` 偏移 `0x0C`。请用公式一步步算出 `PBout(5)`（即 `GPIOB->ODR` 的 bit 5）对应的十六进制位带别名地址。
2. 某项目在 STM32F103C8T6 上全部采用 `PAout(n)` / `PBout(n)` 宏驱动指示灯，现在公司决定把主控芯片升级到 Cortex-M7 内核的 STM32H743（或降本换到 Cortex-M0+ 内核的 STM32G030）。把这份位带宏原封不动搬过去会发生什么？如果一开始就想让驱动轻松跨芯片迁移，应该把底层输出改用哪个寄存器实现？

### 04-02 核对答案与推导

1. **`PBout(5)` 别名地址推导**：
   - `GPIOB->ODR` 绝对地址：`0x40010C00 + 0x0C = 0x40010C0C`。
   - 相对外设区起点 `0x40000000` 的字节偏移：`0x00010C0C`。
   - 左移 5 位（乘 `0x20`）：`0x00010C0C × 0x20 = 0x00218180`。
   - `bit = 5`，左移 2 位（乘 4）：`5 × 4 = 20 = 0x14`。
   - 最终别名地址：`0x42000000 + 0x00218180 + 0x00000014` = **`0x42218194`**。
2. **跨芯片迁移结果与正确选型**：
   - Cortex-M0/M0+ 和 Cortex-M7 内核**取消了硬件位带机制**，把 `0x42xxxxxx` 别名地址搬到 STM32G0 或 STM32H7 上一读写就会立刻触发总线硬故障（`HardFault`）！
   - 若追求跨系列可移植且同样具备中断原子安全性，底层统一采用 **`GPIOx->BSRR`** 封装输出宏或内联函数（第 09 课会完整展示工程化封装方式）。

[返回篇内目录](#篇内目录) · [专题目录](00-README.md) · [STM32 入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

[上一课　输出控制 ODR、BSRR 原子及多脚同步](04-输出控制ODR与BSRR原子及多脚同步.md) · [下一课　输入检测 IDR、上下拉原理与电平读取陷阱](06-输入检测IDR上下拉原理与电平读取陷阱.md)
