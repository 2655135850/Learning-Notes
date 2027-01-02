# 09 动态主频 SystemCoreClock 与可移植时基模块封装

[专题目录](00-README.md) · [STM32 入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

学完第 06 课和第 07 课，你脑海里一定会冒出两个极其犀利的实战拷问：第一，打开我们保存在根目录的官方 [system_stm32f1xx.c](../../../resources/STM32F103C8T6/assets/system_stm32f1xx.c)，为什么一进去就写着 `uint32_t SystemCoreClock = 16000000;`，而且 `SystemInit()` 里根本没有把芯片切到 72 MHz？如果我没调用 `SystemCoreClockUpdate()` 就直接拿它算 `SysTick->LOAD`，定时会不会直接错一半？第二，工程里既开了 `1 ms` 的 `SysTick_Handler` 全局节拍，又想在驱动单总线传感器时精确等 `15 µs`——既然不能再停掉 `SysTick`，怎样做到**鱼与熊掌兼得、绝不冲突**？

这一课的目标是：看透官方 `system_stm32f1xx.c` 中 `SystemCoreClock` 的真实初始化行为与动态同步规则，掌握**不停止 `SysTick`、直接读取递减 `VAL` 差值实现共生微秒延时**的高阶技巧，并封装出一套干净可移植的 `bsp_timebase` 时基模块与完整本机单元测试。学习前需完成[第 08 课非阻塞时间片轮询](08-搭建非阻塞时间片轮询驱动多任务与按键状态机.md)。

## 篇内目录

- [01 看穿官方 system_stm32f1xx.c 中 SystemCoreClock 的坑](#01-看穿官方-system_stm32f1xxc-中-systemcoreclock-的坑)
  - [为什么初值是 16 MHz](#01-01-不调用-systemcoreclockupdate-直接算分频会错多离谱)
- [02 鱼与熊掌兼得：在 1 ms 中断运行中实现精准微秒延时](#02-鱼与熊掌兼得在-1-ms-中断运行中实现精准微秒延时)
  - [VAL 差值累加原理](#02-01-不关停-systick怎么靠只读-val-精确量出-15-微秒)
- [03 封装可移植 bsp_timebase 时基模块与本机单元测试](#03-封装可移植-bsp_timebase-时基模块与本机单元测试)
  - [完整模块与单测](#03-01-怎样同时兼容-8-mhz64-mhz-和-72-mhz-动态切频)
- [04 独立推演 VAL 跨零点差值与主频切换联动](#04-独立推演-val-跨零点差值与主频切换联动)
  - [练习](#04-01-算清-val-跨重装点流逝拍数并排查切频后节拍变慢) · [核对解答](#04-02-核对答案与推导)

## 01 看穿官方 system_stm32f1xx.c 中 SystemCoreClock 的坑

### 01-01 不调用 SystemCoreClockUpdate 直接算分频会错多离谱？

打开我们随库保存的 ST 官方 CMSIS Device F1 v4.3.3 源码 [system_stm32f1xx.c](../../../resources/STM32F103C8T6/assets/system_stm32f1xx.c)，亲自核对两个经常让新手踩大坑的事实：

1. **老版标准外设库 vs 新版 CMSIS Device F1 的差异**：十年前的老版 `system_stm32f10x.c` 会在 `SystemInit()` 里自动帮你把主频配成 `72 MHz`；但 ST 现代官方 CMSIS v4.3.3 的 `SystemInit()` **不再自动配 PLL**，进 `main()` 时芯片依然稳稳跑在 **`8 MHz HSI`**！
2. **全局变量 `SystemCoreClock` 只是一个“软件记账本”，硬件改主频它绝不会自动跟着变！**在 `system_stm32f1xx.c` 中它的静态初值甚至写着 `16000000`（16 MHz）！如果你既没跑时钟配置又忘了调 `SystemCoreClockUpdate()`，直接用 `SystemCoreClock / 1000` 去配 `SysTick->LOAD`，算出来的是 `15999` 拍，但在真实 `8 MHz` 硬件上每 `15999 + 1` 拍要花整整 **`2 ms`**——整套系统时间立刻慢了一倍！

因此，任何改变系统时钟的代码，必须死守一条联动铁律：
1. 完成 `RCC` 主频切换（例如切到 `72 MHz` 或晶振故障回退到 `64 MHz`）；
2. **立刻调用 `SystemCoreClockUpdate()`**（或直接把实测新主频传给时基初始化函数）；
3. **紧接着重新调用 `bsp_timebase_init(SystemCoreClock)`** 刷新 `SysTick->LOAD` 与 `ticks_per_us`，确保所有延时与时间片始终 100% 精准！

[返回篇内目录](#篇内目录)

## 02 鱼与熊掌兼得：在 1 ms 中断运行中实现精准微秒延时

### 02-01 不关停 SysTick，怎么靠只读 VAL 精确量出 15 微秒？

第 06 课我们说过：一旦开启了 `1 ms` 的 `SysTick_Handler` 中断，就**绝不能再去改 `LOAD` 或把 `CTRL` 清零**。那如何在保留 `1 ms` 全局中断的同时，又给单总线传感器提供精准的 `delay_us(15)`？

答案极其漂亮：**把正在免费往下数的 `SysTick->VAL` 当成一块“只读高精度游标卡尺”！**

因为 `SysTick` 正在以 `HCLK`（例如 `72 MHz`，每 `1 µs` 减 `72`）永不停歇地从 `LOAD`（`71999`）倒数到 `0` 再自动跳回 `71999`：
1. 进函数先记下起点 `prev = SysTick->VAL`，需要等待的总拍数 `target = us * ticks_per_us`（`accum = 0`）。
2. 循环读取当前值 `curr = SysTick->VAL`，由于它是**向下递减**的，相邻两次读取之间流逝的拍数 `delta` 只有两种情况：
   - **未跨零点（`curr <= prev`）**：`delta = prev - curr`（例如从 `5000` 减到 `4200`，流逝了 `800` 拍）。
   - **刚好跨过 `0` 自动重装回 `LOAD`（`curr > prev`）**：`delta = prev + (load + 1U - curr)`（例如 `load = 71999`，从 `100` 减到 `0` 再跳到 `71999` 又减到 `71500`，流逝了 `100 + (72000 - 71500) = 600` 拍！）。
3. 把 `accum += delta; prev = curr;` 累加，直到 `accum >= target` 立刻退出！

全程**只读 `SysTick->VAL` 和 `SysTick->LOAD`，绝不改写任何控制位**！`1 ms` 中断照常精准响铃、甚至将来上了 FreeRTOS 也能 100% 和平共处，而且 `delay_us` 同样免疫 24 位限制！

[返回篇内目录](#篇内目录)

## 03 封装可移植 bsp_timebase 时基模块与本机单元测试

### 03-01 怎样同时兼容 8 MHz、64 MHz 和 72 MHz 动态切频？

下面这段标准 C99 模块把 `timebase_init`（动态适配任意 `>= 1 MHz` 主频）、`timebase_now_ms`、`timebase_elapsed`（免疫 49.7 天回绕）与**只读 `VAL` 差值共生微秒延时**完整封装在一起，并用本机单元测试验收 3 档主频与跨重装点微秒计时精度：

```c
/* 可移植 STM32 时基模块 bsp_timebase（支持动态主频与不破坏 1ms 中断的微秒延时）+ 单元测试 */
#include <stdbool.h>
#include <stdint.h>
#include <stdio.h>

typedef struct {
    volatile uint32_t CTRL;
    volatile uint32_t LOAD;
    volatile uint32_t VAL;
    volatile uint32_t CALIB;
} RegSysTick_TypeDef;

typedef struct {
    RegSysTick_TypeDef *hw;
    volatile uint32_t   tick_ms;
    uint32_t            hclk_hz;
    uint32_t            ticks_per_us;
} TimebaseCtx;

/* 1. 按当前动态主频（8M / 64M / 72M 等）安全初始化或热更新 1 ms SysTick 节拍 */
static bool timebase_init(TimebaseCtx *tb, RegSysTick_TypeDef *hw, uint32_t hclk_hz)
{
    if (tb == NULL || hw == NULL || hclk_hz < 1000000UL) {
        return false;
    }
    uint32_t reload = (hclk_hz / 1000UL) - 1UL;
    if (reload > 0x00FFFFFFUL) {
        return false; /* 防止超高主频超出 24 位 */
    }
    tb->hw           = hw;
    tb->hclk_hz      = hclk_hz;
    tb->ticks_per_us = hclk_hz / 1000000UL;

    hw->CTRL = 0UL;
    hw->LOAD = reload;
    hw->VAL  = 0UL;
    hw->CTRL = (1UL << 2) | (1UL << 1) | (1UL << 0); /* HCLK + TICKINT + ENABLE */
    return true;
}

/* 2. 在 SysTick_Handler 中调用：每 1 ms 推进全局节拍 */
static void timebase_on_isr(TimebaseCtx *tb)
{
    tb->tick_ms++;
}

/* 3. 免疫 49.7 天回绕的超时判定辅助函数 */
static bool timebase_elapsed(const TimebaseCtx *tb, uint32_t start_ms, uint32_t interval_ms)
{
    return ((uint32_t)(tb->tick_ms - start_ms) >= interval_ms);
}

/* 4. 计算递减计数器两次读取间的真实流逝拍数（跨 0 重装完全准确，不改写硬件寄存器） */
static uint32_t systick_delta_ticks(uint32_t prev_val, uint32_t curr_val, uint32_t load_val)
{
    if (curr_val <= prev_val) {
        return prev_val - curr_val;
    }
    return prev_val + (load_val + 1UL - curr_val);
}

int main(void)
{
    RegSysTick_TypeDef sim_st = { 0UL, 0UL, 0UL, 0UL };
    TimebaseCtx tb = { NULL, 0UL, 0UL, 0UL };

    /* 测试 1：动态切换 8 MHz -> 64 MHz -> 72 MHz，核对 LOAD 与 ticks_per_us */
    timebase_init(&tb, &sim_st, 8000000UL);
    printf("Init  8 MHz -> LOAD=%5lu, ticks/us=%2lu\n",
           (unsigned long)sim_st.LOAD, (unsigned long)tb.ticks_per_us);

    timebase_init(&tb, &sim_st, 64000000UL);
    printf("Init 64 MHz -> LOAD=%5lu, ticks/us=%2lu\n",
           (unsigned long)sim_st.LOAD, (unsigned long)tb.ticks_per_us);

    timebase_init(&tb, &sim_st, 72000000UL);
    printf("Init 72 MHz -> LOAD=%5lu, ticks/us=%2lu\n",
           (unsigned long)sim_st.LOAD, (unsigned long)tb.ticks_per_us);

    /* 测试 2：在 72 MHz (LOAD=71999) 下模拟 VAL 跨越 0 重装点计算精确微秒延时 */
    /* 从 VAL=100 跨 0 重装回 71999 再减至 71020：真实流逝 100 + (72000 - 71020) = 1080 拍 = 15 us */
    uint32_t delta = systick_delta_ticks(100UL, 71020UL, sim_st.LOAD);
    printf("Wrap delta(100 -> 71020 @ load=71999) = %lu ticks (%lu us)\n",
           (unsigned long)delta, (unsigned long)(delta / tb.ticks_per_us));

    /* 测试 3：核对 ISR 推进与超时判断 */
    tb.tick_ms = 0xFFFFFFFCUL;
    uint32_t start = tb.tick_ms;
    for (uint32_t i = 0U; i < 10U; i++) {
        timebase_on_isr(&tb);
    }
    printf("After 10 ISRs across wrap: now=0x%08lX, elapsed(10ms)=%d\n",
           (unsigned long)tb.tick_ms, timebase_elapsed(&tb, start, 10U));
    return 0;
}
```

实测输出（本机 w64devkit GCC 16.2.0 以 `-std=c99` 编译运行验证）：

```text
Init  8 MHz -> LOAD= 7999, ticks/us= 8
Init 64 MHz -> LOAD=63999, ticks/us=64
Init 72 MHz -> LOAD=71999, ticks/us=72
Wrap delta(100 -> 71020 @ load=71999) = 1080 ticks (15 us)
After 10 ISRs across wrap: now=0x00000006, elapsed(10ms)=1
```

注意一点小限制：这种只读 `VAL` 差值微秒延时适合短时高精度等待（例如几微秒到几百微秒）；如果期间刚好进来了一个耗时超过 `1 ms`（一整圈 `LOAD`）的高优先级中断，单次差值会漏算整圈。在实时系统里保持高优先级中断短小精悍（微秒级），就能保证这套共生微秒延时极其稳健。

[返回篇内目录](#篇内目录)

## 04 独立推演 VAL 跨零点差值与主频切换联动

### 04-01 算清 VAL 跨重装点流逝拍数并排查切频后节拍变慢？

请纯纸笔完成以下两题：

1. 当前系统跑在 `64 MHz`（`LOAD = 63999`，`1 µs = 64` 拍）。在只读 `VAL` 差值延时循环中，上一拍读到 `prev_val = 256`，下一拍读到 `curr_val = 63616`。请问这两次采样之间一共流逝了多少个硬件时钟拍？合多少微秒？
2. 某同学开机先把 `systick_init_1ms(8000000UL)` 初始化好了（此时 `LOAD = 7999`），随后在 `main()` 里又调用了第 02 课的 `clock_init_72mhz_safe()` 把主频切到了 `72 MHz`，但**忘了重新调用 `timebase_init()` 刷新 `SysTick->LOAD`**！此时他的 `g_tick_ms` 实际上每过多长时间就会加 1？他的 `500 ms` 心跳灯闪起来会变慢 9 倍还是变快 9 倍？

### 04-02 核对答案与推导

1. **`64 MHz` 下跨重装点流逝拍数计算**：
   - 因 `curr_val(63616) > prev_val(256)`，发生了跨 `0` 重装。
   - 代入公式：`delta = prev + (load + 1 - curr) = 256 + (64000 - 63616) = 256 + 384 = 640` 拍。
   - 换算微秒：`640 ÷ 64` = **`10 µs`**。
2. **切到 `72 MHz` 却留着 `8 MHz` 的 `LOAD = 7999`，节拍会瞬间变快 9 倍！**
   - 硬件现在以 `72 MHz` 狂飙，数完 `7999 + 1 = 8000` 拍只需要 `8000 ÷ 72,000,000 = 1/9 ms`（约 **`111.1 µs`**）就会触发一次中断让 `g_tick_ms` 加 1！
   - 因此软件以为过了 `500 ms`，实际只过了 `500 ÷ 9 ≈ 55.6 ms`，心跳灯会以**正常速度的 9 倍**狂闪！
   - 修正：切频完成后必须立刻同步调用 `timebase_init(&tb, SysTick, 72000000UL)` 把 `LOAD` 更新为 `71999`。

[返回篇内目录](#篇内目录) · [专题目录](00-README.md) · [STM32 入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

[上一课　搭建非阻塞时间片轮询驱动多任务与按键状态机](08-搭建非阻塞时间片轮询驱动多任务与按键状态机.md) · [下一课　时钟与延时全链路排障清单与五份实战故障验收](10-时钟与延时全链路排障清单与五份实战故障验收.md)
