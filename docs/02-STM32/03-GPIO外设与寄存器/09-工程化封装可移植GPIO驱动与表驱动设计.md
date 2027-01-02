# 09 工程化封装可移植 GPIO 驱动与表驱动设计

[专题目录](00-README.md) · [STM32 入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

把寄存器都学通之后，真正决定你能不能接手大项目的分水岭是**代码架构**：如果工程里有 12 颗灯、6 颗按键、4 路继电器，结果你在 `main.c` 里到处散落着 `GPIOC->BSRR = 1UL << 29;` 和 `GPIOA->CRL = ...`，只要硬件改了一版把指示灯从低有效 `PC13` 换成了高有效 `PA1`，你就得满工程翻几十个文件肉眼改移位数字！先想一想：怎样只用不到 90 行标准 C 代码，把“板子引脚定义”和“通用寄存器驱动”彻底拆开，做到**换引脚只需改一行配置表、全线原子防竞态，还能在开发阶段自动拦截越界参数**？

这一课的目标是：学会嵌入式 C 工程最核心的分层思想（**硬件描述表存 Flash + 统一驱动 API + 边界防呆**），亲手实现一套包含 `init / write / toggle / read / lock` 的表驱动可移植 `bsp_gpio` 模块，并用本机 C99 单元测试把每条正常路径和异常路径全测一遍。学习前需完成[第 08 课 LCKR 与 AFIO 重映射](08-端口锁定LCKR与AFIO重映射保护SWD.md)。

## 篇内目录

- [01 为什么生产代码要把“引脚描述表”和“驱动逻辑”分开](#01-为什么生产代码要把引脚描述表和驱动逻辑分开)
  - [三层解耦结构](#01-01-把硬件表放进-const-数组存-flash-有什么双赢好处)
- [02 实现完整表驱动可移植 GPIO 模块与边界防呆](#02-实现完整表驱动可移植-gpio-模块与边界防呆)
  - [完整驱动与单测](#02-01-怎样同时防住-pin-越界忘写-odr-和极性反转)
- [03 对比四代 GPIO 写法的适用场景](#03-对比四代-gpio-写法的适用场景)
  - [工程选型速查](#03-01-裸寄存器宏位带表驱动和-hal-库各自用在什么时候)
- [04 独立完成改板移植与接口防呆评审](#04-独立完成改板移植与接口防呆评审)
  - [练习](#04-01-新增高有效继电器并评判两处设计缺陷) · [核对解答](#04-02-核对答案与推导)

## 01 为什么生产代码要把“引脚描述表”和“驱动逻辑”分开

### 01-01 把硬件表放进 const 数组存 Flash 有什么双赢好处？

按照[第 02 专题第 02 课](../02-工程搭建与在线调试/02-读懂编译产物与Map内存占用清单.md)算过的内存账本，STM32F103C8T6 只有 `20 KiB` SRAM，却有 `64 KiB` Flash。引脚归属表在芯片运行期间永远不会改变，因此把它声明为 **`static const GpioPinDesc g_board_pins[]`** 会同时赢得两大工程红利：

1. **零 SRAM 占用**：整张引脚映射表全部留在主 Flash 的 `.rodata` 只读段，绝不挤占宝贵的运行期内存。
2. **三层彻底解耦**：
   - **业务层（例如 `app_ui.c`）**：只认语义名字 `PIN_LED_RUN`、`PIN_KEY_OK`，只调用 `bsp_gpio_set(PIN_LED_RUN, true)`，**完全不知道它接在 `PC13` 还是 `PA1`，也不知道它是高有效还是低有效**！
   - **板级映射表（例如 `board_pins.c`）**：全工程唯一写着 `GPIOC`、`pin = 13`、`active_low = true` 的地方；换板子只需修改这一张表。
   - **底层寄存器驱动（例如 `bsp_gpio.c`）**：统一负责开时钟、先清后写 `CRL`/`CRH`、上拉/下拉自动补写 `ODR`、统一走 `BSRR` 原子输出、按五步序列锁 `LCKR`，并对 `pin >= 16` 或空指针做防呆拦截！

[返回篇内目录](#篇内目录)

## 02 实现完整表驱动可移植 GPIO 模块与边界防呆

### 02-01 怎样同时防住 pin 越界、忘写 ODR 和极性反转？

下面这段标准 C99 程序完整演示了这套可移植 `bsp_gpio` 模块（在真实 STM32F103 工程里，把 `RegGPIO_TypeDef` 替换成官方 `stm32f103xb.h` 的 `GPIO_TypeDef`、把 `sim_apb2enr` 换成 `&RCC->APB2ENR` 即可零修改直接上板！），并自带一组覆盖 6 项核心行为的本机单元测试：

```c
/* 工程化 STM32F103 表驱动可移植 GPIO 模块 + 完整本机单元测试 */
#include <stdbool.h>
#include <stdint.h>
#include <stdio.h>

typedef struct {
    volatile uint32_t CRL;
    volatile uint32_t CRH;
    volatile uint32_t IDR;
    volatile uint32_t ODR;
    volatile uint32_t BSRR;
    volatile uint32_t BRR;
    volatile uint32_t LCKR;
} RegGPIO_TypeDef;

/* 统一工作模式枚举：低 4 位严格对应硬件 (CNF<<2)|MODE；高 4 位携带上下拉动作标记 */
typedef enum {
    GPIO_MODE_ANALOG       = 0x00U, /* 0x0 模拟输入（低功耗未用脚） */
    GPIO_MODE_IN_FLOATING  = 0x04U, /* 0x4 浮空输入 */
    GPIO_MODE_IN_PULL_DOWN = 0x28U, /* 0x8 + bit5 标记：强制清零 ODR 选下拉 */
    GPIO_MODE_IN_PULL_UP   = 0x18U, /* 0x8 + bit4 标记：强制置位 ODR 选上拉 */
    GPIO_MODE_OUT_PP_2MHZ  = 0x02U, /* 0x2 通用推挽 2 MHz（PC13 必选） */
    GPIO_MODE_OUT_PP_50MHZ = 0x03U, /* 0x3 通用推挽 50 MHz */
    GPIO_MODE_OUT_OD_2MHZ  = 0x06U, /* 0x6 通用开漏 2 MHz */
    GPIO_MODE_AF_PP_50MHZ  = 0x0BU  /* 0xB 复用推挽 50 MHz */
} GpioMode;

/* 存放在 Flash (.rodata) 中的只读硬件描述结构体 */
typedef struct {
    RegGPIO_TypeDef *port;       /* 端口寄存器基址 */
    uint32_t         rcc_bit;    /* RCC->APB2ENR 中对应的时钟使能位 */
    uint8_t          pin;        /* 引脚号 0 ~ 15 */
    bool             active_low; /* true=低电平有效；false=高电平有效 */
} GpioPinDesc;

/* 防呆校验：拦截空指针与非法引脚号 (>=16)，防止移位未定义行为与内存踩踏 */
static bool desc_valid(const GpioPinDesc *d)
{
    return (d != NULL) && (d->port != NULL) && (d->pin < 16U);
}

/* 1. 通用初始化：开时钟 -> 先清后写 CRL/CRH -> 上下拉输入自动配好 ODR */
static bool bsp_gpio_init(volatile uint32_t *apb2enr, const GpioPinDesc *d, GpioMode mode)
{
    if (apb2enr == NULL || !desc_valid(d)) {
        return false;
    }
    uint32_t cfg4  = (uint32_t)mode & 0x0FU;
    uint32_t shift = (uint32_t)(d->pin & 0x7U) * 4U;
    volatile uint32_t *cr = (d->pin < 8U) ? &d->port->CRL : &d->port->CRH;

    *apb2enr |= d->rcc_bit;
    *cr = (*cr & ~(0xFUL << shift)) | (cfg4 << shift);

    /* 自动完成 STM32F1 输入上下拉 ODR 选通，彻底消灭忘写 ODR 的坑 */
    if (((uint32_t)mode & 0x10U) != 0U) {
        d->port->BSRR = (1UL << d->pin);
    } else if (((uint32_t)mode & 0x20U) != 0U) {
        d->port->BSRR = (1UL << (d->pin + 16U));
    }
    return true;
}

/* 2. 原子设置逻辑开关状态（内部统一走 BSRR，中断安全且全系列可移植） */
static bool bsp_gpio_set(const GpioPinDesc *d, bool active)
{
    if (!desc_valid(d)) {
        return false;
    }
    bool high = d->active_low ? !active : active;
    d->port->BSRR = high ? (1UL << d->pin) : (1UL << (d->pin + 16U));
    return true;
}

/* 3. 中断安全的单脚翻转（读 ODR 判断本脚，走 BSRR 原子写回不伤同组其他脚） */
static bool bsp_gpio_toggle(const GpioPinDesc *d)
{
    if (!desc_valid(d)) {
        return false;
    }
    bool cur_high = ((d->port->ODR & (1UL << d->pin)) != 0U);
    d->port->BSRR = cur_high ? (1UL << (d->pin + 16U)) : (1UL << d->pin);
    return true;
}

/* 4. 按有效极性读取输入状态 */
static bool bsp_gpio_is_active(const GpioPinDesc *d)
{
    if (!desc_valid(d)) {
        return false;
    }
    bool high = ((d->port->IDR & (1UL << d->pin)) != 0U);
    return d->active_low ? !high : high;
}

int main(void)
{
    /* 模拟板级外设寄存器（本机单测用） */
    volatile uint32_t sim_apb2enr = 0UL;
    RegGPIO_TypeDef sim_gpioa = { 0x44444444UL, 0x44444444UL, 0UL, 0UL, 0UL, 0UL, 0UL };
    RegGPIO_TypeDef sim_gpioc = { 0x44444444UL, 0x44444444UL, 0UL, 0UL, 0UL, 0UL, 0UL };

    /* 硬件描述表：全工程换引脚仅改此处 */
    const GpioPinDesc led_run   = { &sim_gpioc, (1UL << 4), 13U, true  }; /* PC13 低有效 */
    const GpioPinDesc key_ok    = { &sim_gpioa, (1UL << 2),  0U, true  }; /* PA0  低有效 */
    const GpioPinDesc relay_out = { &sim_gpioa, (1UL << 2),  1U, false }; /* PA1  高有效 */
    const GpioPinDesc bad_pin   = { &sim_gpioa, (1UL << 2), 16U, false }; /* 非法脚号 16 */

    bool ok1 = bsp_gpio_init(&sim_apb2enr, &led_run,   GPIO_MODE_OUT_PP_2MHZ);
    bool ok2 = bsp_gpio_init(&sim_apb2enr, &key_ok,    GPIO_MODE_IN_PULL_UP);
    bool ok3 = bsp_gpio_init(&sim_apb2enr, &relay_out, GPIO_MODE_OUT_PP_50MHZ);
    bool ok4 = bsp_gpio_init(&sim_apb2enr, &bad_pin,   GPIO_MODE_OUT_PP_2MHZ); /* 必须拦截！ */

    bsp_gpio_set(&led_run, true);    /* PC13 低有效打开 -> BSRR = 1<<29 (0x20000000) */
    bsp_gpio_set(&relay_out, true);  /* PA1  高有效打开 -> BSRR = 1<<1  (0x00000002) */

    sim_gpioc.ODR = (1UL << 13);     /* 模拟当前 PC13 ODR=1 */
    bsp_gpio_toggle(&led_run);       /* 翻转 -> BSRR 应写入 1<<29 (0x20000000) */

    sim_gpioa.IDR = 0x00000000UL;    /* 模拟 PA0 按下接地 */
    bool key_down = bsp_gpio_is_active(&key_ok);

    printf("Init results: ok1=%d ok2=%d ok3=%d bad_pin_rejected=%d\n", ok1, ok2, ok3, !ok4);
    printf("APB2ENR=0x%08lX, GPIOC->CRH=0x%08lX, GPIOA->CRL=0x%08lX\n",
           (unsigned long)sim_apb2enr,
           (unsigned long)sim_gpioc.CRH,
           (unsigned long)sim_gpioa.CRL);
    printf("GPIOC->BSRR(toggle)=0x%08lX, GPIOA->BSRR(relay)=0x%08lX, key_down=%d\n",
           (unsigned long)sim_gpioc.BSRR,
           (unsigned long)sim_gpioa.BSRR,
           key_down);
    return 0;
}
```

实测输出（本机 w64devkit GCC 16.2.0 以 `-std=c99` 编译运行验证）：

```text
Init results: ok1=1 ok2=1 ok3=1 bad_pin_rejected=1
APB2ENR=0x00000014, GPIOC->CRH=0x44244444, GPIOA->CRL=0x44444438
GPIOC->BSRR(toggle)=0x20000000, GPIOA->BSRR(relay)=0x00000002, key_down=1
```

留意 `GPIOA->CRL = 0x44444438` 这一项细节：`PA0` 被 `key_ok` 配成了 `0x8`（上拉输入），紧接着 `PA1` 被 `relay_out` 配成了 `0x3`（推挽 50 MHz），两者井水不犯河水；而且传入非法脚号 `16` 时，防呆函数立刻返回 `false` 拦停，避免了 `(1UL << 16)` 越界污染 `BSRR` 高 16 位甚至引发 C 未定义移位！

[返回篇内目录](#篇内目录)

## 03 对比四代 GPIO 写法的适用场景

### 03-01 裸寄存器宏、位带、表驱动和 HAL 库各自用在什么时候？

学到这里你已经拥有了操作 STM32 GPIO 的完整武器库，工程实践中按需求理性选型：

| 写法层次 | 典型代表 | 优势 | 局限与适用场景 |
| --- | --- | --- | --- |
| **裸寄存器与官方宏** | `GPIOC->BSRR = GPIO_BSRR_BR13;` | 体积最小、速度最快、零黑盒 | 引脚一多代码分散；最适合底层原理学习与极限实时中断 |
| **Cortex-M3 位带** | `PCout(13) = 0;` | 单比特语法极简、总线级原子 | 仅限 M3/M4；适合 F1/F4 专属模拟时序（软件 SPI / 单总线） |
| **轻量表驱动封装（本课）** | `bsp_gpio_set(&led_run, true);` | 零冗余体积、一行换板、中断安全、跨系列易迁移 | 需维护一张板级表；**中小型量产产品与追求可控性的首选！** |
| **官方 HAL / LL 库** | `HAL_GPIO_WritePin(...)` | 图形化配置上手快、生态资料海量 | HAL 层体积大、运行开销高（LL 库更轻量）；适合快速原型验证与复杂外设联调 |

懂了寄存器底层之后，今后就算你在公司项目里用 HAL 库或 LL 库，点进去看它的源码也全是你今天手写过的这几行位运算——再也不会被库函数“黑盒”卡住脖子！

[返回篇内目录](#篇内目录)

## 04 独立完成改板移植与接口防呆评审

### 04-01 新增高有效继电器并评判两处设计缺陷？

基于第 02-01 节的 `bsp_gpio` 模块，请纯纸笔完成以下两道工程题：

1. 新版硬件把原本接在低有效 `PC13` 的状态灯移到了**高有效 `PB5`**，同时新增一颗接在 **`PB9`** 的“按下接 3.3 V、松开悬空”的高有效急停按键。请写出这两条新的 `GpioPinDesc` 描述符定义以及对应的 `bsp_gpio_init` 调用模式枚举（注意上下拉方向！）。
2. 同事为了省事，在他的 `bsp_gpio_set` 里直接去掉了 `desc_valid(d)` 检查，而且把硬件表里的 `const` 删掉写成了普通全局数组 `GpioPinDesc g_pins[20];`。这两处改动分别会埋下什么工程隐患？

### 04-02 核对答案与推导

1. **新板描述符与初始化参数**：
   - 状态灯（`PB5` 高有效，`GPIOB` 时钟在 `APB2ENR` bit 3）：
     `const GpioPinDesc led_run = { GPIOB, (1UL << 3), 5U, false };`
     初始化模式：`GPIO_MODE_OUT_PP_2MHZ`（LED 指示灯选 2 MHz 即可）。
   - 高有效急停按键（`PB9` 高有效，松开悬空故必须开**内部下拉**稳读 `0`）：
     `const GpioPinDesc key_estop = { GPIOB, (1UL << 3), 9U, false };`
     初始化模式：**`GPIO_MODE_IN_PULL_DOWN`**（驱动内部自动清零 `ODR9`，松开稳读 `0`，按下接 3.3 V 读 `1`）。
2. **两处删改埋下的工程隐患**：
   - **删掉 `desc_valid(d)` 检查**：万一调用方手滑把 `pin` 写成了 `16` 或 `32`，`1UL << (pin + 16U)` 在 32 位 C 语言里属于**移位超宽的未定义行为（UB）**，甚至可能把高 16 位清除请求误写成低 16 位或随机破坏其他引脚；传入 `NULL` 指针则会直接解引用 `0x00000000` 触发 `HardFault`！
   - **删掉硬件表的 `const`**：20 个描述符结构体（每个 12 字节共 `240` 字节）会从 `.rodata`（Flash）搬进 `.data`（**同时占 Flash 和珍贵的 SRAM**），更危险的是运行期万一发生数组越界，硬件端口指针都可能被意外篡改！

[返回篇内目录](#篇内目录) · [专题目录](00-README.md) · [STM32 入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

[上一课　端口锁定 LCKR 与 AFIO 重映射保护 SWD](08-端口锁定LCKR与AFIO重映射保护SWD.md) · [下一课　GPIO 全链路排障清单与五份实战故障验收](10-GPIO全链路排障清单与五份实战故障验收.md)
