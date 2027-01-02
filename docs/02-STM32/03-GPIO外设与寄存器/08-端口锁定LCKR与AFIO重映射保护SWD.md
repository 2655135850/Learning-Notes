# 08 端口锁定 LCKR 与 AFIO 重映射保护 SWD

[专题目录](00-README.md) · [STM32 入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

学完输入输出，你很快就会在 STM32F103C8T6 上遇到四道“明明写对了 GPIO 却不听话”的进阶关卡：第一，如何防止野指针把关键输出脚的模式改乱？第二，为什么 `PA15`、`PB3`、`PB4` 刚上电时死活不能当普通 GPIO？第三，串口 `USART1` 或定时器 `TIM2` 的默认脚位被占了，怎么把它们**重映射（Remap）**到备用脚上而不误杀 ST-Link？第四，后续学外部中断时，芯片怎么区分 `PA0`、`PB0`、`PC0` 到底谁连进 `EXTI0`？

这一课的目标是：掌握 **`GPIOx->LCKR` 五步硬件锁序列**及其锁定边界，并系统拆透 **`AFIO`（复用功能重映射模块）** 的全部核心职责——`AFIOEN` 时钟、`AFIO->MAPR` 的 **`SWJ_CFG[26:24]` 只写陷阱**、外设部分/完全重映射与 `PD01_REMAP`，以及 **`AFIO->EXTICR[0..3]`** 4 位端口选择编码。学习前需完成[第 07 课按键消抖与矩阵扫描](07-按键非阻塞消抖短按长按与矩阵键盘扫描.md)和[02 专题第 03 课 SWD 排雷](../02-工程搭建与在线调试/03-ST-Link烧录配置与SWD连接排雷.md)。

## 篇内目录

- [01 用 LCKR 五步序列锁死关键引脚模式防跑飞篡改](#01-用-lckr-五步序列锁死关键引脚模式防跑飞篡改)
  - [LCKR 锁定与边界](#01-01-为什么锁引脚必须写三次再读两次锁完还能改电平吗)
- [02 全面拆解 AFIO 重映射与保护 SWD 的底线](#02-全面拆解-afio-重映射与保护-swd-的底线)
  - [SWJ_CFG 只写陷阱](#02-01-安全释放-pb3pb4pa15-并防止误杀-st-link) · [外设重映射与 EXTICR](#02-02-部分重映射完全重映射和-exticr-端口选择器怎么算)
- [03 用标准 C 模拟 LCKR、安全 MAPR 更新与 EXTICR 编码](#03-用标准-c-模拟-lckr安全-mapr-更新与-exticr-编码)
  - [可运行综合验证](#03-01-怎样用代码核验-lckr-状态机与-afio-位计算)
- [04 独立排查三起 LCKR 与 AFIO 经典配置失误](#04-独立排查三起-lckr-与-afio-经典配置失误)
  - [练习](#04-01-漏开-afioen误写-mapr-和-exticr-计算练习) · [核对解答](#04-02-核对答案与推导)

## 01 用 LCKR 五步序列锁死关键引脚模式防跑飞篡改

### 01-01 为什么锁引脚必须写三次再读两次？锁完还能改电平吗？

每组 GPIO 在偏移 `0x18` 处都有一个 **`GPIOx->LCKR`（端口配置锁定寄存器）**：低 16 位 `LCK0`～`LCK15` 选中要锁的引脚，第 16 位 **`LCKK`（`0x00010000`）** 是总锁钥匙。

先记住最容易搞混的一条边界：**`LCKR` 只锁 `CRL`/`CRH` 模式配置，不锁 `ODR`/`BSRR` 输出电平！**也就是说，把继电器控制脚配成推挽输出并锁定后，程序照常能随时开关继电器；但直到下一次芯片复位前，任何跑飞代码或野指针都无法把它篡改成输入或复用模式。

为防偶然写错就误锁，RM0008 第 9.2.7 节规定必须严格执行 **5 步密码序列**（前 4 步期间 `LCK[15:0]` 引脚掩码不得有任何变化）：

1. 写 `LCKR = (1UL << 16) | pin_mask;`（`LCKK = 1`）
2. 写 `LCKR = pin_mask;`（`LCKK = 0`）
3. 写 `LCKR = (1UL << 16) | pin_mask;`（`LCKK = 1`）
4. 读 `LCKR`（硬件执行激活，当次读回 `LCKK` 通常为 `0`）
5. 再读 `LCKR` 核对 `bit 16 == 1`（确认锁定成功，若中途被打断或写错则返回 `0` 作废）

```c
/* 按 RM0008 五步硬件序列锁定指定端口的一组引脚配置（直到下次 MCU 复位前不可再改模式） */
#include <stdbool.h>
#include <stdint.h>

static bool gpio_lock_pins(volatile uint32_t *lckr_reg, uint16_t pin_mask)
{
    uint32_t key_hi = (1UL << 16) | (uint32_t)pin_mask;
    uint32_t key_lo = (uint32_t)pin_mask;

    *lckr_reg = key_hi; /* 第 1 步：LCKK=1 */
    *lckr_reg = key_lo; /* 第 2 步：LCKK=0 */
    *lckr_reg = key_hi; /* 第 3 步：LCKK=1 */
    (void)(*lckr_reg);  /* 第 4 步：激活读 */
    return ((*lckr_reg & (1UL << 16)) != 0U); /* 第 5 步：复核 LCKK==1 */
}
```

[返回篇内目录](#篇内目录)

## 02 全面拆解 AFIO 重映射与保护 SWD 的底线

### 02-01 安全释放 PB3/PB4/PA15 并防止误杀 ST-Link

STM32F103 上电复位时，默认开启完整的 **5 线 JTAG + 2 线 SWD** 调试口，占用了 `PA13(SWDIO)`、`PA14(SWCLK)` 以及平时用不上的 **`PA15(JTDI)`、`PB3(JTDO)`、`PB4(NJTRST)`**。想要释放后三只引脚，必须操作 **AFIO（基址 `0x40010000`）** 中的 **`AFIO->MAPR`（`0x40010004`）** 的 `SWJ_CFG[26:24]`：

| `SWJ_CFG[2:0]` | 官方 `stm32f103xb.h` 宏名 | 十六进制值 | 调试口状态与释放的普通引脚 | 安全性 |
| --- | --- | --- | --- | --- |
| `000` | `AFIO_MAPR_SWJ_CFG_RESET` | `0x00000000` | 全功能 JTAG + SWD（上电默认，5 脚全占） | 安全 |
| `001` | `AFIO_MAPR_SWJ_CFG_NOJNTRST` | `0x01000000` | 仅关 NJTRST，只释放 `PB4` | 安全 |
| **`010`** | **`AFIO_MAPR_SWJ_CFG_JTAGDISABLE`** | **`0x02000000`** | **关闭 JTAG、保留 SWD！释放 `PA15`、`PB3`、`PB4`** | **工程最推荐！** |
| **`100`** | **`AFIO_MAPR_SWJ_CFG_DISABLE`** | **`0x04000000`** | **同时关死 JTAG 与 SWD（释放全部 5 脚）** | **高危！下次 ST-Link 直接失联** |

动手改 `AFIO->MAPR` 前必须死守两条防踩雷底线：
1. **必先打开 `AFIO` 时钟（`RCC->APB2ENR` bit 0 `AFIOEN`）**：不先开 `AFIOEN`，写 `AFIO->MAPR` 和 `AFIO->EXTICR` 全部被静默丢弃！
2. **严防 RM0008 第 9.4.2 节的 `SWJ_CFG[26:24]` 只写（Write-Only）陷阱**：读取 `AFIO->MAPR` 时，硬件在 bit 26:24 返回的值是**未定义的**！如果为了改别的重映射位而顺手写 `AFIO->MAPR |= AFIO_MAPR_USART1_REMAP;`，有可能把读出来的未定义 `100` 一起写回去，当场锁死 ST-Link！**永远先用 `~AFIO_MAPR_SWJ_CFG_Msk`（`~0x07000000UL`）清掉高 3 位，再显式或入你打算保持的 `SWJ_CFG` 值（例如 `AFIO_MAPR_SWJ_CFG_JTAGDISABLE`）！**

```c
/* 安全打开 AFIO 并释放 PA15 / PB3 / PB4，同时 100% 保住 SWD（PA13 / PA14） */
RCC->APB2ENR |= RCC_APB2ENR_AFIOEN | RCC_APB2ENR_IOPBEN;
AFIO->MAPR    = (AFIO->MAPR & ~AFIO_MAPR_SWJ_CFG_Msk) | AFIO_MAPR_SWJ_CFG_JTAGDISABLE;
```

（若不慎误写 `100` 锁死了 SWD，芯片并未损坏，按[02 专题第 03 课](../02-工程搭建与在线调试/03-ST-Link烧录配置与SWD连接排雷.md#02-排查-no-target-connected-的五步顺序)的 `Connect under Reset` 或 `BOOT0 = 1` 整片擦除即可无损救活。）

### 02-02 部分重映射、完全重映射和 EXTICR 端口选择器怎么算？

`AFIO` 远不止释放 JTAG，它还掌管两项贯穿后续全部外设学习的关键功能（全部位宏核对自 [stm32f103xb.h](../../../resources/STM32F103C8T6/assets/stm32f103xb.h)）：

1. **片上外设引脚重映射（`AFIO->MAPR`）**：
   STM32 的串口、定时器、I2C 默认焊在固定引脚上，但遇到引脚冲突时可以借 `MAPR` 挪到备用脚（按搬家范围分**无重映射 / 部分重映射 / 完全重映射**）：

| `MAPR` 控制位 | 官宏与位域 | 默认引脚 | 重映射后的备用引脚与说明 |
| --- | --- | --- | --- |
| `I2C1_REMAP` | bit 1（`0x0002`） | `PB6/PB7` | 置 `1` 移至 `PB8/PB9` |
| `USART1_REMAP` | bit 2（`0x0004`） | `PA9/PA10` | 置 `1` 移至 `PB6/PB7` |
| `TIM2_REMAP` | bit 9:8（2 位） | `PA0/1/2/3` | `01` 部分1（`PA15/PB3/PA2/PA3`）、`10` 部分2（`PA0/PA1/PB10/PB11`）、`11` 完全（`PA15/PB3/PB10/PB11`） |
| `PD01_REMAP` | bit 15（`0x8000`） | `OSC_IN`/`OSC_OUT` | 若系统用内部 HSI 不接外部晶振，置 `1` 且开 `IOPDEN` 后 `PD0`/`PD1` 可作普通 GPIO |

   执行外设重映射的标准四步顺序：1）先开 `AFIOEN` 时钟；2）开新端口和目标外设时钟；3）用先清 `SWJ_CFG` 的安全写法改 `AFIO->MAPR`；4）把新引脚的 `CRL`/`CRH` 配成对应的复用推挽/开漏/输入。

2. **外部中断端口选择器（`AFIO->EXTICR[0..3]`，偏移 `0x08`～`0x14`）**：
   STM32F103 只有 16 条 GPIO 外部中断线 `EXTI0`～`EXTI15`：`PA0`、`PB0`、`PC0`、`PD0` 全部共用 **`EXTI0`**（所以同一时刻不能同时让 `PA0` 和 `PB0` 触发 `EXTI0`！）。具体由 4 个寄存器 `EXTICR[0]`～`EXTICR[3]` 决定每条线接哪组端口，每个寄存器装 4 条线、每条线占 4 个 bit：
   - 寄存器索引：**`idx = pin / 4`**（Pin 0～3 在 `EXTICR[0]`，Pin 4～7 在 `EXTICR[1]`，Pin 8～11 在 `EXTICR[2]`，Pin 12～15 在 `EXTICR[3]`）。
   - 位偏移：**`shift = (pin % 4) * 4`**。
   - 端口 4 位编码：**`0 = PA`、`1 = PB`、`2 = PC`、`3 = PD`**。

[返回篇内目录](#篇内目录)

## 03 用标准 C 模拟 LCKR、安全 MAPR 更新与 EXTICR 编码

### 03-01 怎样用代码核验 LCKR 状态机与 AFIO 位计算？

下面这段标准 C99 程序综合验证三件事：1）`LCKR` 五步硬件锁状态机；2）在读回带脏数据的 `MAPR` 上安全开启 `USART1_REMAP` 且保护 SWD；3）计算把 `PC13` 连进 `EXTI13` 时 `AFIO->EXTICR[3]` 的精确更新值：

```c
/* 标准 C99 模拟验证：LCKR 5步锁定、AFIO->MAPR 防误杀 SWD、AFIO->EXTICR 端口映射 */
#include <stdbool.h>
#include <stdint.h>
#include <stdio.h>

#define AFIO_SWJ_MASK         (0x7UL << 24)
#define AFIO_SWJ_JTAGDISABLE  (0x2UL << 24)
#define AFIO_USART1_REMAP     (0x1UL << 2)

typedef struct {
    uint8_t  step;
    uint16_t pending;
    uint16_t locked_mask;
    bool     locked;
} SimLckr;

static void sim_lckr_write(SimLckr *hw, uint32_t v)
{
    if (hw->locked) return;
    bool lckk = ((v & (1UL << 16)) != 0U);
    uint16_t m = (uint16_t)(v & 0xFFFFU);
    if (hw->step == 0U && lckk)                         { hw->pending = m; hw->step = 1U; }
    else if (hw->step == 1U && !lckk && m == hw->pending) { hw->step = 2U; }
    else if (hw->step == 2U && lckk && m == hw->pending)  { hw->step = 3U; }
    else                                                 { hw->step = 0U; }
}

static uint32_t sim_lckr_read(SimLckr *hw)
{
    if (hw->step == 3U) {
        hw->locked = true;
        hw->locked_mask = hw->pending;
        hw->step = 4U;
        return (uint32_t)hw->locked_mask;
    }
    return hw->locked ? ((1UL << 16) | (uint32_t)hw->locked_mask) : 0UL;
}

/* 安全更新 MAPR：永不把未定义的读回位 [26:24] 写回去 */
static uint32_t safe_mapr_update(uint32_t raw_read, uint32_t clear_mask, uint32_t set_bits, uint32_t swj_cfg)
{
    uint32_t base = raw_read & ~(clear_mask | AFIO_SWJ_MASK);
    return base | set_bits | (swj_cfg & AFIO_SWJ_MASK);
}

/* 配置 AFIO->EXTICR[0..3]：port_code: 0=PA, 1=PB, 2=PC, 3=PD */
static void sim_set_exticr(uint32_t exticr[4], uint8_t pin, uint8_t port_code)
{
    uint8_t  idx   = pin / 4U;
    uint32_t shift = (uint32_t)(pin % 4U) * 4U;
    exticr[idx] = (exticr[idx] & ~(0xFUL << shift)) | ((uint32_t)(port_code & 0xFU) << shift);
}

int main(void)
{
    /* 1. 验证 LCKR 五步锁定 PC13 */
    SimLckr lck = { 0U, 0U, 0U, false };
    uint16_t m13 = (uint16_t)(1U << 13);
    sim_lckr_write(&lck, (1UL << 16) | m13);
    sim_lckr_write(&lck, m13);
    sim_lckr_write(&lck, (1UL << 16) | m13);
    uint32_t r1 = sim_lckr_read(&lck);
    uint32_t r2 = sim_lckr_read(&lck);

    /* 2. 验证带脏读 0x04000000 时开启 USART1_REMAP：安全函数保住 SWD */
    uint32_t dirty = 0x04000000UL;
    uint32_t safe  = safe_mapr_update(dirty, 0UL, AFIO_USART1_REMAP, AFIO_SWJ_JTAGDISABLE);

    /* 3. 验证把 PC13 (port_code=2, pin=13) 绑定到 EXTI13 */
    uint32_t exticr[4] = { 0UL, 0UL, 0UL, 0UL };
    sim_set_exticr(exticr, 13U, 2U); /* PC -> 2, EXTICR[3] bit 7:4 */

    printf("LCKR r1=0x%08lX, r2=0x%08lX (locked=%s)\n",
           (unsigned long)r1, (unsigned long)r2, ((r2 & (1UL << 16)) != 0U) ? "YES" : "NO");
    printf("Safe MAPR    = 0x%08lX (USART1_REMAP=1, SWJ_CFG=010)\n", (unsigned long)safe);
    printf("EXTICR[3]    = 0x%08lX (PC13 -> EXTI13)\n", (unsigned long)exticr[3]);
    return 0;
}
```

实测输出（本机 w64devkit GCC 16.2.0 以 `-std=c99` 编译运行验证）：

```text
LCKR r1=0x00002000, r2=0x00012000 (locked=YES)
Safe MAPR    = 0x02000004 (USART1_REMAP=1, SWJ_CFG=010)
EXTICR[3]    = 0x00000020 (PC13 -> EXTI13)
```

[返回篇内目录](#篇内目录)

## 04 独立排查三起 LCKR 与 AFIO 经典配置失误

### 04-01 漏开 AFIOEN、误写 MAPR 和 EXTICR 计算练习？

请纯纸笔完成以下三题：

1. 同学按下面顺序初始化 `PB4` 为推挽输出，结果 `PB4` 怎么写 `BSRR` 都完全不动：先打开 `RCC_APB2ENR_IOPBEN`，再把 `AFIO->MAPR` 的 `SWJ_CFG` 配成 `010`，再把 `GPIOB->CRL` 的 `PB4` 配成 `0x2`。他漏掉了哪一个至关重要的位？
2. 另一位同学把 `PC13` 成功用 `LCKR` 锁定后，在主循环写 `GPIOC->BSRR = (1UL << 29);` 拉低 `PC13`，同事说“锁了 `LCKR` 后 `BSRR` 也会失效”。这个说法对吗？真正会被拒绝的是什么操作？
3. 现要把 **`PB9`** 连接到外部中断线 **`EXTI9`**，需要修改 `AFIO->EXTICR` 数组的哪一个元素（下标 `0～3`）？占据哪几个 bit？假设原来该寄存器全 `0`，配置完后应变成什么十六进制值？

### 04-02 核对答案与推导

1. **漏开了 `RCC->APB2ENR` 的 bit 0（`RCC_APB2ENR_AFIOEN`）**：
   - 未给 `AFIO` 模块上时钟时，写 `AFIO->MAPR` 全部被硬件忽略，`PB4` 依然由复位默认的 JTAG `NJTRST` 占用。正确做法是同时开启 `RCC_APB2ENR_AFIOEN | RCC_APB2ENR_IOPBEN` 再改 `AFIO->MAPR`。
2. **同事说法不对：`BSRR` 照常有效，`LCKR` 仅锁定 `CRL`/`CRH` 模式配置**：
   - `LCKR` 防止的是程序跑飞误改 `GPIOC->CRH` 中 `PC13` 的模式与速度；对 `ODR`、`BSRR`、`BRR` 的正常电平翻转完全放行。
3. **`PB9` 绑定至 `EXTI9` 核算**：
   - 寄存器下标：`9 / 4 = 2`，即 **`AFIO->EXTICR[2]`**（对应 `EXTICR3`，管理 EXTI8～EXTI11）。
   - 位偏移：`(9 % 4) * 4 = 1 * 4 = 4`，即 **bit 7:4**。
   - 端口编码：`PB` 对应 **`1`**（`0=PA, 1=PB, 2=PC, 3=PD`）。
   - 执行 `AFIO->EXTICR[2] = (AFIO->EXTICR[2] & ~(0xFUL << 4)) | (1UL << 4);` 后，寄存器值变为 **`0x00000010`**。

[返回篇内目录](#篇内目录) · [专题目录](00-README.md) · [STM32 入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

[上一课　按键非阻塞消抖、短按长按与矩阵键盘扫描](07-按键非阻塞消抖短按长按与矩阵键盘扫描.md) · [下一课　工程化封装可移植 GPIO 驱动与表驱动设计](09-工程化封装可移植GPIO驱动与表驱动设计.md)
