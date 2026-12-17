---
title: 文献导读：ZHCA770 / SLUA618 栅极驱动基本原理
date: 2026-12-17 09:57:00
updated: 2026-12-17 11:00:00
tags:
  - 文献导读
  - TI
  - 栅极驱动
  - 入门
categories:
  - 电机驱动硬件
description: 栅极当电容：P≈f·Qg·V 反推 12V 平均电流；合集 DCDC 口径来源之一。
permalink: 2026/12/17/文献导读-ZHCA770/
---
![概念示意图](/img/motor-drive-hw/lit-zhca770.png)

![过程示意](/img/motor-drive-hw/zhca770-gate-pulse.gif)

## 这篇文献在解决什么问题

MOSFET/IGBT 的栅极本质上要充放电。文献把驱动基本原理讲清楚，并给出平均驱动功率与电流的常用关系。合集《DCDC电流需求》里 12V 平均的主口径，就与这里一脉相承。

**静态图**：每次开关打一包 Qg，乘上频率与驱动电压得到平均功率。

**动图**：电荷包在栅极上填充；频率越高、Qg 越大、Vdrive 越高，12V 平均电流越大。

## 用自己的话记住的公式

<code>P_gate ≈ f_sw · Q_g · V_drive</code>

<code>I_gate,avg ≈ N · Q_g · f_sw</code>（再加静态与其他负载）

峰值边沿电流是另一回事：主要由路径电阻决定，靠旁路电容就近供给，**不要**拿去选 DCDC 连续额定。

## 入门者读完应能做到

- 解释为什么「平均只有几 mA，峰值却可能接近 1 A」。
- 能把 Qg、fsw 代入算出平均电流数量级。
- 设计辅源时先写平均 Iout，再单独设计旁路。

## 相关文章

[DCDC电流需求](/2026/12/17/DCDC电流需求/)

## 公开链接

中文：https://www.ti.com.cn/lit/an/zhca770/zhca770.pdf

英文 SLUA618：请在 TI 检索 SLUA618。
