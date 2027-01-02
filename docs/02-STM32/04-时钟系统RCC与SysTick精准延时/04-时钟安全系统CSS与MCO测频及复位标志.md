# 04 时钟安全系统 CSS、MCO 测频与复位标志

[专题目录](00-README.md) · [STM32 入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

设备在实验室好好的，一发到现场运行却出现两件头疼事：第一，机器剧烈震动把外部 8 MHz 晶振震脱焊了，怎么才能让芯片**不停机死锁**、第一时间切换备用时钟并拉响报警？第二，设备每隔几小时莫名重启一次，既没连调试器又没留日志，**开机第一行代码怎么分辨上次重启到底是因为断电、按复位键、看门狗咬死还是软件复位**？

这一课的目标是：掌握 `RCC` 的三项工业级保命与诊断工具——启用 **CSS（时钟安全系统）** 应对晶振停振、配置 **`PA8` 的 MCO 引脚**把内部时钟引出来用示波器亲眼测频，以及在开机时读取并清除 **`RCC->CSR` 六枚复位标志位**定位重启元凶。学习前需完成[第 03 课总线分频与定时器倍频](03-精通AHB与APB与ADC分频及定时器倍频规则.md)。

## 篇内目录

- [01 时钟安全系统 CSS 与 MCO 引脚实测内部时钟](#01-时钟安全系统-css-与-mco-引脚实测内部时钟)
  - [CSS 失效切换与 NMI](#01-01-晶振运行中途停振时css-怎样保命并通知软件) · [MCO 输出到 PA8](#01-02-怎么把片内-72-mhz-时钟送到-pa8-去测频)
- [02 读取 RCC->CSR 一眼揪出上次重启的真正元凶](#02-读取-rcc-csr-一眼揪出上次重启的真正元凶)
  - [六枚复位标志与清除](#02-01-为什么上电时-porrstf-和-pinrstf-常常同时为-1)
- [03 用标准 C 实现复位原因解码器与 MCO 频率校验](#03-用标准-c-实现复位原因解码器与-mco-频率校验)
  - [解码器验证代码](#03-01-怎样在开机第一秒精准判别全部六种复位来源)
- [04 独立分析 MCO 测频波形失真与复位标志残留](#04-独立分析-mco-测频波形失真与复位标志残留)
  - [练习](#04-01-直接输出-72-mhz-与忘写-rmvf-各会出什么问题) · [核对解答](#04-02-核对答案与推导)

## 01 时钟安全系统 CSS 与 MCO 引脚实测内部时钟

### 01-01 晶振运行中途停振时，CSS 怎样保命并通知软件？

第 02 课我们处理了“开机那一刻晶振没起振”的超时回退；可如果设备正常运行三个月后，晶振突然被静电打停或跌落脱焊怎么办？靠 `RCC->CR` 的 bit 19 **`CSSON`（Clock Security System，时钟安全系统）**！

只要你在 HSE 稳定后把 `RCC->CR |= RCC_CR_CSSON;` 打开，硬件内部就多了一位 24 小时盯梢的安保员。一旦外部 HSE 停振，硬件在微秒级自动完成四步救场：

1. **自动切回备用时钟**：硬件立刻把系统时钟源 `SYSCLK` 切回内部 `8 MHz HSI`，让 CPU 绝不死机。
2. **自动关停故障链路**：自动关闭 `HSEON`；如果 `PLL` 当时正吃着 `HSE`，硬件也一并关闭 `PLLON`。
3. **拉高故障标志**：把 **`RCC->CIR`（偏移 `0x08`）的 bit 7 `CSSF`** 置 `1`。
4. **立刻触发不可屏蔽中断 NMI**：无论全局中断有没有打开，CPU 都会强制跳进 `NMI_Handler()`！

在 `NMI_Handler()` 里必须做一件至关重要的事——**向 `RCC->CIR` 的 bit 23 `CSSC` 写 `1` 清除 `CSSF` 标志**，否则退出 `NMI_Handler` 后芯片会因为标志仍挂着而无限重进 NMI！

```c
/* 晶振运行中途停振时的 NMI 应急处理骨架（位宏核对自 stm32f103xb.h） */
void NMI_Handler(void)
{
    if ((RCC->CIR & RCC_CIR_CSSF) != 0U) {
        RCC->CIR |= RCC_CIR_CSSC; /* 必须向 CSSC(bit 23) 写 1 清除 CSSF，防死循环！ */
        /* 此处记录故障标志、降级关闭高精度外设或点亮硬件告警灯 */
    }
}
```

### 01-02 怎么把片内 72 MHz 时钟送到 PA8 去测频？

口说无凭，怎么向同事证明你的芯片此刻真的跑在 `72.000 MHz` 而不是 `8 MHz`？STM32F103 在 **`PA8`** 引脚上设计了 **MCO（Microcontroller Clock Output，微控制器时钟输出）** 功能，可以直接把片内时钟方波送到 `PA8` 给示波器或逻辑分析仪量！

核对 [stm32f103xb.h](../../../resources/STM32F103C8T6/assets/stm32f103xb.h) 中的 `RCC->CFGR` bit 26:24 **`MCO[2:0]`**：

| `MCO[2:0]` 编码 | 官方宏名 | 输出到 `PA8` 的时钟 | 72 MHz 工程下的实测预期频率 |
| --- | --- | --- | --- |
| `0xx` | `RCC_CFGR_MCO_NOCLOCK` | 关闭输出（复位默认） | 无方波 |
| `100` | `RCC_CFGR_MCO_SYSCLK` | 直接输出 `SYSCLK` | **注意超限！**见下方提示 |
| `101` | `RCC_CFGR_MCO_HSI` | 内部 `HSI` | 约 `8 MHz` |
| `110` | `RCC_CFGR_MCO_HSE` | 外部 `HSE` | 精确 `8 MHz` |
| **`111`** | **`RCC_CFGR_MCO_PLLCLK_DIV2`** | **`PLLCLK ÷ 2`** | **精确 `36 MHz`（最推荐测 72 MHz PLL！）** |

牢记一条硬件上限提示（RM0008 第 7.3.2 节）：**STM32F103 GPIO 引脚的最高输出速度是 `50 MHz`**！如果系统跑 `72 MHz` 却选 `100` 直接输出 `SYSCLK`，方波会超过 `PA8` 的 50 MHz 极限严重畸变。正确验证法是选 **`111`（`PLLCLK ÷ 2`）**，在 `PA8` 量到干净的 **`36.000 MHz`** 方波，反乘 2 就 100% 坐实了 `PLLCLK = 72 MHz`！

开启 MCO 只需两步（先配 `PA8` 为复用推挽 50 MHz，再改 `CFGR`）：

```c
/* 将 PLLCLK/2 (36 MHz) 输出到 PA8 供示波器实测 */
RCC->APB2ENR |= RCC_APB2ENR_IOPAEN;
GPIOA->CRH    = (GPIOA->CRH & ~(0xFUL << 0)) | (0xBUL << 0); /* PA8: 复用推挽 50 MHz */
RCC->CFGR     = (RCC->CFGR  & ~RCC_CFGR_MCO) | RCC_CFGR_MCO_PLLCLK_DIV2;
```

[返回篇内目录](#篇内目录)

## 02 读取 RCC->CSR 一眼揪出上次重启的真正元凶

### 02-01 为什么上电时 PORRSTF 和 PINRSTF 常常同时为 1？

STM32F103 在 **`RCC->CSR`（控制/状态寄存器，偏移 `0x24`，绝对地址 `0x40021024`）** 的高 6 位（bit 31:26）专门记录了芯片**历次复位的硬件黑匣子证据**：

| 位号 | 官方宏名 | 十六进制值 | 对应的真实复位来源 |
| --- | --- | --- | --- |
| bit 26 | `RCC_CSR_PINRSTF` | `0x04000000` | 外部 `NRST` 引脚被拉低（按复位键或上电电容拉低） |
| bit 27 | `RCC_CSR_PORRSTF` | `0x08000000` | 上电复位 / 掉电欠压复位（POR/PDR，插电或供电瞬间跌坑） |
| bit 28 | `RCC_CSR_SFTRSTF` | `0x10000000` | 软件主动复位（调用 `NVIC_SystemReset()`） |
| bit 29 | `RCC_CSR_IWDGRSTF` | `0x20000000` | **独立看门狗（IWDG）超时咬死**（程序卡死没按时喂狗！） |
| bit 30 | `RCC_CSR_WWDGRSTF` | `0x40000000` | 窗口看门狗（WWDG）违规复位 |
| bit 31 | `RCC_CSR_LPWRRSTF` | `0x80000000` | 非法低功耗管理复位 |

使用这份黑匣子时，有两个老手必知的细节：
1. **上电瞬间 `PORRSTF` 与 `PINRSTF` 会同时置 `1`**：因为刚插电时外部 `NRST` 引脚上的复位电容也会短暂拉低 `NRST`，所以软件判断复位原因时，**必须把具体复位标志排在 `PINRSTF` 之前优先判断**（依次查 `IWDGRSTF`、`WWDGRSTF`、`SFTRSTF`、`PORRSTF`）！只有当其他特定标志都是 `0`、唯独 `PINRSTF == 1` 时，才判为“纯手动按复位键”。
2. **读完必须立刻写 `RMVF`（bit 24，`0x01000000`）清零全部标志！**这些复位标志在下次**非掉电复位**时不会自动清零，而是会**一直粘连累加**！假如你早上插了一次电（`PORRSTF = 1`）却忘了写 `RCC->CSR |= RCC_CSR_RMVF;`，下午程序卡死被看门狗重启后，黑匣子里就会同时挂着 `PORRSTF` 和 `IWDGRSTF` 两个标志，让你误判成断电！

[返回篇内目录](#篇内目录)

## 03 用标准 C 实现复位原因解码器与 MCO 频率校验

### 03-01 怎样在开机第一秒精准判别全部六种复位来源？

下面这段标准 C99 程序实现了按合理优先级判别 `RCC->CSR` 的开机复位解码函数（并演示读取后立刻置位 `RMVF` 清标），同时附带 `MCO` 输出频率与 50 MHz 引脚极限核验：

```c
/* 标准 C99 验证：RCC->CSR 复位黑匣子优先级解码 + RMVF 清除模拟 + MCO 50 MHz 上限校验 */
#include <stdbool.h>
#include <stdint.h>
#include <stdio.h>

#define CSR_RMVF      (1UL << 24)
#define CSR_PINRSTF   (1UL << 26)
#define CSR_PORRSTF   (1UL << 27)
#define CSR_SFTRSTF   (1UL << 28)
#define CSR_IWDGRSTF  (1UL << 29)
#define CSR_WWDGRSTF  (1UL << 30)
#define CSR_LPWRRSTF  (1UL << 31)
#define CSR_ALL_FLAGS (0xFC000000UL)

static const char *decode_and_clear_reset(uint32_t *csr_reg)
{
    uint32_t flags = *csr_reg;
    const char *cause = "UNKNOWN";

    /* 优先识别具体故障与软件/上电复位，最后才把孤立 PINRSTF 判为外部按键复位 */
    if ((flags & CSR_IWDGRSTF) != 0U)      cause = "IWDG_WATCHDOG";
    else if ((flags & CSR_WWDGRSTF) != 0U) cause = "WWDG_WATCHDOG";
    else if ((flags & CSR_LPWRRSTF) != 0U) cause = "LOW_POWER_ERR";
    else if ((flags & CSR_SFTRSTF) != 0U)  cause = "SOFTWARE_RESET";
    else if ((flags & CSR_PORRSTF) != 0U)  cause = "POWER_ON_POR";
    else if ((flags & CSR_PINRSTF) != 0U)  cause = "NRST_BUTTON";

    /* 模拟硬件行为：写 RMVF=1 后全部 6 枚复位标志清零 */
    *csr_reg |= CSR_RMVF;
    *csr_reg &= ~CSR_ALL_FLAGS;
    return cause;
}

static void check_mco(const char *label, uint32_t out_hz)
{
    printf("MCO %-12s -> %2lu MHz (%s)\n",
           label, (unsigned long)(out_hz / 1000000UL),
           (out_hz <= 50000000UL) ? "WITHIN 50MHz LIMIT" : "EXCEEDS 50MHz PIN LIMIT!");
}

int main(void)
{
    /* 1. 刚上电：PORRSTF 与 PINRSTF 同时为 1 */
    uint32_t csr1 = CSR_PORRSTF | CSR_PINRSTF;
    const char *c1 = decode_and_clear_reset(&csr1);

    /* 2. 清零后仅手动按 NRST 键 */
    uint32_t csr2 = CSR_PINRSTF;
    const char *c2 = decode_and_clear_reset(&csr2);

    /* 3. 程序卡死被看门狗咬死（常伴随 PINRSTF） */
    uint32_t csr3 = CSR_IWDGRSTF | CSR_PINRSTF;
    const char *c3 = decode_and_clear_reset(&csr3);

    printf("Boot 1 -> %-14s (after clear CSR flags=0x%08lX)\n", c1, (unsigned long)(csr1 & CSR_ALL_FLAGS));
    printf("Boot 2 -> %-14s (after clear CSR flags=0x%08lX)\n", c2, (unsigned long)(csr2 & CSR_ALL_FLAGS));
    printf("Boot 3 -> %-14s (after clear CSR flags=0x%08lX)\n", c3, (unsigned long)(csr3 & CSR_ALL_FLAGS));

    check_mco("SYSCLK 72M", 72000000UL);
    check_mco("PLL/2  36M", 36000000UL);
    return 0;
}
```

实测输出（本机 w64devkit GCC 16.2.0 以 `-std=c99` 编译运行验证）：

```text
Boot 1 -> POWER_ON_POR   (after clear CSR flags=0x00000000)
Boot 2 -> NRST_BUTTON    (after clear CSR flags=0x00000000)
Boot 3 -> IWDG_WATCHDOG  (after clear CSR flags=0x00000000)
MCO SYSCLK 72M   -> 72 MHz (EXCEEDS 50MHz PIN LIMIT!)
MCO PLL/2  36M   -> 36 MHz (WITHIN 50MHz LIMIT)
```

[返回篇内目录](#篇内目录)

## 04 独立分析 MCO 测频波形失真与复位标志残留

### 04-01 直接输出 72 MHz 与忘写 RMVF 各会出什么问题？

请纯纸笔完成以下两题：

1. 同学想用示波器在 `PA8` 验证芯片是否跑满 `72 MHz`，于是把 `PA8` 配成**通用推挽 2 MHz**（`0x2`），并把 `RCC->CFGR` 的 `MCO` 设为 `100`（直接输出 `SYSCLK`）。结果示波器上啥波形也看不见！他同时犯了哪两处错误？应该怎么改？
2. 一台现场设备开机读了 `RCC->CSR` 打印复位原因，但**忘了写 `RCC->CSR |= RCC_CSR_RMVF;`**。早晨插电开机时读到 `0x0C000000`（`PORRSTF + PINRSTF`）；中午用户按了一下复位键重启，请问中午那次开机读到的 `RCC->CSR` 还是 `0x0C000000` 吗？这会造成什么误判？

### 04-02 核对答案与推导

1. **同时犯了两处错（模式错 + 输出频超 50 MHz 极限）**：
   - **第一处（模式错）**：`MCO` 属于片上复用功能输出，把 `PA8` 配成“通用推挽（`0x2`）”时，引脚被死锁在 `ODR` 上，MCO 时钟信号根本出不去！必须配成**复用推挽输出 50 MHz（`0xB`）**。
   - **第二处（超引脚频率极限）**：直接输出 `72 MHz SYSCLK` 超出了 `PA8` 的 `50 MHz` 最高翻转速度；改为选 **`RCC_CFGR_MCO_PLLCLK_DIV2`（`111`）**，在 `PA8` 测得清晰 `36 MHz` 方波即可反证 `PLLCLK = 72 MHz`。
2. **中午读到的依然是 `0x0C000000`，会误判为“又掉电重启了一次”**：
   - 按 `NRST` 复位键不会清除早上粘在 `RCC->CSR` 里的 `PORRSTF` 标志位，导致中午原本只是手动按键复位，程序却依然看见 `PORRSTF == 1` 而误报成上电/掉电复位！
   - 铁律：开机读出并缓存 `RCC->CSR` 后，**立刻写 `RCC->CSR |= RCC_CSR_RMVF;`** 清空旧标志，确保下次重启记录到的 100% 是当次真实原因。

[返回篇内目录](#篇内目录) · [专题目录](00-README.md) · [STM32 入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

[上一课　精通 AHB、APB、ADC 分频与定时器倍频规则](03-精通AHB与APB与ADC分频及定时器倍频规则.md) · [下一课　拆解 Cortex-M3 内核 SysTick 四寄存器与计数原理](05-拆解Cortex-M3内核SysTick四寄存器与计数原理.md)
