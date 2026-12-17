---
title: 文献导读：ZHCAE66 / SLVAFT0 母线大容量电容
date: 2026-12-17 09:58:00
updated: 2026-12-17 11:00:00
tags:
  - 文献导读
  - TI
  - 母线电容
  - 入门
categories:
  - 电机驱动硬件
description: 母线 bulk 电容定大小的主导直觉：C≈k·ΔI·T/ΔV；合集以此为主导。
permalink: 2026/12/17/文献导读-ZHCAE66/
---
![概念示意图](/img/motor-drive-hw/lit-zhcae66.png)

![过程示意](/img/motor-drive-hw/zhcae66-concept.gif)

## 这篇文献在解决什么问题

电机驱动局部 bulk 太小则母线晃，太大则成本体积爆炸。ZHCAE66 给出可计算的通用指导：由电流变化、PWM 周期和允许电压摆幅来定容，并对电解提出校正系数思路。

**静态图**：水箱水位类比电压；ΔI、T_PWM、更严的 ΔV 都会把所需 C 推高。

**动图**：三个旋钮（ΔI、T、1/ΔV）变大时，C 需求示意变大。

## 用自己的话记住的公式

理想：<code>C_BULK > ΔI · T_PWM / ΔV</code>

电解实用：<code>C_ΔV = k · ΔI · T_PWM / ΔV</code>，工程常用 <code>k≈3</code>

合集里 <code>C_need</code> 以该口径与高频项等取大；社区能量法只对照。

## 入门者读完应能做到

- 解释为什么「周期越长、允许晃动越小，电容要越大」。
- 分清主导纹波容值与对照能量法。
- 能跟着《母线电容》的示例把数字代入一遍。

## 相关文章

[母线电容](/2026/12/17/母线电容/)、[电容选型](/2026/12/17/电容选型/)

## 公开链接

中文：https://www.ti.com.cn/lit/an/zhcae66/zhcae66.pdf

英文：https://www.ti.com/lit/an/slvaft0/slvaft0.pdf
