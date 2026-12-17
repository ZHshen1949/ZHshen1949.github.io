---
title: DCDC电流需求：12V平均、12V峰值与5V平均
date: 2026-12-17 09:42:00
updated: 2026-12-17 11:00:00
tags:
  - 核算
  - DCDC
  - 栅极驱动
  - 入门
categories:
  - 电机驱动硬件
description: 12V 平均定 DCDC 连续能力；12V 峰值是负载侧边沿电流；5V 为各路之和。含完整示例计算。
permalink: 2026/12/17/DCDC电流需求/
---

## 这是什么、为什么要关心

栅极驱动要吃 12 V。很多人第一次选型会被开通瞬间的安培级尖峰吓到，把 12 V 模块选得巨大；另一极端是只看毫安平均，旁路电容却敷衍了事。

正确拆法：

- **平均电流** → 选 DCDC **连续**能力，并作为 BUCK 的 Iout
- **峰值电流** → 旁路电容与驱动器峰值能力；**不是** DCDC 连续额定

类比：**水龙头持续流量** vs **冲马桶瞬间猛冲**。猛冲靠水箱（旁路电容）就近供给，不是把进水管换成消防栓口径。

![栅极峰值与平均电流对比](/img/motor-drive-hw/gate-peak-vs-avg.gif)

**动图在讲什么**

- 橙色尖峰：每次开关边沿的瞬时电流。
- 青色水平线：平均下来很小的电流。
- 下方两块用途：平均选 DCDC；峰值靠旁路。

![平均与峰值用途对照](/img/motor-drive-hw/dcdc-avg-peak-roles.png)

## 术语人话

| 符号/词 | 人话 |
| --- | --- |
| Qg | 开/关一次，栅极大约需要的电荷包大小 |
| fsw | 每秒开关多少次 |
| N_sw | 有多少只开关管在切换（三相桥常按 6） |
| N_par | 每桥臂并联几只 |
| N_sim | 同一瞬间认为有几只在同时开通 |
| R_path | 栅极回路总电阻：外置 Rg + 驱动内阻 + 管内阻 |

## 公式与符号

**12V 平均（ZHCA770 反推）**

<code>P_gate = f_sw · Q_g · V_drive</code>

<code>I_gate,avg = N_sw · N_par · Q_g · f_sw</code>

<code>I_12V,avg = I_gate,avg + I_drv,q + I_12V,other + I_5→12</code>

当 5 V 由 12 V 再降压：

<code>I_5→12 = I_5V,avg · 5 / (12 · η_5)</code>

含裕量：再乘 k（常见默认 1.2）。

**12V 峰值（负载侧，边沿起始全摆幅）**

<code>V_swing = V_drive + |V_neg|</code>

<code>R_path,on = R_g,on + R_drv + R_g,int</code>

<code>I_pk,on = V_swing / R_path,on</code>

<code>I_12V,peak = N_sim · N_par · I_pk,on + I_drv,q + I_12V,peak,other</code>

旁路粗估：<code>ΔV ≈ Q_pulse / C</code>，<code>Q_pulse ≈ N_sim · N_par · Q_g</code>。自举补电脉冲默认未计入。

**5V 平均**

<code>I_5V,avg = I_MCU + I_编码器 + I_通信 + I_采样运放 + I_霍尔/传感器 + I_指示灯 + I_其他</code>

未填按 0。

## 完整算例（示例）

**已知（示例）**

- Qg = 50 nC = 50×10⁻⁹ C
- fsw = 20 kHz
- Nsw = 6，Npar = 1，Nsim = 1
- Vdrive = 12 V，Vneg = 0
- Rg,on = 10 Ω，Rdrv = 2 Ω，Rg,int = 1 Ω
- 驱动静态与其他 12 V 负载暂记 0
- 5 V：MCU 40 mA + 编码器 30 mA + 运放 20 mA = 90 mA（示例；**不是**某芯片手册典型值的承诺）
- 5 V 由 12 V 再降压，η5 = 0.85；裕量 k = 1.2

**第一步：栅极平均**

<code>I_gate,avg = 6 × 1 × 50×10⁻⁹ × 20000 = 6.0 mA</code>

**第二步：5V 折算进 12V**

<code>I_5→12 = 0.090 × 5 / (12 × 0.85) = 0.45 / 10.2 ≈ 0.0441 A = 44.1 mA</code>

**第三步：12V 平均（含裕量）**

<code>I_12V,avg = 6.0 + 0 + 0 + 44.1 = 50.1 mA</code>

<code>含裕量 = 50.1 × 1.2 ≈ 60.1 mA</code>

→ 用 **约 60 mA** 这一档去看 12 V DCDC 连续能力，并写入 BUCK 的 Iout（真实项目若还有风扇/继电器要再加）。

**第四步：12V 峰值**

<code>R_path = 10+2+1 = 13 Ω</code>

<code>I_pk,on = 12/13 ≈ 0.923 A</code>

<code>I_12V,peak ≈ 0.923 A</code>（再加静态/其他峰值）

含裕量约 1.11 A——**只用于旁路与驱动器峰值，不用于选 DCDC 连续额定**。

**第五步：旁路数量级**

<code>Q_pulse ≈ 50 nC</code>。若希望尖峰期间轨压掉落约 0.1 V：

<code>C ≈ Q/ΔV = 50×10⁻⁹ / 0.1 = 0.5 µF</code>

实际还要留裕量、就近摆放多颗陶瓷，这是数量级直觉，不是最终 BOM。

## 判定步骤

1. 凑齐 Qg、Rg、fsw；缺参数不要编造。
2. 12V 平均（含裕量）→ DCDC 连续规格。
3. 12V 峰值 → 旁路与驱动峰值。
4. 填 5V 各路；若来自 12V 则折算。
5. 设计 L/C 时，Iout 写平均，不写峰值。

## 容易错的地方

- 按峰值选 12 V 电源模块。
- 漏算风扇/抱闸/继电器。
- 5 V 由 12 V 供电却不折算。
- 旁路电容离驱动器太远。

延伸阅读：[参考链接](/2026/12/17/参考链接/)（ZHCA770 / SLUA618）、[BUCK电感电容](/2026/12/17/BUCK电感电容/)
