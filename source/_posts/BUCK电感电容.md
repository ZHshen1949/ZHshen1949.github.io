---
title: BUCK电感电容
date: 2026-12-17 09:41:00
updated: 2026-12-17 11:00:00
tags:
  - 核算
  - BUCK
  - 辅源
  - 入门
categories:
  - 电机驱动硬件
description: 辅源 CCM BUCK 的 L、Cout、Cin：先看锯齿，再套公式，带完整示例计算。
permalink: 2026/12/17/BUCK电感电容/
---

## 这是什么、为什么要关心

驱动器辅源（如 48 V→12 V）常用连续导通模式（CCM）的 BUCK。电感像**飞轮**：开关切一下，电流不会立刻断，于是出现锯齿纹波。电容负责把输出电压的抖抑制住。

设计时务必用**平均 Iout**（见《DCDC电流需求》），不要把栅极边沿峰值填进来。

![BUCK 电感电流锯齿](/img/motor-drive-hw/buck-il-sawtooth.gif)

**动图在讲什么**

- 导通段：电感电流爬坡。
- 关断段：电流经续流下滑。
- 橙色线：平均输出电流 Iout。

![BUCK 拓扑示意](/img/motor-drive-hw/buck-topology.png)

**图在讲什么**：Vin → 开关 → 电感 L → Vout；续流二极管提供关断通路；Cout 在输出并联。

## 术语人话

| 词 | 人话 |
| --- | --- |
| CCM | 一个周期内电感电流不掉到零 |
| DCM | 轻载时电流会掉到零，公式要另验 |
| ΔIL% | 纹波电流相对 Iout 的百分比，辅源常见 20%–40% |
| η | 效率，用来修正占空比 |

## 公式与符号

占空比：理想 <code>D_ideal = V_out / V_in</code>；效率修正 <code>D = V_out / (η · V_in)</code>

电感：

<code>ΔI_L = (ΔIL%/100) · I_out</code>

<code>L = (V_in − V_out) · (D / f_sw) / ΔI_L</code>

<code>L_rec = L · 电感裕量</code>

CCM 边界参考：

<code>L_CCM,min = V_out · (1 − D_ideal) / (2 · f_sw · I_out)</code>

近似维持 CCM：<code>I_out > ΔI_L / 2</code>

输出电容：把 ΔVout 分给 ESR 与电容；

<code>C_out ≥ ΔI_L / (8 · f_sw · ΔV_cap)</code>，<code>ESR ≤ ΔV_ESR / ΔI_L</code>

可选阶跃：<code>C_step ≥ ΔI_step / (2π · f_bw · ΔV_tr)</code>

<code>C_out,need = max(C_out,cap, C_out,step?) × 电容裕量</code>

输入电容：

<code>C_in ≥ I_out · D · (1 − D) / (f_sw · ΔV_in) × 裕量</code>

<code>I_Cin,rms ≈ I_out √[D(1−D)]</code>

## 完整算例（示例）

**已知（示例模板）**

Vin=48 V，Vout=12 V，Iout=0.06 A（接上一篇含裕量约 60 mA 的教学数），fsw=500 kHz，η=90%，ΔIL%=30%，ΔVout 中留给电容的部分 ΔV_cap=30 mV，ΔVin=200 mV，L 裕量 1.3，C 裕量 1.5。

> 注意：若你在空白模板里看到 Iout=3 A，那只是另一套模板默认；栅极驱动辅源应先按《DCDC电流需求》更新 Iout。

**第一步：占空比**

<code>D = 12 / (0.9 × 48) = 12 / 43.2 ≈ 0.278</code>

<code>D_ideal = 12/48 = 0.25</code>

**第二步：纹波电流与 L**

<code>ΔI_L = 0.30 × 0.06 = 0.018 A</code>

<code>L = (48−12) × (0.278 / 500000) / 0.018</code>

<code>L = 36 × 5.56×10⁻⁷ / 0.018 ≈ 2.00×10⁻⁵ / 0.018 ≈ 1.11×10⁻³ H ≈ 1.11 mH</code>

<code>L_rec = 1.11 × 1.3 ≈ 1.44 mH</code>

**第三步：CCM 粗检**

<code>ΔI_L/2 = 0.009 A</code>，Iout=0.06 > 0.009，本例仍偏 CCM；若 Iout 更小要警惕 DCM。

**第四步：Cout**

<code>C_out ≥ 0.018 / (8 × 500000 × 0.030) = 0.018 / 120000 = 1.5×10⁻⁷ F = 0.15 µF</code>

乘裕量 1.5 → 约 0.23 µF 起。实际还要看 ESR、阶跃与陶瓷选型，往往会取更大并就近并联。

**第五步：Cin**

<code>C_in ≥ 0.06 × 0.278 × (1−0.278) / (500000 × 0.2) × 1.5</code>

<code>≈ 0.06 × 0.278 × 0.722 / 100000 × 1.5 ≈ 0.01205 / 100000 × 1.5 ≈ 0.18 µF</code> 量级

输入纹波电流：<code>I_Cin,rms ≈ 0.06 × √(0.278×0.722) ≈ 0.06 × 0.448 ≈ 0.027 A</code>

## 判定步骤

1. 确认 Iout 是平均电流（含裕量）。
2. 选 ΔIL%，算 L 与 L_rec。
3. 检查 CCM。
4. 算 Cout/ESR 与 Cin。
5. 宽母线时开关与 Cin 耐压按最坏母线。

## 容易错的地方

- 把栅极峰值填进 Iout。
- 轻载 DCM 仍当 CCM 终值。
- ESR 假设与陶瓷主导方案不匹配。
- 忽略 Cin 纹波电流发热。
