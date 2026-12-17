---
title: MOS选型
date: 2026-12-17 09:43:00
updated: 2026-12-17 17:40:00
tags:
  - 选型
  - MOSFET
  - Rdson
  - 入门
categories:
  - 电机驱动硬件
description: 按耐压、电流、Rdson、Qg 与封装一层层筛功率管，并把目标带回损耗与结温；含示例推算。
permalink: 2026/12/17/MOS选型/
---

## 这是什么、为什么要关心

三相桥上的功率 MOSFET 要同时扛住最坏母线电压、连续与脉冲电流，并把导通电阻、栅极电荷控制在热和驱动能接受的范围。选型不是「翻到一个 Id 够大的料号」，而是先定目标窗口，再在候选里筛。

![MOS 选型漏斗](/img/motor-drive-hw/mos-select-filters.png)

**图在讲什么**：从上到下筛——耐压是硬门槛；再电流；再 Rdson；再 Qg；最后封装与热。

## 术语人话

| 词 | 人话 |
| --- | --- |
| Vds | 漏源能扛的电压规格 |
| Id | 电流能力（注意手册条件：温度、脉宽、铜皮） |
| Rdson | 开通后的导通电阻；温度升高通常变大 |
| Qg | 栅极电荷；影响驱动平均电流与开关快慢 |
| 角点 | 最苛刻工况（满充、回馈、低压大电流等） |
| 并联 N_par | 一只扛不住就并多只，但布局要对称 |

## 公式从哪里来

| 符号 | 含义 | 单位 |
| --- | --- | --- |
| V_work | max(母线, 满充, 回馈) | V |
| L_stray | 功率环寄生电感 | H（常写成 nH） |
| I_pulse | 开关时的电流变化幅度 | A |
| t_r | 上升时间 | s（常写成 ns） |
| V_overshoot | 寄生电感打出的尖峰 | V |
| V_stress | 管子实际可能承受的电压 | V |
| k_safety | 连续电流安全系数 | — |
| N_par | 并联只数 | — |

尖峰从 <code>v = L · di/dt</code> 来：

<code>di/dt ≈ I_pulse / t_r</code>

<code>V_overshoot = L_stray · I_pulse / t_r</code>

<code>V_stress = V_work + V_overshoot</code>

耐压下限取两项中更大者：一项是母线乘裕量，一项是应力再留 0.8 的使用比例：

<code>V_ds,min = max(V_bus · 裕量, V_stress / 0.8)</code>

热态电阻的温度必须用开尔文：

<code>T(K) = t(°C) + 273.15</code>

<code>R_DS(on)(T) = R_DS(on)(25°C) · (T / 300)^2.3</code>

### 从系统侧定目标（不要从目录反推）

- 最坏工作母线 <code>V_work = max(V_bus, V_full, V_regen)</code>
- 相电流连续有效值 I_ph,rms、峰值 I_peak、短时过载
- fsw、并联数 N_par
- 允许结温、封装偏好
- 驱动电压、可接受的 Qg

寄生尖峰的算法见上面的 <code>v = L · di/dt</code>。

### 耐压、电流、热态 Rdson 与打分

**耐压档**

<code>V_ds,min = max(V_bus · 裕量, V_stress / 0.8)</code>

再向上取标准电压档。工程经验：若 <code>V_bus ≥ 36 V</code> 且算出的档位落到 60 V，则升到 80 V——避免「48 V 系统默认选 60 V 管」。

**电流**

<code>I_d,cont ≥ I_ph,rms × k_safety / N_par</code>

<code>I_d,pulse ≥ I_pulse × 1.2 / N_par</code>，其中 <code>I_pulse = max(I_peak, I_over · √2)</code>

**温度下的 Rdson**（AN-9010CN 口径）：公式见上。T 为开尔文，热态 Rdson 才进导通损耗。

**目录筛选**：封装允许，且 Vds、Id、Rdson 达标；可选厂家/型号过滤。目录筛选本身不算匹配分。

多因子打分（在器件参数评估里）：

<code>总分 = 0.22·Vds + 0.22·Id + 0.24·Rdson + 0.14·封装热代理 + 0.18·Qg/FoM</code>

Vds 低于需求 → 总分强制 0。

## 逐步代入（示例）

**已知（示例）**

- V_bus = 48 V，满充/回馈使 V_work = 60 V（示例）
- 杂散 L_stray = 20 nH，I_pulse = 60 A，t_r = 50 ns（示例布局量级）
- I_ph,rms = 30 A，I_peak = 60 A，N_par = 1
- 电流安全系数 k_safety = 1.5
- 母线电压裕量按 1.2 做对照

**第一步：先换单位，再算过冲与应力**

<code>t_r = 50 ns = 50 × 10⁻⁹ s</code>

<code>L_stray = 20 nH = 20 × 10⁻⁹ H</code>

<code>di/dt ≈ 60 / 50×10⁻⁹ = 1.2×10⁹ A/s</code>

<code>V_overshoot = 20×10⁻⁹ × 1.2×10⁹ = 24 V</code>

<code>V_stress = 60 + 24 = 84 V</code>

**第二步：Vds 下限**

<code>V_bus·裕量 = 48×1.2 = 57.6 V</code>

<code>V_stress/0.8 = 84/0.8 = 105 V</code>

<code>V_ds,min = max(57.6, 105) = 105 V</code> → 向上取标准档，常见到 **150 V** 一档去搜（具体档位表以你采购体系为准）。

因 V_bus≥36 V，即使有人只按 48 V 算出「60 V 好像够」，也要警惕满充+尖峰——**本例尖峰已明确要求远高于 60 V**。

**第三步：电流下限**

<code>I_d,cont ≥ 30 × 1.5 / 1 = 45 A</code>（注意：手册 Id 条件往往不是你的铜皮与温升）

<code>I_pulse = 60 A</code>，<code>I_d,pulse ≥ 60×1.2 = 72 A</code>（脉冲条件）

**第四步：热态 Rdson 直觉**

若某候选 25°C 的 Rdson = 4.0 mΩ，估计 Tj≈100°C：

<code>T = 373 K</code>，<code>(373/300)^2.3 ≈ (1.243)^2.3 ≈ 1.65</code>

<code>R_hot ≈ 4.0 × 1.65 = 6.6 mΩ</code>

再用它去算导通损耗并回《散热评估》《硬件参数评估》迭代——**选型到这里还没结束**。

**第五步：Qg 对辅源**

若 Qg = 80 nC = 80 × 10⁻⁹ C，fsw = 20 kHz = 20000 Hz，Nsw = 6：

<code>I_gate,avg = 6 × 80×10⁻⁹ × 20000 = 9.6×10⁻³ A = 9.6 mA</code>

若把 nH 或 ns 忘了换成 10⁻⁹，结果会差很多个数量级，代入前先换单位。

回到《DCDC电流需求》看 12V 平均是否仍可接受。

## 结果怎么用

- V_ds,min = 105 V：向上取标准档，常见到 150 V 一档去搜，再按满充与尖峰复核。
- I_d,cont ≥ 45 A、I_d,pulse ≥ 72 A：作为目录筛选的电流下限，注意手册 Id 的测试条件。
- R_hot ≈ 6.6 mΩ：拿去算导通损耗，回《散热评估》《硬件参数评估》迭代。
- I_gate,avg = 9.6 mA：回《DCDC电流需求》核 12V 平均。

## 判定步骤

1. 用满充/回馈/尖峰算 V_ds,min，不要只用额定母线。
2. 按连续与脉冲、并联数定 Id 下限。
3. 由热预算反推可接受的热态 Rdson。
4. 目录按 Vds/Id/Rdson/封装筛。
5. 看 Qg 与并联对称（AKX00067）。
6. 回到损耗与结温：互补 PWM 下单管电流约 I_ph,rms/√2。

## 容易错的地方

- 用手册 Id 或 JEDEC 小铜皮 RθJA 当产品结温依据。
- 只按额定 48 V 选 60 V 管，忽略满充与回馈。
- 并联却共用一门极电阻、源漏铜不对称。
- 把目录筛选当成已经做完热设计。

延伸阅读：[参考链接](/2026/12/17/参考链接/)（AN-9010CN、AKX00067）
