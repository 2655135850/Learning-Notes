# 03 精通 AHB、APB、ADC 分频与定时器倍频规则

[专题目录](00-README.md) · [STM32 入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

把主频拉到 `72 MHz` 后，很多人在后面写定时器 `TIM2` 时会遇到一件百思不得其解的怪事：明明自己乖乖把 `APB1` 配成了 `÷2`（`PCLK1 = 36 MHz`），按 `36 MHz` 算好了定时 1 秒的预分频值，结果一上板 LED 居然每 **0.5 秒**就闪一次——**定时器刚好快了一倍！**先猜一猜：是谁在 `PCLK1` 进入 `TIM2` 的门口悄悄把它又乘了 `2`？

这一课的目标是：逐位掌握 `RCC->CFGR` 中 `HPRE`（AHB）、`PPRE1`（APB1）、`PPRE2`（APB2）、`ADCPRE`（ADC）和 `USBPRE`（USB）的全部合法分频与硬性频率上限，彻底吃透 RM0008 最著名的 **“APB 分频系数不为 1 时，挂在该总线上的定时器时钟自动 ×2”** 隐藏规则，并写出一段覆盖全总线红线的 C99 自动审查程序。学习前需完成[第 02 课 72 MHz 寄存器配置](02-Flash等待周期与手写寄存器拉到72MHz.md)。

## 篇内目录

- [01 为什么不能把所有总线都拉到 72 MHz](#01-为什么不能把所有总线都拉到-72-mhz)
  - [五大时钟域上限](#01-01-ahbapb1apb2adc-和-usb-的频率红线各是多少) · [分频位域速查](#01-02-hpre-为什么跳过-32-分频adcpre-为什么-72-mhz-不能选-4-分频)
- [02 揭开 STM32 定时器时钟自动乘 2 的隐藏规则](#02-揭开-stm32-定时器时钟自动乘-2-的隐藏规则)
  - [定时器时钟公式](#02-01-同样是-pclk1--36-mhz为什么-tim2-拿到的却是-72-mhz)
- [03 用标准 C 编写全时钟域频率核算与越线检查器](#03-用标准-c-编写全时钟域频率核算与越线检查器)
  - [全总线审计代码](#03-01-怎样一次算出全部-7-条时钟频率并自动拦截违规分频)
- [04 独立核算两组非常规分频下的全部总线与定时器频率](#04-独立核算两组非常规分频下的全部总线与定时器频率)
  - [练习](#04-01-算出-64-mhz-和-72-mhz-降频方案下的-tim2-与-adc-频率) · [核对解答](#04-02-核对答案与推导)

## 01 为什么不能把所有总线都拉到 72 MHz

### 01-01 AHB、APB1、APB2、ADC 和 USB 的频率红线各是多少？

芯片内部不同外设的硅片面积和功耗预算不同，没必要让慢速外设（如串口、I2C）跟着内核一起在 72 MHz 下白白耗电。DS5319 数据手册为每条时钟域划定了不可逾越的最高频率红线：

| 时钟域名称 | 来源与分频位域 | 绝对最高上限 | 标准 72 MHz 工程推荐值 | 典型挂载外设 |
| --- | --- | --- | --- | --- |
| **`HCLK`（AHB）** | `SYSCLK ÷ HPRE` | **72 MHz** | `72 MHz`（`÷1`） | Cortex-M3 内核、SRAM、DMA、Flash、`SysTick` |
| **`PCLK2`（APB2）** | `HCLK ÷ PPRE2` | **72 MHz** | `72 MHz`（`÷1`） | `GPIOA`～`D`、`AFIO`、`USART1`、`TIM1`、`SPI1`、`ADC1/2` |
| **`PCLK1`（APB1）** | `HCLK ÷ PPRE1` | **36 MHz** | **`36 MHz`（必选 `÷2`）** | `TIM2`～`TIM4`、`USART2/3`、`I2C1/2`、`SPI2`、`WWDG` |
| **`ADCCLK`** | `PCLK2 ÷ ADCPRE` | **14 MHz** | **`12 MHz`（选 `÷6`）** | `ADC1`、`ADC2` 模数转换器 |
| **`USBCLK`** | `PLLCLK ÷ USBPRE` | **精确 48 MHz** | `48 MHz`（`72 ÷ 1.5`） | 全速 USB 外设 |

### 01-02 HPRE 为什么跳过 32 分频？ADCPRE 为什么 72 MHz 不能选 4 分频？

核对 [stm32f103xb.h](../../../resources/STM32F103C8T6/assets/stm32f103xb.h) 中的全部预分频编码，有三个细节极容易背错：

1. **`HPRE[7:4]`（AHB 预分频，4 位宽）**：
   - `0xxx` = `÷1`；`1000` = `÷2`；`1001` = `÷4`；`1010` = `÷8`；`1011` = `÷16`；
   - **`1100` 直接跳到 `÷64`**（没有 `÷32`！）、`1101` = `÷128`、`1110` = `÷256`、`1111` = `÷512`。
2. **`PPRE1[10:8]` 与 `PPRE2[13:11]`（APB1 / APB2 预分频，各 3 位宽）**：
   - `0xx` = `÷1`；`100` = `÷2`；`101` = `÷4`；`110` = `÷8`；`111` = `÷16`。
   - 当 `HCLK = 72 MHz` 时，`PPRE1` **绝不能保留默认的 `000`（`÷1`）**，至少必须配成 `100`（`÷2`，`PCLK1 = 36 MHz`）。
3. **`ADCPRE[15:14]`（ADC 预分频，2 位宽）**：
   - 仅有四档：`00` = `PCLK2 ÷ 2`、`01` = `PCLK2 ÷ 4`、`10` = **`PCLK2 ÷ 6`**、`11` = **`PCLK2 ÷ 8`**。
   - 在 `PCLK2 = 72 MHz` 下：`72 ÷ 4 = 18 MHz` **超过了 `14 MHz` 红线**，会导致 ADC 采样电容来不及充满、测量值严重失真！因此 72 MHz 下只能选 **`10`（`÷6 = 12 MHz`）** 或 **`11`（`÷8 = 9 MHz`）**！

[返回篇内目录](#篇内目录)

## 02 揭开 STM32 定时器时钟自动乘 2 的隐藏规则

### 02-01 同样是 PCLK1 = 36 MHz，为什么 TIM2 拿到的却是 72 MHz？

这正是解开开篇那道“定时快了一倍”谜题的钥匙！翻开 RM0008 第 7.2 节时钟树图，在 APB1 和 APB2 通往各自通用/高级定时器的岔路口，ST 专门放了一颗**自动倍频器**，规则只有极其简洁的一句话：

- **如果对应 APB 预分频系数 `== 1`（未分频）**：`TIMxCLK = PCLKx × 1`。
- **如果对应 APB 预分频系数 `!= 1`（只要做了 ÷2 / ÷4 / ÷8 / ÷16）**：**`TIMxCLK = PCLKx × 2`！**

对照算一遍标准 72 MHz 工程下全部定时器的真实输入时钟：

| 定时器组 | 所属总线 | 总线分频设置 | 总线时钟 `PCLKx` | 触发 ×2 规则吗？ | 定时器真实输入时钟 `TIMxCLK` |
| --- | --- | --- | --- | --- | --- |
| `TIM1`（高级定时器） | APB2 | `PPRE2 = ÷1` | `72 MHz` | 否（分频为 1） | `72 MHz × 1` = **`72 MHz`** |
| `TIM2`、`TIM3`、`TIM4` | APB1 | `PPRE1 = ÷2` | `36 MHz` | **是（分频不为 1）** | `36 MHz × 2` = **`72 MHz`**！ |
| `TIM2`、`TIM3`、`TIM4`（假设改 ÷4） | APB1 | `PPRE1 = ÷4` | `18 MHz` | **是（分频不为 1）** | `18 MHz × 2` = **`36 MHz`** |

ST 设计师的良苦用心一目了然：即使 `APB1` 总线不得不被 `÷2` 压到 `36 MHz` 以内，挂在 APB1 上的 `TIM2/3/4` 依然能靠这颗自动 ×2 补偿器拿到满血 **`72 MHz`** 的高分辨率计时脉冲！但如果你写代码时只看 `PCLK1 = 36 MHz` 忘了这条规则，算出来的定时周期就会精准地快一倍！

[返回篇内目录](#篇内目录)

## 03 用标准 C 编写全时钟域频率核算与越线检查器

### 03-01 怎样一次算出全部 7 条时钟频率并自动拦截违规分频？

下面这段标准 C99 程序直接吃进一个 `RCC->CFGR` 值和 `SYSCLK`，一键算出 `HCLK`、`PCLK1`、`TIM_APB1`、`PCLK2`、`TIM_APB2`、`ADCCLK`、`USBCLK` 全部 7 条时钟频率，并按 DS5319 红线自动输出体检结论：

```c
/* 标准 C99 审计程序：从 SYSCLK 与 RCC->CFGR 算出全芯片 7 条时钟域并检查超频红线 */
#include <stdbool.h>
#include <stdint.h>
#include <stdio.h>

typedef struct {
    uint32_t sysclk;
    uint32_t hclk;
    uint32_t pclk1;
    uint32_t tim_apb1; /* TIM2/3/4 真实输入时钟 */
    uint32_t pclk2;
    uint32_t tim_apb2; /* TIM1 真实输入时钟 */
    uint32_t adcclk;
    uint32_t usbclk;
} ClockReport;

static const uint16_t k_hpre_div[16] = {
    1, 1, 1, 1, 1, 1, 1, 1, 2, 4, 8, 16, 64, 128, 256, 512
};
static const uint8_t k_ppre_div[8] = {
    1, 1, 1, 1, 2, 4, 8, 16
};
static const uint8_t k_adc_div[4] = { 2, 4, 6, 8 };

static bool audit_clocks(uint32_t sysclk, uint32_t cfgr, ClockReport *out)
{
    uint16_t hdiv   = k_hpre_div[(cfgr >> 4U)  & 0xFU];
    uint8_t  p1div  = k_ppre_div[(cfgr >> 8U)  & 0x7U];
    uint8_t  p2div  = k_ppre_div[(cfgr >> 11U) & 0x7U];
    uint8_t  adcdiv = k_adc_div[(cfgr >> 14U)  & 0x3U];
    bool     usb_d1 = ((cfgr & (1UL << 22)) != 0U); /* USBPRE=1: ÷1, =0: ÷1.5 */

    out->sysclk   = sysclk;
    out->hclk     = sysclk / hdiv;
    out->pclk1    = out->hclk / p1div;
    out->tim_apb1 = (p1div == 1U) ? out->pclk1 : (out->pclk1 * 2U); /* 核心 ×2 规则 */
    out->pclk2    = out->hclk / p2div;
    out->tim_apb2 = (p2div == 1U) ? out->pclk2 : (out->pclk2 * 2U);
    out->adcclk   = out->pclk2 / adcdiv;
    out->usbclk   = usb_d1 ? sysclk : ((sysclk * 2U) / 3U);

    bool ok = (out->sysclk <= 72000000UL)
           && (out->pclk1  <= 36000000UL)
           && (out->pclk2  <= 72000000UL)
           && (out->adcclk <= 14000000UL);
    return ok;
}

static void print_audit(const char *tag, uint32_t sysclk, uint32_t cfgr)
{
    ClockReport r;
    bool ok = audit_clocks(sysclk, cfgr, &r);
    printf("[%s] %s | HCLK=%luM PCLK1=%luM TIM2=%luM PCLK2=%luM ADC=%lu.%luM USB=%luM\n",
           ok ? "PASS" : "FAIL", tag,
           (unsigned long)(r.hclk / 1000000UL),
           (unsigned long)(r.pclk1 / 1000000UL),
           (unsigned long)(r.tim_apb1 / 1000000UL),
           (unsigned long)(r.pclk2 / 1000000UL),
           (unsigned long)(r.adcclk / 1000000UL),
           (unsigned long)((r.adcclk % 1000000UL) / 100000UL),
           (unsigned long)(r.usbclk / 1000000UL));
}

int main(void)
{
    /* 1. 标准 72 MHz 合法配置：HPRE=/1, PPRE1=/2(4), PPRE2=/1, ADCPRE=/6(2), USBPRE=/1.5(0) */
    uint32_t cfg_std   = (4UL << 8) | (2UL << 14);
    /* 2. 违规配置：忘了设 PPRE1=/2 (仍为 /1 -> APB1 72M超标) 且 ADCPRE=/4 (18M超标) */
    uint32_t cfg_bad   = (0UL << 8) | (1UL << 14);
    /* 3. 省电降频：72 MHz 下 PPRE1=/4(5), PPRE2=/2(4), ADCPRE=/4(1) */
    uint32_t cfg_eco   = (5UL << 8) | (4UL << 11) | (1UL << 14);

    print_audit("Std 72M", 72000000UL, cfg_std);
    print_audit("Bad 72M", 72000000UL, cfg_bad);
    print_audit("Eco 72M", 72000000UL, cfg_eco);
    return 0;
}
```

实测输出（本机 w64devkit GCC 16.2.0 以 `-std=c99` 编译运行验证）：

```text
[PASS] Std 72M | HCLK=72M PCLK1=36M TIM2=72M PCLK2=72M ADC=12.0M USB=48M
[FAIL] Bad 72M | HCLK=72M PCLK1=72M TIM2=72M PCLK2=72M ADC=18.0M USB=48M
[PASS] Eco 72M | HCLK=72M PCLK1=18M TIM2=36M PCLK2=36M ADC=9.0M USB=48M
```

[返回篇内目录](#篇内目录)

## 04 独立核算两组非常规分频下的全部总线与定时器频率

### 04-01 算出 64 MHz 和 72 MHz 降频方案下的 TIM2 与 ADC 频率？

请纯纸笔核算下面两组方案，并判断每一项是否全部合规：

1. **方案一（无外部晶振降级态）**：芯片跑在 `SYSCLK = 64 MHz`（`HSI/2 × 16`），配置 `HPRE = ÷1`、`PPRE1 = ÷2`、`PPRE2 = ÷1`、`ADCPRE = ÷6`。请分别算出 `HCLK`、`PCLK1`、`TIM2` 输入时钟、`PCLK2` 和 `ADCCLK`；如果把 `ADCPRE` 改成 `÷4`，合法吗？
2. **方案二（低速总线省电）**：芯片跑在 `SYSCLK = 72 MHz`，配置 `HPRE = ÷2`、`PPRE1 = ÷1`、`PPRE2 = ÷1`、`ADCPRE = ÷4`。此时 `PCLK1` 是否超标？`TIM2` 的真实输入时钟是多少 MHz？`ADCCLK` 是多少 MHz？

### 04-02 核对答案与推导

1. **方案一（`64 MHz` 全域核算）**：
   - `HCLK = 64 MHz`，`PCLK2 = 64 MHz`。
   - `PCLK1 = 64 / 2 = 32 MHz`（≤ 36 MHz，合法）。
   - 因 `PPRE1 = ÷2 != 1`，触发自动 ×2：**`TIM2CLK = 32 × 2 = 64 MHz`**。
   - `ADCCLK = 64 / 6 ≈ 10.67 MHz`（≤ 14 MHz，合法）。若改为 `÷4`，则 `64 / 4 = 16 MHz > 14 MHz`，**不合法！**
2. **方案二（`HPRE = ÷2` 且 `PPRE1 = ÷1`）**：
   - `HCLK = 72 / 2 = 36 MHz`。
   - `PCLK1 = 36 / 1 = 36 MHz`（刚好压线 ≤ 36 MHz，**不超标**！）。
   - 注意这里 `PPRE1 = ÷1`（未分频！），**不触发 ×2**，因此 **`TIM2CLK = 36 MHz × 1 = 36 MHz`**（对比 `HPRE = ÷1, PPRE1 = ÷2` 时同样 `PCLK1 = 36 MHz` 但 `TIM2CLK = 72 MHz`，差异立现！）。
   - `PCLK2 = 36 MHz`，`ADCCLK = 36 / 4 = 9 MHz`（≤ 14 MHz，合法）。

[返回篇内目录](#篇内目录) · [专题目录](00-README.md) · [STM32 入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

[上一课　Flash 等待周期与手写寄存器拉到 72 MHz](02-Flash等待周期与手写寄存器拉到72MHz.md) · [下一课　时钟安全系统 CSS、MCO 测频与复位标志](04-时钟安全系统CSS与MCO测频及复位标志.md)
