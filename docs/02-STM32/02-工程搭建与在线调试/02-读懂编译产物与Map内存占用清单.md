# 02 读懂编译产物与 Map 内存占用清单

[专题目录](00-README.md) · [STM32 入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

每次点击编译成功，窗口最底部都会跳出一行神秘数字：`Code=680 RO-data=268 RW-data=16 ZI-data=1040`（或者 GNU 工具链的 `text=948 data=16 bss=1040`）。先猜一猜：你的 STM32F103C8T6 只有 64 KiB Flash 和 20 KiB SRAM，上面那四个数里，**哪一项竟然要同时在 Flash 和 SRAM 两边各占一份空间**？

这一课的目标是：彻底看懂编译后四个段统计数字的含义，能用手算公式立刻算出任意程序真实消耗了多少 Flash 和多少 SRAM，学会阅读 `.map` 内存清单定位全局变量的绝对地址，并能识别“编译没报错、跑起来却踩坏变量”的栈溢出隐患。学习前需完成[第 01 课最小工程零件](01-最小STM32工程的四个核心零件.md)，涉及的加载与运行地址原理可配合复习[启动流程第 07 课](../01-启动流程/07-用链接脚本核对加载与运行地址.md)。

## 篇内目录

- [01 编译结束那四个数字到底占谁的空间](#01-编译结束那四个数字到底占谁的空间)
  - [四段归属与公式](#01-01-为什么-rw-data-在-flash-和-sram-里各记一次账) · [C 变量分房演示](#01-02-你在-c-里写的四种变量分别住进哪一间房)
- [02 打开 Map 文件查清每个符号的精确门牌](#02-打开-map-文件查清每个符号的精确门牌)
  - [定位大户与地址](#02-01-怎样在几千行-map-文件里十秒找到吃内存大户)
- [03 用标准 C 核对四类数据占用与对齐开销](#03-用标准-c-核对四类数据占用与对齐开销)
  - [可运行 C 核算代码](#03-01-为什么同样几个变量换个声明顺序占的字节数会变)
- [04 独立核算两份编译报告的 Flash 与 SRAM 占用](#04-独立核算两份编译报告的-flash-与-sram-占用)
  - [练习](#04-01-给出一组编译统计能装进-f103c8t6-吗) · [核对解答](#04-02-核对答案与推导)

## 01 编译结束那四个数字到底占谁的空间

### 01-01 为什么 RW-data 在 Flash 和 SRAM 里各记一次账？

先记住两块存储器的脾气：**Flash 断电不丢数据，但平时不能像变量那样随手改写；SRAM 读写飞快，可一断电里面全清空**。

再把编译报告里的四个词翻译成大白话（Keil 与 GNU 只是叫法不同，本质完全一一对应）：

| Keil 名称 | GNU (`size`) 名称 | 白话含义 | 住在哪块存储器 |
| --- | --- | --- | --- |
| `Code` | `text`（代码部分） | 你写的函数编译出来的机器指令 | **只占 Flash** |
| `RO-data` | `text`（常量部分，`.rodata`） | 只读数据（`const` 常量、字符串字面量、向量表） | **只占 Flash** |
| `RW-data` | `data`（`.data`） | 带非零初值的全局/静态变量（例如 `int a = 5;`） | **Flash 与 SRAM 各占一份！** |
| `ZI-data` | `bss`（`.bss` + 堆栈） | 初值为 0 或没写初值的全局/静态变量，加上堆和栈预留区 | **只占 SRAM** |

这就回答了开篇的猜想——**`RW-data`（`.data`）必须在两边同时记账！**原因特别朴素：既然你在代码里写了 `uint32_t g_baud = 115200;`，芯片断电时必须把 `115200` 这个“初始底稿”永久存在 **Flash** 里；等上电复位后，启动文件再把这份底稿搬进 **SRAM**，这样程序运行期间才能随时修改 `g_baud`！至于 `ZI-data`（`.bss`）全是 `0`，启动文件只需要知道“从哪到哪统统刷 0”，根本不用在 Flash 里存一堆零，所以它完全不占 Flash。

因此，任何时候拿到编译汇总，立刻套用这两条黄金公式核算真实占用：

```text
Keil 换算公式：
  总 Flash 占用 = Code + RO-data + RW-data    （STM32F103C8T6 上限：65536 字节 = 64 KiB）
  总 SRAM  占用 = RW-data + ZI-data           （STM32F103C8T6 上限：20480 字节 = 20 KiB）

GNU size 换算公式（GNU 的 text 已合并了 Code 与 RO-data）：
  总 Flash 占用 = text + data
  总 SRAM  占用 = data + bss
```

代入开头那组数字心算一遍：`Code=680, RO-data=268, RW-data=16, ZI-data=1040`：
- 实际占 Flash = `680 + 268 + 16 = 964` 字节（不到 1 KiB，离 64 KiB 还早得很）；
- 实际占 SRAM = `16 + 1040 = 1056` 字节（约 1.03 KiB，其中绝大多数其实是启动文件默认预留的 1024 字节主栈 `Stack_Size = 0x400`！）。

### 01-02 你在 C 里写的四种变量分别住进哪一间房？

把 C 语言里最常见的五种声明放在同一份样例里，对照它们落进哪个段，以后你写变量时心里就能自动算清它吃的是 Flash 还是 SRAM：

```c
/* 演示五种常见 C 声明分别落入的存储段（对照 Keil / GNU 段名） */
#include <stdint.h>

/* 1. const 只读查找表 -> RO-data (.rodata)，只占 Flash，不耗珍贵的 SRAM */
const uint8_t g_lookup_table[256] = { 1U, 2U, 3U };

/* 2. 带非零初值的全局变量 -> RW-data (.data)，Flash 存初值 + SRAM 存运行副本 */
uint32_t g_retry_limit = 5U;

/* 3. 未写初值或初值为 0 的全局数组 -> ZI-data (.bss)，只占 SRAM，上电自动清零 */
uint8_t g_rx_buffer[512];

/* 4. static 修饰的静态局部变量 -> 寿命与全局相同：初值非 0 进 .data，初值为 0 进 .bss */
static uint32_t s_error_count = 0U;

uint32_t demo_sections(uint32_t input)
{
    /* 5. 普通局部数组 -> 不进 .data/.bss，只在调用本函数时临时从栈(Stack)划出空间！ */
    uint8_t temp_frame[64];
    temp_frame[0] = (uint8_t)(input & 0xFFU);
    s_error_count += g_retry_limit;
    return (uint32_t)g_lookup_table[0] + temp_frame[0] + g_rx_buffer[0] + s_error_count;
}
```

盯紧上面第 5 条注释，这里藏着新手最容易踩的一颗大雷：**函数内部的普通大数组（例如 `uint8_t temp_frame[2048];`）不会让 `RW-data` 或 `ZI-data` 变大哪怕 1 个字节！**因为局部变量是运行到函数入口才临时压进主栈（Stack）的。假如你的启动文件只留了 `1024` 字节栈空间，你在函数里开了个 `2048` 字节局部数组，**编译器不会报错**，可芯片一跑进这个函数，栈指针向下猛戳，直接把紧挨在栈底下面的全局变量碾得稀烂，或者戳出 `0x20000000` 触发 `HardFault`！

[返回篇内目录](#篇内目录)

## 02 打开 Map 文件查清每个符号的精确门牌

### 02-01 怎样在几千行 Map 文件里十秒找到吃内存大户？

**`.map` 文件（链接映射文件）**是链接器干完活后交出的“全城房产登记簿”。虽然动辄几千行，但平时排障和查地址只需要盯住里面的三个区域（用文本编辑器直接按关键词搜索即可）：

1. **搜索符号名（例如搜 `g_rx_buffer` 或 `main`）**：立刻能看到它的精确十六进制地址、所占字节数以及来自哪个 `.o` 文件。
2. **拉到 `.map` 文件最末尾查汇总表**：Keil 的 `Total RO Size`、`Total RW Size`、`Total ROM Size` 以及 GNU 的 `.text`/`.data`/`.bss` 段总长度都在末尾汇总，不用自己手加。
3. **排查 SRAM 突然暴涨时搜 `.bss` 或 `.data`**：按字节数扫一遍哪个模块（`.o`）占了大几千字节，十秒钟就能揪出是谁悄悄开了一个巨型全局缓冲区，或者忘了给只读字库/图片数组加上 `const`。

例如在 `.map` 中搜索本课样本符号，预期看到类似下面的地址与段归属记录：

```text
g_lookup_table    0x08000240   Data   256  main.o(.constdata)
g_retry_limit     0x20000000   Data     4  main.o(.data)
g_rx_buffer       0x20000004   Data   512  main.o(.bss)
__initial_sp      0x20000608   Number   0  startup_stm32f103xb.o(STACK)
```

对照这四行就能立刻核验：`g_lookup_table` 落在 `0x0800xxxx`（Flash 常量区，没有白吃 SRAM），`g_retry_limit` 与 `g_rx_buffer` 落在 `0x2000xxxx`（SRAM 变量区），且 `__initial_sp`（初始栈顶）安稳落在 `0x20005000` 以内。

[返回篇内目录](#篇内目录)

## 03 用标准 C 核对四类数据占用与对齐开销

### 03-01 为什么同样几个变量换个声明顺序占的字节数会变？

Cortex-M3 访问 4 字节的 `uint32_t` 时，按 4 字节对齐（地址能被 4 整除）效率最高，所以 C 编译器在结构体和内存布局里默认会自动插入看不见的**填充字节（Padding）**。在只有 20 KiB SRAM 的 STM32F103C8T6 上，如果定义成百上千个结构体数组，不注意字段排布就会白白浪费三分之一内存！

下面这段标准 C99 程序既演示了如何用 `sizeof` 验证结构体对齐节省的内存，也封装了一个用于核算 STM32F103C8T6 Flash 与 SRAM 使用率的实用小函数：

```c
/* 标准 C99 演示：核对结构体会因对齐浪费多少 SRAM，并核算 C8T6 容量余量 */
#include <stdint.h>
#include <stdio.h>

#define F103C8_FLASH_BYTES   65536U /* 64 KiB 主 Flash */
#define F103C8_SRAM_BYTES    20480U /* 20 KiB 片内 SRAM */

/* 顺序杂乱的结构体：每次 1 字节成员后接 4 字节成员，编译器会插入 3 字节空洞 */
typedef struct {
    uint8_t  flag_a; /* 偏移 0，后面填充 3 字节 */
    uint32_t count;  /* 偏移 4 */
    uint8_t  flag_b; /* 偏移 8，末尾填充 3 字节使整体为 4 的倍数 -> 共 12 字节 */
} LooseRecord;

/* 按“从大到小”排列成员：紧凑无浪费，功能完全相同却省下 33% 内存 */
typedef struct {
    uint32_t count;  /* 偏移 0 */
    uint8_t  flag_a; /* 偏移 4 */
    uint8_t  flag_b; /* 偏移 5，末尾仅填充 2 字节 -> 共 8 字节 */
} TightRecord;

static void check_image_budget(uint32_t code, uint32_t ro, uint32_t rw, uint32_t zi)
{
    uint32_t flash_used = code + ro + rw; /* RW 初值副本也要占 Flash */
    uint32_t sram_used  = rw + zi;        /* 运行期变量与堆栈占 SRAM */

    printf("Flash: %u / %u bytes (%s)\n",
           flash_used, F103C8_FLASH_BYTES,
           (flash_used <= F103C8_FLASH_BYTES) ? "OK" : "OVERFLOW");
    printf("SRAM : %u / %u bytes (%s)\n",
           sram_used, F103C8_SRAM_BYTES,
           (sram_used <= F103C8_SRAM_BYTES) ? "OK" : "OVERFLOW");
}

int main(void)
{
    printf("sizeof(LooseRecord)=%zu, sizeof(TightRecord)=%zu\n",
           sizeof(LooseRecord), sizeof(TightRecord));
    check_image_budget(12400U, 4096U, 512U, 3584U);
    return 0;
}
```

实测输出（本机 w64devkit GCC 16.2.0 以 `-std=c99` 编译运行验证，与手算一致）：

```text
sizeof(LooseRecord)=12, sizeof(TightRecord)=8
Flash: 17008 / 65536 bytes (OK)
SRAM : 4096 / 20480 bytes (OK)
```

如果把 `LooseRecord` 开成 `1000` 个元素的全局数组，它会白白多吃掉 `4000` 字节 SRAM（整整吃掉 STM32F103C8T6 近五分之一的片内内存）。养成结构体成员**按类型尺寸从大到小排布**（`uint32_t` -> `uint16_t` -> `uint8_t`）的习惯，零成本就能省下大块内存。

[返回篇内目录](#篇内目录)

## 04 独立核算两份编译报告的 Flash 与 SRAM 占用

### 04-01 给出一组编译统计，能装进 F103C8T6 吗？

请只用纸笔完成下面两道容量与风险核算（STM32F103C8T6 上限：Flash `65536` 字节，SRAM `20480` 字节）：

1. 某工程 Keil 编译后显示：`Code=48000, RO-data=14000, RW-data=4200, ZI-data=12000`。请分别算出它的真实 Flash 占用与真实 SRAM 占用，判断是否能装进 STM32F103C8T6？如果装不下，超出了多少字节？
2. 另一份工程编译报告看起来很充裕：`Code=6200, RO-data=800, RW-data=64, ZI-data=2048`（其中启动文件配置的 `Stack_Size = 0x400`，即 `1024` 字节）。但是同学在一个普通函数 `process_packet()` 内部写了一句局部数组 `uint8_t frame[1536];`。为什么这份工程编译能 0 报错通过，下载上板运行到 `process_packet()` 时却莫名其妙死机或把全局变量改乱？写出两种正确的修改思路。

### 04-02 核对答案与推导

1. **Flash 溢出，SRAM 未溢出，不能装进 STM32F103C8T6**：
   - **真实 Flash 占用**：`Code + RO-data + RW-data = 48000 + 14000 + 4200 = 66200` 字节。因为 `66200 > 65536`，超出了 **`664` 字节**（很多人容易漏加 `RW-data` 而误以为 `62000 <= 65536` 放得下！）。
   - **真实 SRAM 占用**：`RW-data + ZI-data = 4200 + 12000 = 16200` 字节，小于 `20480` 字节，SRAM 还有 `4280` 字节余量。
2. **局部大数组压爆主栈（静态编译统计看不见栈运行期需求）**：
   - **原因**：`uint8_t frame[1536]` 是函数内的普通局部变量，不计入 `RW-data` 和 `ZI-data`，而是进入函数时临时从栈（Stack）扣除 `1536` 字节。但启动文件总共只预留了 `1024` 字节栈空间，一进函数栈指针立刻越过栈底，踩坏相邻的 `.bss`/`.data` 变量或越界触发 `HardFault`。
   - **两种正确修改思路**：
     - 思路一：把大缓冲区改为 `static uint8_t frame[1536];` 或全局变量，让它光明正大地划入 `.bss` 并接受链接器的 SRAM 容量检查（前提是不需要函数重入/递归）。
     - 思路二：如果确实必须放在栈上，在启动文件或链接脚本中把 `Stack_Size` 调大（例如调到 `0x1000` 即 `4096` 字节），留足所有嵌套函数调用与中断压栈的余量。

[返回篇内目录](#篇内目录) · [专题目录](00-README.md) · [STM32 入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

[上一课　最小 STM32 工程的四个核心零件](01-最小STM32工程的四个核心零件.md) · [下一课　ST-Link 烧录配置与 SWD 连接排雷](03-ST-Link烧录配置与SWD连接排雷.md)
