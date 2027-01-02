# STM32F103C8T6 原厂资料与速查

[资源总览](../README.md) · [文档总目录](../../docs/README.md) · [选课](../../README.md) · [STM32 入口](../../docs/02-STM32/00-README.md)

本页汇总 [01 启动流程](../../docs/02-STM32/01-启动流程/00-README.md)、[02 工程搭建与在线调试](../../docs/02-STM32/02-工程搭建与在线调试/00-README.md)、[03 GPIO 外设与寄存器](../../docs/02-STM32/03-GPIO外设与寄存器/00-README.md) 与 [04 时钟系统 RCC 与 SysTick 精准延时](../../docs/02-STM32/04-时钟系统RCC与SysTick精准延时/00-README.md) 所使用的 STM32F103C8T6（中容量性能线，ARM Cortex-M3 内核，LQFP48 封装，64 KiB 主 Flash，20 KiB SRAM）全部官方参考资源，方便随时跳转核对。

## 01 已入库的本地原厂源码（CMSIS Device F1 v4.3.3）

以下四份文件取自 ST 官方开源仓库 `STMicroelectronics/cmsis-device-f1` 的 `v4.3.3` 标签，已核验 SHA-256 并随库保存在 `assets/`，离线可直接打开查阅外设结构体、寄存器地址与启动代码：

| 本地文件 | 用途 | 字节数 | SHA-256（实测） |
| --- | --- | --- | --- |
| [stm32f103xb.h](assets/stm32f103xb.h) | 外设基址、`RCC_TypeDef`/`GPIO_TypeDef` 等结构体与全部位域宏 | 843059 | `4FE9092E1C3F99B4B106B001CAD1D4899695D0EFA79567108403AE0CFDB9B64F` |
| [system_stm32f1xx.c](assets/system_stm32f1xx.c) | 官方 `SystemInit` 与 `SystemCoreClockUpdate` 参考实现 | 14751 | `CEC61123D264E4D0FB9FA81E30F1D3267420F4AC3BC52D05F2FAE3581326A1C1` |
| [startup_stm32f103xb_gcc.s](assets/startup_stm32f103xb_gcc.s) | GNU 工具链启动文件（向量表、复制/清零循环与 `BootRAM`） | 9896 | `388D058717AFCECE53F21CE7E135349858173F5DE11C42F35855A9BDAAF264FE` |
| [startup_stm32f103xb_arm.s](assets/startup_stm32f103xb_arm.s) | Keil ARMASM 启动文件（堆栈段、向量表与弱定义入口） | 12192 | `B63B610926FC2D3C1FD420126EA848AF35834D6693B90B08F4837556452C6737` |

## 02 原厂 PDF 手册官方下载与归档清单

ST 官网对命令行自动抓取启用了边缘拦截（返回 HTTP 567），因此未自动下载 PDF 二进制。请用浏览器打开下表官网链接下载，并按建议文件名放入本目录的 `assets/` 文件夹，即可与教程配套离线查阅：

| 手册代号 | 核心用途 | 建议归档文件名（存入 `assets/`） | 官方直链 |
| --- | --- | --- | --- |
| **DS5319** | 器件总览、存储容量、LQFP48 引脚表、电气参数与封装尺寸 | `DS5319-STM32F103x8-xB数据手册.pdf` | [ST 官网 DS5319](https://www.st.com/resource/en/datasheet/stm32f103c8.pdf) |
| **AN2586** | 硬件参考指南（供电、复位、时钟、启动脚、SWD 调试口规范） | `AN2586-STM32F10xxx硬件开发入门指南.pdf` | [ST 官网 AN2586](https://www.st.com/resource/en/application_note/an2586-getting-started-with-stm32f10xxx-hardware-development-stmicroelectronics.pdf) |
| **RM0008** | 全部片上外设寄存器逐位说明（RCC、GPIO、AFIO、中断、定时器、串口） | `RM0008-STM32F10xxx参考手册.pdf` | [ST 官网文档页查 RM0008](https://www.st.com/en/microcontrollers-microprocessors/stm32f103/documentation.html) |
| **PM0056** | Cortex-M3 内核寄存器、Thumb 指令集、NVIC、SCB/CPUID/VTOR 与硬故障 | `PM0056-Cortex-M3编程手册.pdf` | [ST 官网 PM0056](https://www.st.com/resource/en/programming_manual/pm0056-stm32f10xxx20xxx21xxxl1xxxx-cortexm3-programming-manual-stmicroelectronics.pdf) |
| **PM0075** | Flash 烧录算法、擦除页大小、选项字节与读保护（RDP）说明 | `PM0075-STM32F10xxx闪存编程手册.pdf` | [ST 官网 PM0075](https://www.st.com/resource/en/programming_manual/pm0075-stm32f10xxx-flash-memory-microcontrollers-stmicroelectronics.pdf) |

## 03 按问题速查该翻哪本手册

| 你想核对什么 | 首选文档 | 重点查阅章节 |
| --- | --- | --- |
| Flash/SRAM 容量、LQFP48 引脚号、工作电压与电流上限 | DS5319 | Memory mapping、Pinouts and pin description、Electrical characteristics |
| 外部硬件推荐电路（供电、退耦、NRST、晶振、BOOT、SWD） | AN2586 | Power supplies、Clocks、Reset、Boot、Debug |
| 某外设基址、时钟门控位、寄存器偏移与复位值 | RM0008 与 [stm32f103xb.h](assets/stm32f103xb.h) | Memory map、RCC、GPIO、DBGMCU |
| `SCB->CPUID`、`VTOR`、硬件断点、异常栈帧、`HFSR`/`CFSR` | PM0056 | Cortex-M3 core peripherals（SCB、NVIC、Fault registers） |
| 烧录页大小、选项字节、解除读保护（RDP）是否整片擦除 | PM0075 | Flash memory organization、Option bytes、Read protection |

## 04 存储空间与调试核心参数（核对自 DS5319 与 RM0008）

| 参数项 | 数值或范围 | 说明 |
| --- | --- | --- |
| 器件容量档位 | 中容量（Medium-density） | 启动文件对应 `md` / `stm32f103xb`；Flash 烧录算法选 `Med-density` |
| 主 Flash 地址与大小 | `0x08000000`～`0x0800FFFF`（64 KiB，`0x10000`） | 存放向量表、代码（`.text`）、常量（`.rodata`）与 `.data` 初值；每页 1 KiB |
| 片内 SRAM 地址与大小 | `0x20000000`～`0x20004FFF`（20 KiB，`0x5000`） | 存放已初始化变量（`.data`）、清零变量（`.bss`）、堆与栈 |
| 系统存储器（出厂引导区） | `0x1FFFF000`～`0x1FFFF7FF`（2 KiB） | `BOOT0 = 1, BOOT1 = 0` 时映射至 `0x00000000`，用于串口救砖 |
| SW-DP 常见 `IDCODE` | `0x1BA01477` | Cortex-M3 串行线调试端口标识，用于确认 SWD 物理握手成功 |
| 器件编号 `DBGMCU->IDCODE` | 低 12 位 `DEV_ID = 0x410` | 中容量 F103 标识；按 ST 勘误仅在调试器接入调试模式时保证软件可读 |
| Cortex-M3 硬件断点数量 | 最多 6 个代码比较器（FPB） | 在 Flash 中调试依赖硬件断点，超出数量会提示无法继续设断点 |

## 05 常用内核与外设寄存器速查（核对自 stm32f103xb.h）

| 寄存器或基址 | 绝对地址 | 所属总线或区块 | 关键位与说明 |
| --- | --- | --- | --- |
| `SCB->CPUID` | `0xE000ED00` | 内核 PPB | 只读内核标识，Cortex-M3 r1p1 常见 `0x411FC231`（bit 15:4 为 `0xC23`），特权模式随时可读 |
| `SCB->VTOR` | `0xE000ED08` | 内核 PPB | 异常向量表偏移寄存器，指示当前向量表基址 |
| `SysTick`（`CTRL/LOAD/VAL/CALIB`） | `0xE000E010`～`0xE000E01C` | 内核 PPB | 24 位递减滴答定时器（无需开 RCC 时钟）；`LOAD = N - 1`，写 `VAL` 清初值与 `COUNTFLAG` |
| `DBGMCU->IDCODE` | `0xE0042000` | 调试外设 PPB | 中容量 `DEV_ID[11:0] = 0x410`；仅调试模式下保证可读 |
| `FLASH->ACR` | `0x40022000` | AHB（偏移 `0x00`） | 闪存访问控制；`SYSCLK > 48 MHz` 升频前必设 `PRFTBE=1` 且 `LATENCY=010`（2 等待周期） |
| `RCC_BASE` | `0x40021000` | AHB | 复位与时钟控制器基址 |
| `RCC->CR` | `0x40021000` | AHB（偏移 `0x00`） | 时钟控制；`HSION/HSIRDY`(0/1)、`HSEON/HSERDY`(16/17)、`CSSON`(19)、`PLLON/PLLRDY`(24/25) |
| `RCC->CFGR` | `0x40021004` | AHB（偏移 `0x04`） | 时钟配置；`SW/SWS`、`HPRE`、`PPRE1`(≤36M)、`PPRE2`(≤72M)、`ADCPRE`(≤14M)、`PLLSRC/PLLMULL`、`MCO` |
| `RCC->CIR` | `0x40021008` | AHB（偏移 `0x08`） | 时钟中断；CSS 故障标志 `CSSF`(bit 7)，NMI 中需向 `CSSC`(bit 23) 写 `1` 清除 |
| `RCC->APB2RSTR` | `0x4002100C` | AHB（偏移 `0x0C`） | APB2 外设硬件复位（位排列同 `APB2ENR`）：置 `1` 复位后必须立刻清 `0` 释放 |
| `RCC->APB2ENR` | `0x40021018` | AHB（偏移 `0x18`） | APB2 外设时钟门控（复位全 `0`）；bit 0 `AFIOEN`、bit 2 `IOPAEN`、bit 3 `IOPBEN`、bit 4 `IOPCEN`、bit 5 `IOPDEN` |
| `RCC->CSR` | `0x40021024` | AHB（偏移 `0x24`） | 低速 `LSION/LSIRDY` 与高 6 位复位原因黑匣子（读后须向 bit 24 `RMVF` 写 `1` 清除） |
| `AFIO_BASE` | `0x40010000` | APB2 | 复用功能重映射与调试配置模块基址（改写前必先开 `AFIOEN`） |
| `AFIO->MAPR` | `0x40010004` | APB2（偏移 `0x04`） | `SWJ_CFG[26:24]` 只写（`010` 关 JTAG 保 SWD，`100` 关死 SWD）；含 `I2C1`/`USART1`/`TIM2`/`PD01` 重映射 |
| `AFIO->EXTICR[0..3]` | `0x40010008`～`0x40010014` | APB2（偏移 `0x08`～`0x14`） | 外部中断线端口选择器：`EXTICR[pin/4]` 偏移 `(pin%4)*4`，编码 `0=PA, 1=PB, 2=PC, 3=PD` |
| `PERIPH_BB_BASE` | `0x42000000` | 外设位带别名区 | 映射 `0x40000000`～`0x400FFFFF`；公式 `0x42000000 + (offset<<5) + (bit<<2)`（SRAM 别名基址 `0x22000000`） |
| `GPIOA_BASE` | `0x40010800` | APB2 | GPIOA 基址（`CRL` `0x00`、`CRH` `0x04`、`IDR` `0x08`、`ODR` `0x0C`、`BSRR` `0x10`、`BRR` `0x14`、`LCKR` `0x18`） |
| `GPIOB_BASE` | `0x40010C00` | APB2 | GPIOB 基址（复位默认 `PB3`/`PB4` 归 JTAG，需经 `AFIO->MAPR` 释放） |
| `GPIOC_BASE` | `0x40011000` | APB2 | GPIOC 基址（未开 `IOPCEN` 时读回常为 `0`；开时钟后 `CRH` 复位值 `0x44444444`；`PC13`～`PC15` 限 2 MHz / ±3 mA） |

## 06 LQFP48 调试与启动关键引脚速查（对照 DS5319）

| 引脚号 | 引脚名 | 用途 | 软件与调试注意事项 |
| --- | --- | --- | --- |
| 7 | `NRST` | 外部低有效复位 | SWD 被旧固件锁死时可配合 `Connect under Reset` 复位握手 |
| 20 | `PB2-BOOT1` | 启动选择脚 1 | 仅在 `BOOT0 = 1` 时参与选择进入系统存储器或片内 SRAM |
| 29 | `PA8 / MCO` | 内部时钟测频输出 | 配复用推挽 50 MHz 并设 `RCC->CFGR.MCO` 可测内部时钟（测 72 MHz PLL 用 `PLL/2 = 36 MHz`） |
| 34 | `PA13 / SWDIO` | SWD 双向数据 | 切勿在用户代码中误关 SWD 复用功能，否则下次下载会连不上芯片 |
| 37 | `PA14 / SWCLK` | SWD 调试时钟 | 与 `PA13`、`GND` 共同构成最小 SWD 通信链路 |
| 38、39、40 | `PA15`、`PB3`、`PB4` | 默认 JTAG 复用脚 | 复位默认归 JTAG；需先开 `AFIOEN` 并写 `SWJ_CFG = 010` 释放后才作普通 GPIO |
| 44 | `BOOT0` | 启动选择脚 0 | 正常从主 Flash 运行时应为 `0`；临时置 `1` 可进系统引导区救砖 |

[回到本页开头](#stm32f103c8t6-原厂资料与速查) · [资源总览](../README.md) · [文档总目录](../../docs/README.md) · [选课](../../README.md)
