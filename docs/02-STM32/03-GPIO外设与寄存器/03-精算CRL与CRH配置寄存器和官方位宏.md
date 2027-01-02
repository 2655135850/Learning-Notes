# 03 精算 CRL 与 CRH 配置寄存器和官方位宏

[专题目录](00-README.md) · [STM32 入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

搞懂了 8 种模式的内部开关，接下来就要把它们准确写进芯片的 `CRL` 和 `CRH` 寄存器里。初学者在这里最容易翻两类车：第一，直接写 `GPIOC->CRH |= (0x2UL << 20);`，结果推挽输出诡异地变成了开漏输出；第二，要一口气配置同端口的 4 只引脚时，写了四遍冗长重复的移位，还经常把 `CRL` 和 `CRH` 搞混。先猜一猜：如果同时配置 `PA0`～`PA3` 四只脚为推挽 50 MHz，最少用几条寄存器赋值就能干净利落地一次写完？

这一课的目标是：三秒算出任意引脚在 `CRL`/`CRH` 里的精确 4 位槽，彻底剖清“复位值 `0x44444444` 上直接按位或变开漏”的位运算过程，掌握**单条语句批量配置同端口多只引脚**的掩码技巧，并熟练对照**裸移位写法**与官方 [stm32f103xb.h](../../../resources/STM32F103C8T6/assets/stm32f103xb.h) 的标准位宏写法。学习前需完成[第 02 课 GPIO 内部结构与八种模式](02-拆解GPIO内部电路结构与八种工作模式.md)。

## 篇内目录

- [01 精准定位 CRL 与 CRH 的 4 位槽与先清后写铁律](#01-精准定位-crl-与-crh-的-4-位槽与先清后写铁律)
  - [槽位速算规则](#01-01-怎样三秒算出任意引脚归哪个寄存器占哪几位) · [推挽变开漏剖析](#01-02-为什么直接按位或配置-crh反而把推挽变成了开漏)
- [02 批量配置多只引脚与官方 CMSIS 位宏对照](#02-批量配置多只引脚与官方-cmsis-位宏对照)
  - [多脚一次写完](#02-01-怎样用一条语句同时配置同一端口的多只引脚) · [裸移位对照官网宏](#02-02-stm32f103xbh-里的-mode13_1-和-cnf13-怎么拼着写)
- [03 用标准 C 模拟单脚、多脚批量配置与错误对比](#03-用标准-c-模拟单脚多脚批量配置与错误对比)
  - [通用编码模拟](#03-01-怎样封装通用配置函数并验收每位十六进制变化)
- [04 独立完成单脚与多脚批量寄存器编码计算](#04-独立完成单脚与多脚批量寄存器编码计算)
  - [练习](#04-01-批量配置-pa0pa3-并单配-pb10-和-pc13) · [核对解答](#04-02-核对答案与推导)

## 01 精准定位 CRL 与 CRH 的 4 位槽与先清后写铁律

### 01-01 怎样三秒算出任意引脚归哪个寄存器、占哪几位？

每个引脚占 4 个配置位（高 2 位 `CNF[1:0]` + 低 2 位 `MODE[1:0]`），一个 32 位寄存器正好切出 8 个槽位（每槽刚好对应 **1 个十六进制数字**，看内存窗极爽！）：

- **引脚 `0`～`7` 归 `CRL`（偏移 `0x00`）**：起始位 `shift = pin × 4`，十六进制位置是从右往左数第 `pin + 1` 位。
- **引脚 `8`～`15` 归 `CRH`（偏移 `0x04`）**：起始位 `shift = (pin - 8) × 4`，十六进制位置是从右往左数第 `pin - 7` 位。

把全部 16 只脚的槽位与 4 位编码速查浓缩在一张对照表里：

| `CRL` 引脚 | `CRH` 引脚 | 寄存器位区间 | 移位量 `shift` | 清零掩码 `~(0xFUL << shift)` |
| --- | --- | --- | --- | --- |
| Pin 0 | Pin 8 | bit 3:0 | `0` | `~0x0000000FUL` |
| Pin 1 | Pin 9 | bit 7:4 | `4` | `~0x000000F0UL` |
| Pin 2 | Pin 10 | bit 11:8 | `8` | `~0x00000F00UL` |
| Pin 3 | Pin 11 | bit 15:12 | `12` | `~0x0000F000UL` |
| Pin 4 | Pin 12 | bit 19:16 | `16` | `~0x000F0000UL` |
| Pin 5 | Pin 13 | bit 23:20 | `20` | `~0x00F00000UL` |
| Pin 6 | Pin 14 | bit 27:24 | `24` | `~0x0F000000UL` |
| Pin 7 | Pin 15 | bit 31:28 | `28` | `~0xF0000000UL` |

常用 4 位十六进制编码口诀（记住这 6 个覆盖 95% 场景）：
- `0x0`：模拟输入 / 未用脚省电
- `0x4`：浮空输入（上电默认）
- `0x8`：上拉/下拉输入（需配 `ODR`）
- `0x2` / `0x3`：通用推挽 `2 MHz` / `50 MHz`
- `0x6` / `0x7`：通用开漏 `2 MHz` / `50 MHz`
- `0xB` / `0xF`：复用推挽 `50 MHz` / 复用开漏 `50 MHz`

### 01-02 为什么直接按位或配置 CRH，反而把推挽变成了开漏？

开启端口时钟后，`CRL` 和 `CRH` 的出厂复位值不是全 `0`，而是 **`0x44444444`**——每个槽位都装着二进制 **`0100`**（浮空输入，`CNF = 01, MODE = 00`）。

把 bit 23:20（`PC13`）原值 `0100` 和目标推挽 2 MHz `0010` 逐位对齐就能瞬间看穿翻车过程：

```text
复位原值 (0x4):   0 1 0 0  (CNF=01, MODE=00 -> 浮空输入)
直接或入 (0x2): | 0 0 1 0  (想写 CNF=00, MODE=10)
错误结果 (0x6): = 0 1 1 0  (CNF=01 旧位没清掉！变成通用开漏输出 2 MHz！)
```

如果把这颗变成开漏的引脚拿去推高电平有效的负载，写 `1` 时上管 P-MOS 断开呈高阻浮空，电压根本升不起来！

正确铁律——**凡改写多位寄存器字段，永远“先按位与取反掩码清零，再按位或写入新值”**：

```c
/* 先清掉 bit 23:20 的旧值 0100，再或入 0010，精准得 0x44244444 */
GPIOC->CRH = (GPIOC->CRH & ~(0xFUL << 20)) | (0x2UL << 20);
```

[返回篇内目录](#篇内目录)

## 02 批量配置多只引脚与官方 CMSIS 位宏对照

### 02-01 怎样用一条语句同时配置同一端口的多只引脚？

回答开篇猜想：**只要同属 `CRL`（或同属 `CRH`），哪怕同时配置 8 只引脚，也只需要一条读-清-写语句！**

做法非常直观——把需要改动的那几个槽位的 `0xF` 合并成一张**总清零掩码**，把各自的新编码合并成一个**总新值**：

```c
/* 一条语句同时把 PA0~PA3（bit 15:0）全部配成通用推挽输出 50 MHz（每槽 0x3） */
/* 同步保留 PA4~PA7（高 16 位 bit 31:16）原配置纹丝不动 */
GPIOA->CRL = (GPIOA->CRL & ~0x0000FFFFUL) | 0x00003333UL;
```

这样做既比拆成四条语句少做三次冗余的 `volatile` 总线读写（代码更小更快），又保证同组 4 只引脚在**同一个总线写周期内同步切换模式**，不会出现半途状态不一致！

### 02-02 stm32f103xb.h 里的 MODE13_1 和 CNF13 怎么拼着写？

当你打开团队代码或 ST 官方例程，会看到完全不写 `<< 20` 而是用 [stm32f103xb.h](../../../resources/STM32F103C8T6/assets/stm32f103xb.h) 官方宏的写法。理解官方命名规则后，你会发现它可读性极高：

- **整个 2 位字段掩码**（清零时用）：`GPIO_CRH_CNF13`（`0x3UL << 22`）与 `GPIO_CRH_MODE13`（`0x3UL << 20`），两者按位或就是整个 4 位清零掩码！
- **单个 bit 宏**（置 `1` 时用）：后缀 `_0` 代表该 2 位字段的**低位（bit 0）**，后缀 `_1` 代表该 2 位字段的**高位（bit 1）**：
  - `MODE13 = 01`（10 MHz）-> `GPIO_CRH_MODE13_0`
  - `MODE13 = 10`（2 MHz） -> `GPIO_CRH_MODE13_1`
  - `MODE13 = 11`（50 MHz）-> `GPIO_CRH_MODE13`（或 `MODE13_0 | MODE13_1`）
  - `CNF13  = 00`（推挽）   -> `0U`（清零后不用再或）
  - `CNF13  = 01`（开漏）   -> `GPIO_CRH_CNF13_0`
  - `CNF13  = 10`（复用推挽/上下拉输入）-> `GPIO_CRH_CNF13_1`

对比下面两种完全等价的 `PC13`（通用推挽 2 MHz）配置语句，它们编译后产生的机器码一字不差：

```c
/* 写法 A：裸移位掩码（直观看清位区间与 4 位编码） */
GPIOC->CRH = (GPIOC->CRH & ~(0xFUL << 20)) | (0x2UL << 20);

/* 写法 B：官方 stm32f103xb.h 位宏（自解释极强，不用肉眼数偏移） */
GPIOC->CRH = (GPIOC->CRH & ~(GPIO_CRH_CNF13 | GPIO_CRH_MODE13)) | GPIO_CRH_MODE13_1;
```

再举一个官方宏配置 `PA9`（串口 `USART1_TX`，复用推挽 50 MHz：`CNF9 = 10, MODE9 = 11`）的例子：

```c
/* PA9：清掉 CNF9+MODE9，写入 CNF9_1 (10) 与 MODE9 (11) -> 等价于 0xBUL << 4 */
GPIOA->CRH = (GPIOA->CRH & ~(GPIO_CRH_CNF9 | GPIO_CRH_MODE9))
           | (GPIO_CRH_CNF9_1 | GPIO_CRH_MODE9);
```

[返回篇内目录](#篇内目录)

## 03 用标准 C 模拟单脚、多脚批量配置与错误对比

### 03-01 怎样封装通用配置函数并验收每位十六进制变化？

下面这段标准 C99 程序封装了支持**任意单脚**与**任意 16 位引脚掩码批量配置**的通用配置函数（自动拆分低 8 脚写入 `CRL`、高 8 脚写入 `CRH`），并在本机核验直接按位或翻车值与批量配置后的精确十六进制值：

```c
/* 标准 C99 验证：单脚与多脚批量配置 CRL/CRH，对比直接按位或与先清后写 */
#include <stdint.h>
#include <stdio.h>

#define CFG_ANALOG        0x0U
#define CFG_FLOATING      0x4U
#define CFG_PULL_IN       0x8U
#define CFG_OUT_PP_2MHZ   0x2U
#define CFG_OUT_PP_50MHZ  0x3U
#define CFG_AF_PP_50MHZ   0xBU

typedef struct {
    uint32_t CRL;
    uint32_t CRH;
} SimPortCR;

/* 一次按 16 位 pin_mask 批量配置同一端口上的任意多只引脚为同一种 4 位模式 */
static void sim_config_pins(SimPortCR *p, uint16_t pin_mask, uint32_t cfg4)
{
    uint32_t crl_clear = 0UL, crl_set = 0UL;
    uint32_t crh_clear = 0UL, crh_set = 0UL;

    for (uint8_t pin = 0U; pin < 16U; pin++) {
        if ((pin_mask & (1U << pin)) == 0U) {
            continue;
        }
        uint32_t shift = (uint32_t)(pin & 0x7U) * 4U;
        if (pin < 8U) {
            crl_clear |= (0xFUL << shift);
            crl_set   |= ((cfg4 & 0xFUL) << shift);
        } else {
            crh_clear |= (0xFUL << shift);
            crh_set   |= ((cfg4 & 0xFUL) << shift);
        }
    }
    if (crl_clear != 0UL) {
        p->CRL = (p->CRL & ~crl_clear) | crl_set;
    }
    if (crh_clear != 0UL) {
        p->CRH = (p->CRH & ~crh_clear) | crh_set;
    }
}

int main(void)
{
    SimPortCR port_c = { 0x44444444UL, 0x44444444UL };
    SimPortCR port_a = { 0x44444444UL, 0x44444444UL };

    /* 1. 复现不先清零直接按位或的错误结果 */
    uint32_t buggy_crh = port_c.CRH | (CFG_OUT_PP_2MHZ << 20);

    /* 2. 单脚配置 PC13 为通用推挽 2 MHz */
    sim_config_pins(&port_c, (uint16_t)(1U << 13), CFG_OUT_PP_2MHZ);

    /* 3. 批量配置 PA0~PA3 为通用推挽 50 MHz，并同时配置 PA9 为复用推挽 50 MHz */
    sim_config_pins(&port_a, 0x000FU, CFG_OUT_PP_50MHZ);
    sim_config_pins(&port_a, (uint16_t)(1U << 9), CFG_AF_PP_50MHZ);

    printf("Buggy  GPIOC->CRH = 0x%08lX (0x6 Open-Drain!)\n", (unsigned long)buggy_crh);
    printf("Proper GPIOC->CRH = 0x%08lX (PC13=0x2)\n", (unsigned long)port_c.CRH);
    printf("Batch  GPIOA->CRL = 0x%08lX (PA0~PA3=0x3)\n", (unsigned long)port_a.CRL);
    printf("Single GPIOA->CRH = 0x%08lX (PA9=0xB)\n", (unsigned long)port_a.CRH);
    return 0;
}
```

实测输出（本机 w64devkit GCC 16.2.0 以 `-std=c99` 编译运行验证）：

```text
Buggy  GPIOC->CRH = 0x44644444 (0x6 Open-Drain!)
Proper GPIOC->CRH = 0x44244444 (PC13=0x2)
Batch  GPIOA->CRL = 0x44443333 (PA0~PA3=0x3)
Single GPIOA->CRH = 0x444444B4 (PA9=0xB)
```

细看 `sim_config_pins` 的巧妙之处：即使你传入跨越 `CRL` 和 `CRH` 的掩码（例如 `0x03C0` 同时选了 `Pin 6, 7, 8, 9`），循环会先在 CPU 寄存器里把 `CRL` 和 `CRH` 各自的清零与置位掩码攒好，最后对硬件寄存器各只执行**最多一次**先清后写！

[返回篇内目录](#篇内目录)

## 04 独立完成单脚与多脚批量寄存器编码计算

### 04-01 批量配置 PA0～PA3 并单配 PB10 和 PC13？

假设 `GPIOA`、`GPIOB`、`GPIOC` 时钟已开启，且全部 `CRL`/`CRH` 当前值为复位默认值 `0x44444444`。请纯纸笔完成以下三题：

1. 用**一条 C 语句**把 `PA4`、`PA5`、`PA6`、`PA7` 四只脚同时配成**模拟输入**（省电/ADC），且不改动 `PA0`～`PA3`。写出该语句及执行后 `GPIOA->CRL` 的十六进制值。
2. 把 `PB10` 和 `PB11`（硬件 I2C2 的 `SCL` 与 `SDA`）用**一条 C 语句**同时配成**复用开漏输出 50 MHz**。请写出对应的位区间、语句，以及执行后 `GPIOB->CRH` 的十六进制值。
3. 某同事用官方宏写了一句配置 `PA1` 为“上下拉输入（`CNF1 = 10, MODE1 = 00`）”的代码：`GPIOA->CRL |= GPIO_CRL_CNF1_1;`（没有先清零）。在复位值 `0x44444444` 的前提下，`PA1` 实际被配成了哪一个 4 位十六进制编码？查阅手册它到底对应什么模式？

### 04-02 核对答案与推导

1. **批量配 `PA4`～`PA7` 为模拟输入（`0x0`）**：
   - `PA4`～`PA7` 位于 `GPIOA->CRL` 的高 16 位（bit 31:16），编码全 `0`。
   - 语句：`GPIOA->CRL &= ~0xFFFF0000UL;`（或 `(GPIOA->CRL & ~0xFFFF0000UL) | 0x00000000UL`）。
   - 执行后 `GPIOA->CRL` 变为 **`0x00004444`**。
2. **批量配 `PB10`、`PB11` 为复用开漏 50 MHz（`0xF`）**：
   - `PB10` 占 `GPIOB->CRH` 的 bit 11:8，`PB11` 占 bit 15:12，合计 **bit 15:8**（掩码 `0x0000FF00UL`）。
   - 语句：`GPIOB->CRH = (GPIOB->CRH & ~0x0000FF00UL) | 0x0000FF00UL;`（因新值全 `1`，此处 `GPIOB->CRH |= 0x0000FF00UL;` 巧合下结果相同，但养成统一先清后写习惯更安全）。
   - 执行后 `GPIOB->CRH` 变为 **`0x4444FF44`**。
3. **未清旧位直接 `|= GPIO_CRL_CNF1_1` 落入了保留非法编码 `0xC`！**
   - 复位原值 `0x4` 是二进制 `0100`（`CNF1 = 01`）；`GPIO_CRL_CNF1_1` 是 `1000`（`CNF1 = 10`）。
   - 直接按位或得到 `0100 | 1000 = 1100`（十六进制 **`0xC`**，即 `CNF1 = 11, MODE1 = 00`）！
   - 查阅 RM0008 表 20：输入模式下 `CNF = 11` 属于**保留未定义状态（Reserved）**！这是除“推挽变开漏”之外另一大隐蔽后果，再次证明**先清后写**绝对不能偷懒。

[返回篇内目录](#篇内目录) · [专题目录](00-README.md) · [STM32 入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

[上一课　拆解 GPIO 内部电路结构与八种工作模式](02-拆解GPIO内部电路结构与八种工作模式.md) · [下一课　输出控制 ODR、BSRR 原子及多脚同步](04-输出控制ODR与BSRR原子及多脚同步.md)
