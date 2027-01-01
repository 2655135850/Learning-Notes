# 04 在CODE区查表

[本线目录](00-README.md) · [汇编入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)

用 MOVC 从代码区取一个合法表项，能辨认可达性检查和 8051 的比较语义。

经典 MCS-51 指令集，以 256 字节内部 RAM 的 AT89S52 为目标，Keil A51 V8.01 方言。先按[单步环境](01-单步执行8051.md)构建。独立源码每次只加入一个实验工程，从 C:0100H 开始，使用仿真或纸上推演。

## 篇内目录

- [问题与起点](#01-问题与起点)
  - [为什么 DPTR 指着表，还要先设置 A？](#01-01-为什么-dptr-指着表还要先设置-a)
- [动手与观察](#02-动手与观察)
  - [第四个表项怎样一眼核对？](#02-01-第四个表项怎样一眼核对)
- [原理与排查](#03-原理与排查)
  - [表字节被当成指令了怎么排查？](#03-01-表字节被当成指令了怎么排查)
- [练习与答案](#04-练习与答案)
  - [把下标改成 FFH，怎么走？](#04-01-把下标改成-ffh怎么走)

## 01 问题与起点

### 01-01 为什么 DPTR 指着表，还要先设置 A？

先猜下标 3 读哪个地址。`MOVC A,@A+DPTR` 用 DPTR 作表头，旧 A 是无符号偏移，读回的字节覆盖 A。下标来自输入，先验范围；表项的实际用途对查表算法没有影响。

[返回篇内目录](#篇内目录)

## 02 动手与观察

### 02-01 第四个表项怎样一眼核对？

1. 从清单找到 LAB_TABLE，然后在 MOVC 执行前看 A 与 DPTR，在 C: 窗口核对四个字节。
2. `CJNE` 只在不相等时跳转，同时在无符号 A 小于立即数时置 CY。相等时该例直接去越界出口。用 DATA[34H] 记录是否查表成功。

```asm
        CSEG AT 0100H
        MOV A,#03H
        MOV 34H,#00H       ; 默认查表失败
        CJNE A,#04H,LAB_COMPARE
        SJMP LAB_BAD      ; 等于长度也越界
LAB_COMPARE:
        JNC LAB_BAD       ; 大于长度时 CY=0
        MOV DPTR,#LAB_TABLE
        MOVC A,@A+DPTR    ; 从 CODE 取字节
        INC 34H
        SJMP LAB_HALT
LAB_BAD:
        CLR A
LAB_HALT:
        SJMP LAB_HALT
LAB_TABLE:
        DB 3FH,06H,5BH,4FH
        END
```

| 指令 | 预期 |
| --- | --- |
| MOV、MOV | A=03H，DATA[34H]=0 |
| CJNE、JNC | 跳到 LAB_COMPARE，CY=1，JNC 不跳 |
| MOV DPTR、MOVC | DPTR=LAB_TABLE，A=4FH |
| INC、SJMP | DATA[34H]=1，停在 LAB_HALT |
| 下标为 4 或更大 | 到 LAB_BAD，A=0，DATA[34H]=0，无 MOVC |

[返回篇内目录](#篇内目录)

## 03 原理与排查

### 03-01 表字节被当成指令了怎么排查？

先看 PC 有无越过退出跳转而顺序落入表。DB 在 CODE 段生成数据字节；DW 生成两个字节并按 A51 规则高字节在前；DS 预留地址空间。调试器把整个 CODE 区都解码时，表也可能看起来像指令。项目链接放置时可用 A51 `SEGMENT CODE` 与 `RSEG` 建可重定位段，再用 BL51 清单看最终地址。查表规则见 [Keil MOVC](https://www.keil.com/support/man/docs/is51/is51_movc.asp)。

[返回篇内目录](#篇内目录)

## 04 练习与答案

### 04-01 把下标改成 FFH，怎么走？

仅换第一条的立即数。预测 CJNE 是否跳、CY 和下一条 JNC 的方向。

答案　FFH≠04H，CJNE 跳到 LAB_COMPARE。无符号 FFH 大于 04H，CY=0，所以 JNC 走 LAB_BAD。没有读取 LAB_TABLE+FFH。

[返回篇内目录](#篇内目录)

[本线目录](00-README.md) · [汇编入口](../00-README.md) · [总目录](../../README.md) · [选课](../../../README.md)
