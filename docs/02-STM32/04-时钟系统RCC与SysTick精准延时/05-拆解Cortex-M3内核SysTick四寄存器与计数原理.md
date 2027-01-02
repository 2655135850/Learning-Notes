# 05 拆解 Cortex-M3 内核 SysTick 四寄存器与计数原理

[专题目录](00-README.md) · [STM32 入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

前面在 `03-GPIO` 里我们一直用 `for (volatile uint32_t i = 0; i < 200000; i++) {}` 充当延时——可只要改一下优化等级 `-O0`/`-O2`，或者把主频从 8 MHz 换成 72 MHz，这段延时就会变得面目全非！先猜一猜：如果我想在 72 MHz 下用 Cortex-M3 内核自带的 **`SysTick` 滴答定时器**定时精确的 `1 ms`（需要数 `72000` 个时钟周期），重装载寄存器 `SysTick->LOAD` 里到底应该写 **`72000`** 还是 **`71999`**？

这一课的目标是：彻底认识集成在 Cortex-M3 内核里的 **`SysTick`（系统滴答定时器）**，逐位掌握它的四个寄存器（`CTRL`、`LOAD`、`VAL`、`CALIB`）的地址与硬件清零规则，算清 **`N - 1` 重装载原理**以及 `HCLK` vs `HCLK/8` 两种时钟源下 24 位计数器的单次最大定时上限。学习前需完成[第 04 课 CSS 与复位诊断](04-时钟安全系统CSS与MCO测频及复位标志.md)。

## 篇内目录

- [01 为什么 SysTick 不用在 RCC 里开时钟](#01-为什么-systick-不用在-rcc-里开时钟)
  - [内核级外设优势](#01-01-systick-住在哪里它的四个寄存器各管什么)
- [02 精算 LOAD 为什么写 N 减 1 以及 24 位计时极限](#02-精算-load-为什么写-n-减-1-以及-24-位计时极限)
  - [减一与清零规则](#02-01-为什么装-72000-会多数一拍为什么启动前必写-val--0) · [两种时钟源上限](#02-02-72-mhz-下-systick-单次最长能数多少毫秒)
- [03 用标准 C 模拟 SysTick 递减计数与重装载校验](#03-用标准-c-模拟-systick-递减计数与重装载校验)
  - [递减与上限验证](#03-01-怎样用代码核对-n-1-拍数和两种时钟源的最大时长)
- [04 独立核算不同主频下的 SysTick 重装载值](#04-独立核算不同主频下的-systick-重装载值)
  - [练习](#04-01-算清-64-mhz-下-1-ms-和-72-mhz-下-300-ms-能不能装进-load) · [核对解答](#04-02-核对答案与推导)

## 01 为什么 SysTick 不用在 RCC 里开时钟

### 01-01 SysTick 住在哪里？它的四个寄存器各管什么？

普通定时器 `TIM1`～`TIM4` 都是 ST 公司焊在 APB 总线上的片上外设，换一家厂商的 ARM 芯片寄存器就全变了，而且使用前必须在 `RCC` 里开时钟。但 **`SysTick`（系统滴答定时器）**是 Arm 公司直接刻进 Cortex-M3 内核里的标准组件——它的地址固定在内核私有外设区（PPB）的 **`0xE000E010`～`0xE000E01C`**！

这带来两大天然红利：第一，只要芯片有系统主频 `HCLK`，**`SysTick` 天然就有时钟，不需要在 `RCC->APB1ENR/APB2ENR` 里开任何门控位**；第二，无论你将来换到哪家厂商的 Cortex-M0/M3/M4/M7 芯片，这四个寄存器的地址和每一位定义都一模一样！

核对 PM0056 第 4.5 节，`SysTick` 全部 4 个 32 位寄存器清单如下：

| 寄存器名 | 绝对地址 | 有效位宽 | 关键位与硬件行为 |
| --- | --- | --- | --- |
| **`SysTick->CTRL`** | `0xE000E010` | bit 16, 2:0 | `bit 0 ENABLE`（启停）；`bit 1 TICKINT`（归零发中断）；`bit 2 CLKSOURCE`（`1=HCLK`, `0=HCLK/8`）；**`bit 16 COUNTFLAG`**（数到 0 置 `1`，**读 `CTRL` 或写 `VAL` 自动清 `0`**） |
| **`SysTick->LOAD`** | `0xE000E014` | **24 位**（`23:0`） | 重装载值（`0x000001`～`0xFFFFFF`，最大 `16777215`）；减到 0 的下一拍自动把 `LOAD` 装回 `VAL`；写 `0` 时定时器停止 |
| **`SysTick->VAL`** | `0xE000E018` | **24 位**（`23:0`） | 当前计数值（只读当前倒数余量）；**写入任意值都会把 `VAL` 硬件清零并同时清除 `CTRL.COUNTFLAG`** |
| **`SysTick->CALIB`** | `0xE000E01C` | 只读 | 出厂校准参考值（`TENMS[23:0]` 给出 10 ms 参考拍数，一般可按实际 `HCLK` 自行计算） |

[返回篇内目录](#篇内目录)

## 02 精算 LOAD 为什么写 N 减 1 以及 24 位计时极限

### 02-01 为什么装 72000 会多数一拍？为什么启动前必写 VAL = 0？

`SysTick` 是一个 **24 位向下递减计数器（Down-Counter）**，就像发射倒计时器一样一拍一拍往 `0` 数。现在回答开篇猜想：**定时 `N` 个时钟周期，`LOAD` 必须填 `N - 1`！**

把 `N = 4`（要等整整 4 个时钟拍）的倒数过程逐拍画在脑子里就一清二楚：
- 如果填 `LOAD = 3`（即 `N - 1`）：计数器依次经历 `3 -> 2 -> 1 -> 0`（到达 `0` 瞬间置位 `COUNTFLAG = 1` 并触发中断），下一拍重装回 `3`。从 `3` 到再次回到 `3`，严格经历了 **`3、2、1、0` 共 `4` 个周期**！
- 如果错填了 `LOAD = 4`（即 `N`）：计数器会数 `4、3、2、1、0` 共 **`5` 个周期**，每次多出 1 拍误差！

因此，`72 MHz` 下精确 `1 ms`（`72,000` 个周期），`SysTick->LOAD` 必须写入 **`72000 - 1 = 71999`**（十六进制 `0x0001193F`）。

再记住另一条 PM0056 明确警示的硬规则：**芯片复位时 `SysTick->VAL` 的初始值是未定义的随机垃圾值！**假如你只配了 `LOAD = 71999` 就直接把 `CTRL.ENABLE` 置 `1`，而忘了先执行 **`SysTick->VAL = 0;`**，第一轮倒数就会从那个随机垃圾数（可能是 `15,000,000`！）开始往下数，导致第一次延时莫名多等两百毫秒！写一句 `SysTick->VAL = 0U;` 可以**一箭双雕**：既清掉随机初值让第一拍立刻装载 `LOAD`，又清掉残留的 `COUNTFLAG` 标志！

### 02-02 72 MHz 下 SysTick 单次最长能数多少毫秒？

因为 `SysTick->LOAD` 只有 **24 位宽**（高 8 位保留无效），它能装下的最大数值是 `2^24 - 1 = 0xFFFFFF = 16,777,215`（对应最多计数 **`16,777,216`** 个时钟周期）。对照两种时钟源算清极限：

| `CTRL.CLKSOURCE` | STM32F103 实际时钟（`HCLK=72 MHz`） | 每 1 微秒拍数 | 每 1 毫秒拍数 | 单次最大可定时时长 |
| --- | --- | --- | --- | --- |
| **`1`（内核时钟 `HCLK`）** | **`72 MHz`** | `72` 拍 | `72,000` 拍 | `16,777,216 / 72,000` ≈ **`233.016 ms`** |
| **`0`（外部参考 `HCLK / 8`）** | **`9 MHz`** | `9` 拍 | `9,000` 拍 | `16,777,216 / 9,000` ≈ **`1864.135 ms`** |

盯死那个 **`233 ms`** 红线！在 `72 MHz`（`CLKSOURCE = 1`）下，任何试图单次往 `LOAD` 里塞超过 `233 ms` 的操作都会因为**超过 24 位被硬件截断高位**而彻底算错（下一课我们就专门亲手复现并消灭这个大坑！）。

[返回篇内目录](#篇内目录)

## 03 用标准 C 模拟 SysTick 递减计数与重装载校验

### 03-01 怎样用代码核对 N-1 拍数和两种时钟源的最大时长？

下面这段标准 C99 程序完整模拟 `SysTick` 递减硬件步进（验证 `LOAD = 3` 恰好每 `4` 拍置位一次 `COUNTFLAG` 且读 `CTRL` 后自动清零），并精确计算 72 MHz 与 8 MHz 下的重装载值及 24 位越界检查：

```c
/* 标准 C99 模拟验证：SysTick 24位递减周期(N-1)、读CTRL自动清COUNTFLAG及最大时长核算 */
#include <stdbool.h>
#include <stdint.h>
#include <stdio.h>

#define SYSTICK_MAX_LOAD  0x00FFFFFFUL /* 24 位最大值 16,777,215 */

typedef struct {
    uint32_t ctrl; /* bit 0=ENABLE, bit 16=COUNTFLAG */
    uint32_t load; /* 24 位重装载值 */
    uint32_t val;  /* 24 位当前值 */
} SimSysTick;

static void sim_systick_write_val(SimSysTick *st)
{
    st->val   = 0UL;
    st->ctrl &= ~(1UL << 16); /* 写任意值至 VAL 同时清零 VAL 与 COUNTFLAG */
}

static uint32_t sim_systick_read_ctrl(SimSysTick *st)
{
    uint32_t snap = st->ctrl;
    st->ctrl &= ~(1UL << 16); /* 读 CTRL 自动清除 COUNTFLAG */
    return snap;
}

static void sim_systick_step_clock(SimSysTick *st)
{
    if ((st->ctrl & 1UL) == 0U || (st->load & SYSTICK_MAX_LOAD) == 0U) {
        return;
    }
    if (st->val == 0U) {
        st->val = st->load & SYSTICK_MAX_LOAD; /* 从 0 重装 LOAD */
    } else {
        st->val--;
        if (st->val == 0U) {
            st->ctrl |= (1UL << 16); /* 1 -> 0 瞬间拉高 COUNTFLAG */
        }
    }
}

static bool calc_systick_load(uint32_t clk_hz, uint32_t period_ms, uint32_t *out_load)
{
    uint64_t ticks = ((uint64_t)clk_hz * period_ms) / 1000ULL;
    if (ticks == 0ULL || (ticks - 1ULL) > SYSTICK_MAX_LOAD) {
        return false; /* 超过 24 位上限 0xFFFFFF */
    }
    *out_load = (uint32_t)(ticks - 1ULL);
    return true;
}

int main(void)
{
    /* 实验 1：验证 LOAD = 3 (期望每 4 拍置位一次 COUNTFLAG)，先写 VAL=0 装初值 */
    SimSysTick st = { 0x00000001UL, 3UL, 99999UL };
    sim_systick_write_val(&st);

    /* 第一拍从 0 装入 3，随后 3->2->1->0 共经历 4 拍后 COUNTFLAG 变 1 */
    uint32_t fired_at = 0U;
    for (uint32_t tick = 1U; tick <= 8U; tick++) {
        sim_systick_step_clock(&st);
        if ((sim_systick_read_ctrl(&st) & (1UL << 16)) != 0U) {
            fired_at = tick;
            break;
        }
    }
    printf("LOAD=3 first COUNTFLAG fired after %u ticks (CTRL cleared -> flag=%lu)\n",
           fired_at, (unsigned long)((st.ctrl >> 16) & 1UL));

    /* 实验 2：核对 72 MHz(HCLK) 与 9 MHz(HCLK/8) 下的重装载值与越界 */
    uint32_t load_1ms_72m = 0U, load_500ms_72m = 0U, load_500ms_9m = 0U;
    bool ok1 = calc_systick_load(72000000UL,   1U, &load_1ms_72m);
    bool ok2 = calc_systick_load(72000000UL, 500U, &load_500ms_72m);
    bool ok3 = calc_systick_load( 9000000UL, 500U, &load_500ms_9m);

    printf("72MHz   1ms: ok=%d load=%lu (0x%06lX)\n", ok1, (unsigned long)load_1ms_72m, (unsigned long)load_1ms_72m);
    printf("72MHz 500ms: ok=%d (exceeds 24-bit max 233ms!)\n", ok2);
    printf(" 9MHz 500ms: ok=%d load=%lu (0x%06lX)\n", ok3, (unsigned long)load_500ms_9m, (unsigned long)load_500ms_9m);
    return 0;
}
```

实测输出（本机 w64devkit GCC 16.2.0 以 `-std=c99` 编译运行验证）：

```text
LOAD=3 first COUNTFLAG fired after 4 ticks (CTRL cleared -> flag=0)
72MHz   1ms: ok=1 load=71999 (0x01193F)
72MHz 500ms: ok=0 (exceeds 24-bit max 233ms!)
 9MHz 500ms: ok=1 load=4499999 (0x44AA1F)
```

[返回篇内目录](#篇内目录)

## 04 独立核算不同主频下的 SysTick 重装载值

### 04-01 算清 64 MHz 下 1 ms 和 72 MHz 下 300 ms 能不能装进 LOAD？

请纯纸笔完成以下两题：

1. 假设芯片处于第 02 课讲的“HSE 故障回退 `64 MHz HSI`”模式，现在选择 `CLKSOURCE = 1`（`HCLK = 64 MHz`）配置 `1 ms` 滴答周期，以及改选 `CLKSOURCE = 0`（`HCLK / 8 = 8 MHz`）配置 `1 ms` 滴答周期，两种情况下 `SysTick->LOAD` 分别应填入什么十进制数？
2. 当 `HCLK = 72 MHz`、`CLKSOURCE = 1` 时，能否用一次单次重装载直接等待 **`300 ms`**？如果改用 `CLKSOURCE = 0`（`HCLK / 8 = 9 MHz`）呢？算清对应拍数并与 `16,777,215` 对比。

### 04-02 核对答案与推导

1. **`64 MHz` 下 `1 ms` 重装载值**：
   - `CLKSOURCE = 1`（`64 MHz`）：`64,000,000 / 1000 - 1` = **`63999`**。
   - `CLKSOURCE = 0`（`8 MHz`）：`8,000,000 / 1000 - 1` = **`7999`**。
2. **`72 MHz` 下单次装 `300 ms` 可行性**：
   - `CLKSOURCE = 1`（`72 MHz`）：需要 `72,000 × 300 - 1 = 21,599,999` > `16,777,215`，**不能单次装入（会 24 位溢出截断！）**。
   - `CLKSOURCE = 0`（`9 MHz`）：需要 `9,000 × 300 - 1 = 2,699,999` ≤ `16,777,215`，**可以单次安全装入**。

[返回篇内目录](#篇内目录) · [专题目录](00-README.md) · [STM32 入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

[上一课　时钟安全系统 CSS、MCO 测频与复位标志](04-时钟安全系统CSS与MCO测频及复位标志.md) · [下一课　编写微秒毫秒高精度阻塞延时与防 24 位溢出](06-编写微秒毫秒高精度阻塞延时与防24位溢出.md)
