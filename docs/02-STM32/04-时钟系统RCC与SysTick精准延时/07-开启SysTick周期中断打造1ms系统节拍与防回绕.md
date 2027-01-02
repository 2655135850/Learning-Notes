# 07 开启 SysTick 周期中断打造 1 ms 系统节拍与防回绕

[专题目录](00-README.md) · [STM32 入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

从这一课开始，我们把 `SysTick` 升级成整颗单片机的“标准心跳钟”：每 `1 ms` 准时触发一次硬件中断，把全局变量 `g_tick_ms` 加 1，就像一块永不停歇的秒表。先猜一猜：一个 `uint32_t` 毫秒计数器从 `0` 一路数到 `0xFFFFFFFF`（`4,294,967,295 ms` ≈ **49.7 天**）后，下一毫秒会回绕归零变成 `0`！如果你的代码写的是 `if (now >= start + 50)`，在第 49.7 天那一秒会发生什么灾难？

这一课的目标是：配通 `1 ms` 周期 `SysTick_Handler` 中断并理解内核异常无需配置 NVIC 使能位的原因，明确 `volatile` 与 32 位原子读取边界，并用严谨的无符号模运算证明 **`(uint32_t)(now - start) >= interval`** 如何从数学上彻底免疫 49.7 天溢出回绕。学习前需完成[第 06 课高精度阻塞延时](06-编写微秒毫秒高精度阻塞延时与防24位溢出.md)。

## 篇内目录

- [01 配通 1 ms 周期 SysTick 中断与全局毫秒时间戳](#01-配通-1-ms-周期-systick-中断与全局毫秒时间戳)
  - [开启中断与原子读取](#01-01-为什么-systick_handler-不用开-nvic-就能自己进中断)
- [02 设备跑满 49.7 天计数器归零时，程序会崩吗](#02-设备跑满-497-天计数器归零时程序会崩吗)
  - [回绕陷阱与无符号减法](#02-01-为什么-now-减-start-能永远免疫回绕而-start-加-interval-会翻车)
- [03 用标准 C 在 0xFFFFFFF0 边界压测两种超时写法](#03-用标准-c-在-0xfffffff0-边界压测两种超时写法)
  - [溢出边界压测代码](#03-01-怎样在电脑上用一毫秒时间复现第-497-天的回绕事故)
- [04 独立推演边界差值并判断 64 位读取撕裂风险](#04-独立推演边界差值并判断-64-位读取撕裂风险)
  - [练习](#04-01-算出跨零点差值并比较-32-位与-64-位时间戳读取) · [核对解答](#04-02-核对答案与推导)

## 01 配通 1 ms 周期 SysTick 中断与全局毫秒时间戳

### 01-01 为什么 SysTick_Handler 不用开 NVIC 就能自己进中断？

在 Cortex-M3 异常向量表（见官方 [startup_stm32f103xb_gcc.s](../../../resources/STM32F103C8T6/assets/startup_stm32f103xb_gcc.s) 中的向量表符号 `SysTick_Handler`）里，前 15 号属于**内核系统异常**，`SysTick` 正是第 **15 号异常**！它不像外设中断那样需要去 `NVIC->ISER` 打开外设通道，只要满足下面两个条件就会按时进入你的 C 函数 `void SysTick_Handler(void)`：

1. 全局中断没有被 `CPSID I` 关闭（芯片复位默认开启）；
2. `SysTick->CTRL` 里把 **bit 1 `TICKINT`（中断使能）** 与 **bit 0 `ENABLE`** 置 `1`！

一份干净、可直接编译进 STM32F103 工程的 `1 ms` 系统节拍核心实现如下：

```c
/* STM32F103 1 ms 系统节拍核心：SysTick 周期中断 + 原子只读毫秒时间戳 */
#include <stdint.h>

typedef struct {
    volatile uint32_t CTRL;
    volatile uint32_t LOAD;
    volatile uint32_t VAL;
    volatile uint32_t CALIB;
} RegSysTick_TypeDef;

#define REG_SYSTICK  ((RegSysTick_TypeDef *)0xE000E010UL)

/* 必须加 volatile：中断写、主循环读，缺 volatile 在 -O2 下主循环会死等缓存旧值！ */
static volatile uint32_t g_tick_ms = 0U;

/* 覆写启动文件中的弱定义 SysTick_Handler：每 1 ms 自动被硬件调用一次 */
void SysTick_Handler(void)
{
    g_tick_ms++;
}

/* 按实际主频 hclk_hz（例如 72000000 或 64000000）初始化 1 ms 节拍 */
void systick_init_1ms(uint32_t hclk_hz)
{
    uint32_t reload = (hclk_hz / 1000U) - 1U;       /* 72 MHz -> 71999 */
    REG_SYSTICK->CTRL = 0UL;                        /* 先关停，避免改 LOAD 时误触发 */
    REG_SYSTICK->LOAD = reload & 0x00FFFFFFUL;      /* 装入 N-1 */
    REG_SYSTICK->VAL  = 0UL;                        /* 清当前值与旧标志 */
    REG_SYSTICK->CTRL = (1UL << 2) | (1UL << 1) | (1UL << 0); /* HCLK + TICKINT + ENABLE */
}

/* Cortex-M3 32 位对齐读取 uint32_t 为单条原子 LDR 指令，主循环可安全随时调用 */
uint32_t systick_now_ms(void)
{
    return g_tick_ms;
}
```

留意那句关于**原子读取**的底层知识：Cortex-M3 是 32 位总线架构，读取一个 4 字节对齐的 `uint32_t` 只编译成**一条不可分割的 `LDR` 指令**，绝不会被中断撕成两半！反过来，如果有人图省事把 `g_tick_ms` 改成 `uint64_t`（8 字节），32 位 CPU 必须分两次 `LDR` 读高 32 位和低 32 位——万一刚读完低 32 位 `0xFFFFFFFF` 就来了 `SysTick` 中断进位到高 32 位，读出来的 64 位时间戳就会凭空多出 49.7 天！所以 32 位单片机首选 `uint32_t` 配合下一节的无符号防回绕减法！

[返回篇内目录](#篇内目录)

## 02 设备跑满 49.7 天计数器归零时，程序会崩吗

### 02-01 为什么 now 减 start 能永远免疫回绕，而 start 加 interval 会翻车？

算一下 `uint32_t` 毫秒计数器的寿命：`4,294,967,296 ÷ 1000 ÷ 3600 ÷ 24` ≈ **`49.71 天`**。工业网关、门禁控制器、智能电表往往一开就是好几年，第 49.7 天计数器从 `0xFFFFFFFF` 加 1 绕回 `0x00000000` 是 100% 必然发生的事！

对比两种看起来“数学等价”、在 C 语言无符号整数里却生死迥异的超时判断写法：

1. **致命错误写法（加法比目标时刻）**：`if (systick_now_ms() >= start + 50U)`
   - 假设此刻 `start = 0xFFFFFFF0`（离回绕只剩 `16 ms`），我们想等 `50 ms`（`0x32`）。
   - 计算 `target = start + 50U`：`0xFFFFFFF0 + 0x00000032` 发生 32 位无符号回绕，直接变成 **`0x00000022`**！
   - 紧接着执行判断：`now(0xFFFFFFF0) >= target(0x00000022)`——**0 ms 刚过去就立刻判定为真！**整个超时保护瞬间失效！反过来，如果 `start` 没回绕但 `now` 刚越过零点变成 `0x00000005`，`now >= target` 又可能变成漫长等待！
2. **永恒正确写法（无符号差值比间隔）**：**`if ((uint32_t)(systick_now_ms() - start) >= 50U)`**
   - C 语言标准严格规定：**两个 `uint32_t` 无符号整数相减，结果天然按 `2^32` 取模！**
   - 就像挂钟表盘从 11 点走到 1 点：你不会算 `1 >= 11 + 2`，你会算 `(1 - 11) mod 12 = 2` 小时！
   - 代入上面的边界数字逐毫秒核对（`start = 0xFFFFFFF0`）：
     - 刚开始 `now = 0xFFFFFFF0`：`(uint32_t)(0xFFFFFFF0 - 0xFFFFFFF0) = 0`（`< 50`，继续等）
     - 过了 16 ms 绕回零点 `now = 0x00000000`：`(uint32_t)(0x00000000 - 0xFFFFFFF0) = 0x00000010 = 16`（`< 50`，继续等！）
     - 过了 49 ms `now = 0x00000021`：`(uint32_t)(0x00000021 - 0xFFFFFFF0) = 49`（`< 50`，继续等！）
     - 过了 50 ms `now = 0x00000022`：`(uint32_t)(0x00000022 - 0xFFFFFFF0) = 50`（`>= 50`，**在精确第 50 ms 准时触发！**）

只需满足单次定时间隔不超过约 `24.85 天`（`0x7FFFFFFF` ms，防止整圈套圈），这条公式就能让设备连续运行一百年都不出回绕故障！

[返回篇内目录](#篇内目录)

## 03 用标准 C 在 0xFFFFFFF0 边界压测两种超时写法

### 03-01 怎样在电脑上用一毫秒时间复现第 49.7 天的回绕事故？

不用傻等 49 天！把模拟时间起点直接设在 `0xFFFFFFF0`，下面这段标准 C99 程序一瞬间就跑完跨零点压测，直观对比两种写法的触发时刻：

```c
/* 标准 C99 压测：在 0xFFFFFFF0 跨零点边界对比加法写法(翻车)与无符号减法写法(精准) */
#include <stdbool.h>
#include <stdint.h>
#include <stdio.h>

static bool timeout_buggy(uint32_t now, uint32_t start, uint32_t interval)
{
    uint32_t target = start + interval; /* 跨 0xFFFFFFFF 时直接回绕成极小数！ */
    return (now >= target);
}

static bool timeout_safe(uint32_t now, uint32_t start, uint32_t interval)
{
    return ((uint32_t)(now - start) >= interval); /* 模 2^32 无符号减法，天然免疫回绕 */
}

int main(void)
{
    const uint32_t start    = 0xFFFFFFF0UL; /* 距离 49.7 天归零仅剩 16 ms */
    const uint32_t interval = 50U;          /* 期望在真实经过 50 ms 时触发 */

    int32_t buggy_fired_at = -1;
    int32_t safe_fired_at  = -1;

    for (uint32_t elapsed = 0U; elapsed <= 60U; elapsed++) {
        uint32_t now = start + elapsed; /* 故意让 now 经历 0xFFFFFFFF -> 0x00000000 回绕 */
        if (buggy_fired_at < 0 && timeout_buggy(now, start, interval)) {
            buggy_fired_at = (int32_t)elapsed;
        }
        if (safe_fired_at < 0 && timeout_safe(now, start, interval)) {
            safe_fired_at = (int32_t)elapsed;
        }
    }

    printf("Start=0x%08lX, want %u ms timeout:\n", (unsigned long)start, interval);
    printf("Buggy (now >= start+interval) fired at: %d ms (WRONG!)\n", buggy_fired_at);
    printf("Safe  ((now - start) >= intv) fired at: %d ms (EXACT!)\n", safe_fired_at);
    return 0;
}
```

实测输出（本机 w64devkit GCC 16.2.0 以 `-std=c99` 编译运行验证）：

```text
Start=0xFFFFFFF0, want 50 ms timeout:
Buggy (now >= start+interval) fired at: 0 ms (WRONG!)
Safe  ((now - start) >= intv) fired at: 50 ms (EXACT!)
```

[返回篇内目录](#篇内目录)

## 04 独立推演边界差值并判断 64 位读取撕裂风险

### 04-01 算出跨零点差值并比较 32 位与 64 位时间戳读取？

请纯纸笔完成以下两题：

1. 某传感器超时检测设 `start = 0xFFFFFFD8`，期望间隔 `interval = 100U`。当 `g_tick_ms` 跨过 `0xFFFFFFFF` 来到 `now = 0x00000028` 时，手算 `(uint32_t)(now - start)` 等于十进制多少毫秒？此时是否已到达 `100 ms` 超时线？（提示：`0x100000000 - 0xFFFFFFD8 = 0x28`。）
2. 如果同学坚持要在 32 位 Cortex-M3 上把 `g_tick_ms` 定义成 `volatile uint64_t`，并且直接在主循环写 `uint64_t t = g_tick_ms;`（没关中断也没做双读校验），当 `g_tick_ms` 从 `0x00000000_FFFFFFFF` 进位到 `0x00000001_00000000` 的那一微秒，主循环最坏可能读出哪两个荒谬的撕裂值？

### 04-02 核对答案与推导

1. **跨零点差值计算**：
   - 从 `0xFFFFFFD8` 到 `0x00000000` 经过了 `0x28` = `40` 毫秒；从 `0x00000000` 到 `0x00000028` 又经过了 `0x28` = `40` 毫秒。
   - 合计 `(uint32_t)(0x00000028 - 0xFFFFFFD8) = 0x50` = **`80 ms`**。
   - 因为 `80 < 100`，尚未到达超时线，需再等 `20 ms`（到 `now = 0x0000003C`）才会精准触发。
2. **64 位非原子读取可能出现的高低半字撕裂值**：
   - 32 位内核读 `uint64_t` 拆成“读低 32 位”和“读高 32 位”两条指令。
   - 若先读到旧低字 `0xFFFFFFFF`、中途被中断进位、再读到新高字 `0x00000001`，拼出 **`0x00000001_FFFFFFFF`**（时间凭空**往前跳了整整 49.7 天**！）。
   - 若先读到旧高字 `0x00000000`、中途被中断进位、再读到新低字 `0x00000000`，拼出 **`0x00000000_00000000`**（时间凭空**倒流了 49.7 天**！）。
   - 因此 32 位单片机读 `uint32_t` 配无符号差值最简洁可靠；若确需 64 位时间戳，则需“先读高、再读低、再重读高直到两次高字相等”或短时关中断保护。

[返回篇内目录](#篇内目录) · [专题目录](00-README.md) · [STM32 入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

[上一课　编写微秒毫秒高精度阻塞延时与防 24 位溢出](06-编写微秒毫秒高精度阻塞延时与防24位溢出.md) · [下一课　搭建非阻塞时间片轮询驱动多任务与按键状态机](08-搭建非阻塞时间片轮询驱动多任务与按键状态机.md)
