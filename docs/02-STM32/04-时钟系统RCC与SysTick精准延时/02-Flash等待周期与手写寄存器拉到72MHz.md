# 02 Flash 等待周期与手写寄存器拉到 72 MHz

[专题目录](00-README.md) · [STM32 入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

很多初学者学完时钟树，兴冲冲直接写寄存器开 `HSE`、开 `PLL ×9`、把 `SW` 切成 `PLL`，结果单步刚跨过切换 `SW` 那一行，芯片瞬间失控直接撞进 `HardFault` 死循环！先猜一猜：CPU 核明明标称能跑到 `72 MHz`，**到底是谁的速度跟不上 `72 MHz`，害 CPU 读出了一堆乱码指令**？

这一课的目标是：搞懂主 Flash 的读取速度上限与 **`FLASH->ACR` 等待周期（`LATENCY`）及预取缓冲（`PRFTBE`）** 的救命作用，掌握不依赖任何库、手写寄存器把 STM32F103C8T6 从 8 MHz HSI 稳稳拉到 **72 MHz** 的完整 **7 步铁律顺序**，并写出带 **HSE 起振超时自动退回 64 MHz HSI** 的工业级抗故障初始化代码。学习前需完成[第 01 课五大时钟源与时钟树](01-看懂STM32F103五大时钟源与时钟树全路径.md)。

## 篇内目录

- [01 为什么切到 72 MHz 前必须先改 Flash 等待周期](#01-为什么切到-72-mhz-前必须先改-flash-等待周期)
  - [Flash 速度上限与 ACR](#01-01-flash-最高能跟上多快的主频三档等待周期怎么选)
- [02 手写七步寄存器把主频安全拉到 72 MHz](#02-手写七步寄存器把主频安全拉到-72-mhz)
  - [七步顺序与不能颠倒的理由](#02-01-为什么必须先配分频再开-pll最后才切-sw) · [带超时回退的真实代码](#02-02-如果外部晶振坏了怎样不让程序死等-hserdy)
- [03 用标准 C 模拟 72 MHz 切换与晶振损坏回退](#03-用标准-c-模拟-72-mhz-切换与晶振损坏回退)
  - [状态机模拟验证](#03-01-怎样在无板环境下验证正常-72-mhz-与回退-64-mhz-两条分支)
- [04 独立判断两起拉频死机事故的原因](#04-独立判断两起拉频死机事故的原因)
  - [练习](#04-01-漏设-latency-和开着-pll-改倍频各会怎样) · [核对解答](#04-02-核对答案与推导)

## 01 为什么切到 72 MHz 前必须先改 Flash 等待周期

### 01-01 Flash 最高能跟上多快的主频？三档等待周期怎么选？

回答开篇的猜想：**拖后腿的是片内主 Flash 存储器！**

Cortex-M3 内核在 72 MHz 下每 13.9 纳秒就要取一次指令，但 STM32F103 片内 NOR Flash 工艺的物理读取极限大约只有 **24 MHz**！芯片复位时，默认 `FLASH->ACR` 的等待周期 `LATENCY = 0`（不插入空等，1 个时钟周期读完，8 MHz HSI 下绰绰有余）。如果你不提前告诉 Flash 控制器“慢点读，多等 2 个周期”，一脚油门把主频切到 72 MHz，Flash 的电荷还没读稳定就被 CPU 抓走了——**CPU 取回来的是半截残缺的假机器码，立刻就会触发非法指令 `HardFault`！**

核对 RM0008 第 3.3.3 节与 [stm32f103xb.h](../../../resources/STM32F103C8T6/assets/stm32f103xb.h) 中的 **`FLASH->ACR`（绝对地址 `0x40022000`）**：

| 目标 `SYSCLK` 主频区间 | 必选 `LATENCY[2:0]` 编码 | 官方宏名 | 含义 |
| --- | --- | --- | --- |
| `0 MHz < SYSCLK <= 24 MHz` | `000`（`0x0`） | `0U`（0 等待周期） | 每次读 Flash 耗时 1 个 HCLK 周期 |
| `24 MHz < SYSCLK <= 48 MHz` | `001`（`0x1`） | `FLASH_ACR_LATENCY_0` | 插入 1 个等待周期 |
| **`48 MHz < SYSCLK <= 72 MHz`** | **`010`（`0x2`）** | **`FLASH_ACR_LATENCY_1`** | **插入 2 个等待周期（64 MHz / 72 MHz 必选！）** |

旁边还有一个极重要的加速开关：**`PRFTBE`（bit 4，`0x10`，Prefetch Buffer Enable，预取缓冲器使能）**。开启它以后，Flash 控制器会在 CPU 执行当前指令的同时提前把后面连续的指令预读进小缓存里，几乎抵消了 2 个等待周期带来的速度损失！因此切 72 MHz 之前，固定执行：

```c
/* 打开预取缓冲(bit 4) 并将等待周期设为 2 个周期(bit 2:0 = 010) */
FLASH->ACR = (FLASH->ACR & ~FLASH_ACR_LATENCY) | FLASH_ACR_PRFTBE | FLASH_ACR_LATENCY_1;
```

（注意：**降频**时顺序刚好相反——先切回低主频，确认生效后再调低 `LATENCY`；**升频**时永远先调高 `LATENCY`，再切主频！）

[返回篇内目录](#篇内目录)

## 02 手写七步寄存器把主频安全拉到 72 MHz

### 02-01 为什么必须先配分频、再开 PLL、最后才切 SW？

RM0008 对 PLL 和总线分频有两条死规定：
1. **锁相环 `PLL` 启动后（`PLLON = 1`），PLL 参数会被硬件锁定禁止修改**——因此 `PLLSRC`、`PLLXTPRE`、`PLLMULL` 必须在 `PLLON = 1` 之前写好。
2. **总线分频器（尤其 `APB1 ÷2`）必须在切到 72 MHz 之前写好！**否则哪怕只超频几微秒，`APB1` 也会瞬间冲到 72 MHz（远超 36 MHz 上限）导致外设异常。

因此，从复位默认 8 MHz HSI 切到 **HSE 8 MHz × 9 = 72 MHz**（`HCLK = 72 MHz, PCLK2 = 72 MHz, PCLK1 = 36 MHz, ADCCLK = 12 MHz`）的铁律 7 步顺序一步都不能乱：

1. **开 HSE**：置位 `RCC->CR` 的 `HSEON`（bit 16）。
2. **带超时等 `HSERDY`**：轮询 `RCC->CR` 的 `HSERDY`（bit 17）变为 `1`（若超时则走回退分支，绝不无限死等）。
3. **调高 Flash 等待周期**：开启 `FLASH->ACR` 的 `PRFTBE` 并写入 `LATENCY = 010`（2 等待周期）。
4. **配齐分频与 PLL 参数**：在 `RCC->CFGR` 中一次性先清后写 `HPRE = ÷1`、`PPRE2 = ÷1`、`PPRE1 = ÷2`、`ADCPRE = ÷6`、`PLLSRC = HSE`、`PLLXTPRE = 0`、`PLLMULL = ×9`。
5. **开 PLL**：置位 `RCC->CR` 的 `PLLON`（bit 24）。
6. **带超时等 `PLLRDY`**：轮询 `RCC->CR` 的 `PLLRDY`（bit 25）变为 `1`，确认锁相环输出完全稳定。
7. **切系统时钟并确认**：将 `RCC->CFGR` 的 `SW`（bit 1:0）写成 `10`（选 PLL），轮询 `SWS`（bit 3:2）读回 `10`（`0x08`），确认切换真正完成！

### 02-02 如果外部晶振坏了，怎样不让程序死等 HSERDY？

产品跌落、虚焊或潮湿可能导致外部 8 MHz 晶振停振。如果在第 2 步写死 `while ((RCC->CR & RCC_CR_HSERDY) == 0U) {}`，整块设备就会永远卡死在开机前，连报警灯都亮不起来！

工业级做法是给每个 `while` 加上**超时计数器**（例如 `HSE_TIMEOUT = 0x5000U`）：一旦 `HSE` 起振超时，立刻关闭 `HSEON`，**自动降级改用片内 `HSI/2 × 16 = 64 MHz`**（同样需要 `LATENCY = 2` 与 `PPRE1 = ÷2`），并返回枚举状态码告诉应用层“当前处于内部时钟降级态，可点亮告警灯或上报故障”！

下面这份真实 STM32F103 寄存器代码可直接放进最小工程使用（地址与位偏移核对自 `stm32f103xb.h`）：

```c
/* STM32F103C8T6 裸机时钟初始化：优先 HSE 8M×9=72MHz，晶振异常自动回退 HSI/2×16=64MHz */
#include <stdint.h>

#define REG_FLASH_ACR   (*(volatile uint32_t *)0x40022000UL)
#define REG_RCC_CR      (*(volatile uint32_t *)0x40021000UL)
#define REG_RCC_CFGR    (*(volatile uint32_t *)0x40021004UL)

typedef enum {
    CLK_OK_HSE_72MHZ = 0, /* 正常：HSE 8M x9 = 72 MHz */
    CLK_FALLBACK_HSI_64M, /* 降级：HSE 故障，自动切换 HSI/2 x16 = 64 MHz */
    CLK_ERR_HSI_8MHZ      /* 兜底：PLL 异常，保持 8 MHz HSI 仍可报警 */
} ClockInitResult;

ClockInitResult clock_init_72mhz_safe(void)
{
    volatile uint32_t timeout = 0x5000U;
    uint32_t pll_cfg;

    /* 第 1~2 步：尝试启动外部 8 MHz 晶振并带超时等待 HSERDY(bit 17) */
    REG_RCC_CR |= (1UL << 16); /* HSEON = 1 */
    while (((REG_RCC_CR & (1UL << 17)) == 0U) && (timeout > 0U)) {
        timeout--;
    }

    uint32_t use_hse = (timeout > 0U) ? 1U : 0U;
    if (use_hse == 0U) {
        REG_RCC_CR &= ~(1UL << 16); /* HSE 失效，关闭省电，准备回退到 HSI/2 x16 */
    }

    /* 第 3 步：无论是 72 MHz 还是 64 MHz 都大于 48 MHz，必须先设 2 等待周期与预取缓冲 */
    REG_FLASH_ACR = (REG_FLASH_ACR & ~0x7UL) | (1UL << 4) | 0x2UL;

    /* 第 4 步：确保 PLL 关闭后，先清后写分频（HPRE=/1, PPRE2=/1, PPRE1=/2, ADCPRE=/6）与 PLL */
    if (use_hse != 0U) {
        pll_cfg = (1UL << 16) | (7UL << 18);  /* PLLSRC=HSE, PLLXTPRE=0, PLLMULL=×9 (72 MHz) */
    } else {
        pll_cfg = (0UL << 16) | (14UL << 18); /* PLLSRC=HSI/2, PLLMULL=×16 (64 MHz) */
    }

    uint32_t cfgr_clear = (0xFUL << 4) | (0x7UL << 8) | (0x7UL << 11)
                        | (0x3UL << 14) | (1UL << 16) | (1UL << 17) | (0xFUL << 18);
    uint32_t bus_div    = (0x4UL << 8) | (0x2UL << 14); /* PPRE1=/2(36/32M), ADCPRE=/6(12/10.7M) */
    REG_RCC_CFGR = (REG_RCC_CFGR & ~cfgr_clear) | bus_div | pll_cfg;

    /* 第 5~6 步：开启 PLL(bit 24) 并带超时等待 PLLRDY(bit 25) */
    REG_RCC_CR |= (1UL << 24);
    timeout = 0x5000U;
    while (((REG_RCC_CR & (1UL << 25)) == 0U) && (timeout > 0U)) {
        timeout--;
    }
    if (timeout == 0U) {
        REG_RCC_CR &= ~(1UL << 24);
        return CLK_ERR_HSI_8MHZ; /* PLL 锁相失败，稳妥留在 8 MHz HSI */
    }

    /* 第 7 步：将 SW(bit 1:0) 切为 10(PLL)，等待 SWS(bit 3:2) 读回 10(0x08) */
    REG_RCC_CFGR = (REG_RCC_CFGR & ~0x3UL) | 0x2UL;
    timeout = 0x5000U;
    while (((REG_RCC_CFGR & 0xCUL) != 0x8UL) && (timeout > 0U)) {
        timeout--;
    }
    if (timeout == 0U) {
        return CLK_ERR_HSI_8MHZ;
    }
    return (use_hse != 0U) ? CLK_OK_HSE_72MHZ : CLK_FALLBACK_HSI_64M;
}
```

[返回篇内目录](#篇内目录)

## 03 用标准 C 模拟 72 MHz 切换与晶振损坏回退

### 03-01 怎样在无板环境下验证正常 72 MHz 与回退 64 MHz 两条分支？

下面这段标准 C99 模拟程序校验上述 7 步顺序中的关键安全断言：**切 `SW = PLL` 时若 `LATENCY < 2` 或 `PPRE1` 未分频，模拟硬件直接报错**；并分别模拟“晶振完好”和“晶振虚焊不起振”两种场景核对最终寄存器值：

```c
/* 标准 C99 模拟验证：72 MHz 正常起振路径 vs HSE 损坏自动回退 64 MHz 路径 */
#include <stdbool.h>
#include <stdint.h>
#include <stdio.h>

typedef struct {
    uint32_t flash_acr;
    uint32_t rcc_cr;
    uint32_t rcc_cfgr;
    bool     hse_crystal_ok;
} SimClockHw;

static uint32_t run_clock_init(SimClockHw *hw)
{
    /* 1~2. 启动 HSE 并模拟硬件置位 HSERDY */
    hw->rcc_cr |= (1UL << 16);
    if (hw->hse_crystal_ok) {
        hw->rcc_cr |= (1UL << 17); /* 硬件拉高 HSERDY */
    }
    bool use_hse = ((hw->rcc_cr & (1UL << 17)) != 0U);
    if (!use_hse) {
        hw->rcc_cr &= ~(1UL << 16);
    }

    /* 3. 先设置 Flash 2 等待周期 + 预取缓冲 */
    hw->flash_acr = (hw->flash_acr & ~0x7UL) | (1UL << 4) | 0x2UL;

    /* 4. 配置分频与 PLL */
    uint32_t pll_cfg = use_hse ? ((1UL << 16) | (7UL << 18)) : ((0UL << 16) | (14UL << 18));
    uint32_t bus_div = (0x4UL << 8) | (0x2UL << 14); /* PPRE1=/2, ADCPRE=/6 */
    hw->rcc_cfgr = bus_div | pll_cfg;

    /* 5~6. 开 PLL 并模拟硬件锁相置位 PLLRDY */
    hw->rcc_cr |= (1UL << 24) | (1UL << 25);

    /* 7. 硬件安全断言：切 SW=PLL 前必须已设 LATENCY==2 且 PPRE1>=/2 */
    bool flash_safe = ((hw->flash_acr & 0x7UL) == 2U);
    bool apb1_safe  = (((hw->rcc_cfgr >> 8U) & 0x7UL) >= 4U);
    if (!flash_safe || !apb1_safe) {
        return 0UL; /* 模拟触发 HardFault / APB1 超频失败 */
    }
    hw->rcc_cfgr |= 0x2UL | (0x2UL << 2); /* SW=10, 硬件响应 SWS=10 */
    return use_hse ? 72000000UL : 64000000UL;
}

int main(void)
{
    SimClockHw ok_board  = { 0x00000000UL, 0x00000083UL, 0x00000000UL, true };
    SimClockHw bad_xtal  = { 0x00000000UL, 0x00000083UL, 0x00000000UL, false };

    uint32_t f1 = run_clock_init(&ok_board);
    uint32_t f2 = run_clock_init(&bad_xtal);

    printf("Board A (HSE OK) : SYSCLK=%lu Hz, ACR=0x%02lX, CFGR=0x%08lX\n",
           (unsigned long)f1, (unsigned long)ok_board.flash_acr, (unsigned long)ok_board.rcc_cfgr);
    printf("Board B (HSE BAD): SYSCLK=%lu Hz, ACR=0x%02lX, CFGR=0x%08lX\n",
           (unsigned long)f2, (unsigned long)bad_xtal.flash_acr, (unsigned long)bad_xtal.rcc_cfgr);
    return 0;
}
```

实测输出（本机 w64devkit GCC 16.2.0 以 `-std=c99` 编译运行验证）：

```text
Board A (HSE OK) : SYSCLK=72000000 Hz, ACR=0x12, CFGR=0x001D840A
Board B (HSE BAD): SYSCLK=64000000 Hz, ACR=0x12, CFGR=0x0038840A
```

核对 `ACR = 0x12`（bit 4 `PRFTBE = 1`，bit 2:0 `LATENCY = 010`）与 `CFGR = 0x001D840A`（`PLLMULL = 7`、`PLLSRC = 1`、`ADCPRE = 10`、`PPRE1 = 100`、`SWS = 10`、`SW = 10`），每一比特严丝合缝！

[返回篇内目录](#篇内目录)

## 04 独立判断两起拉频死机事故的原因

### 04-01 漏设 LATENCY 和开着 PLL 改倍频各会怎样？

请纯纸笔分析下面两段有问题的时钟初始化代码：

1. **事故一**：同学在写 72 MHz 初始化时，把设置 `FLASH->ACR` 写在了第 7 步“把 `SW` 切换为 `PLL` 并等 `SWS == 0x08`”的**后面**。上电后芯片根本跑不到设置 `FLASH->ACR` 那一行就进了 `HardFault`。为什么只差两行顺序就导致崩溃？
2. **事故二**：芯片当前已经稳定跑在 `72 MHz`（`SWS = PLL, PLLON = 1`），同学想在运行中临时省电降频到 `36 MHz`，于是直接执行 `RCC->CFGR = (RCC->CFGR & ~RCC_CFGR_PLLMULL) | RCC_CFGR_PLLMULL4;` 企图把倍频从 ×9 改成 ×4。为什么读回 `RCC->CFGR` 发现 `PLLMULL` 根本没变？动态改 PLL 倍频的正确安全步骤是什么？

### 04-02 核对答案与推导

1. **事故一（切主频的瞬间 CPU 就开始以 72 MHz 读 Flash，0 等待周期读出乱码）**：
   - 写完 `SW = 10` 后仅需几个时钟周期，主频瞬间跳升到 `72 MHz`，但此时 `FLASH->ACR.LATENCY` 还是复位默认的 `0`（只适合 ≤ 24 MHz）。CPU 取下一条指令（连循环等待 `SWS` 的那条指令本身！）都会从 Flash 读出残缺数据，当场触发 `HardFault`。**升频时 `FLASH->ACR` 必须早于 `SW = PLL`！**
2. **事故二（PLL 运行期间硬件锁定 `PLLMULL` 禁止写入）**：
   - RM0008 明确规定：`PLLMULL`、`PLLSRC`、`PLLXTPRE` **只能在 `PLLON = 0`（PLL 关闭状态）下修改**。
   - **运行中安全改 PLL 倍频的标准四步**：1）先把 `SW` 切回 `HSI`（`00`）并等 `SWS = 00`；2）关闭 `PLLON = 0` 并等 `PLLRDY = 0`；3）此时再修改 `PLLMULL`（以及视需要调整 `FLASH->ACR` 与分频）；4）重新开启 `PLLON = 1`、等 `PLLRDY = 1`、最后再把 `SW` 切回 `PLL`！

[返回篇内目录](#篇内目录) · [专题目录](00-README.md) · [STM32 入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

[上一课　看懂 STM32F103 五大时钟源与时钟树全路径](01-看懂STM32F103五大时钟源与时钟树全路径.md) · [下一课　精通 AHB、APB、ADC 分频与定时器倍频规则](03-精通AHB与APB与ADC分频及定时器倍频规则.md)
