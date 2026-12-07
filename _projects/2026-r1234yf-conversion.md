---
title: "Automobile Air Conditioning: R-134a Baseline and Conversion to R-1234yf"
description: "MAE 2210 Thermodynamics portfolio project. Redesigning an automobile A/C vapor-compression cycle for R-1234yf at the same cooling capacity and saturation temperatures."
technologies: [Thermodynamics, Vapor-compression cycle, Property tables]
image: /assets/images/ac-cycle.png
imagealt: "Vapor-compression refrigeration cycle with states 1 to 4"
---

**Suphia Zhang (sz744)**
12/7/2026

Saturated R-1234yf values are from the supplied saturated temperature table (rows at exactly 5°C and 50°C, so no interpolation needed). Superheated values are from the supplied Chemours Opteon YF superheated vapor table.

**Given:** $$\dot{Q}_e = 6.50$$ kW, $$T_e = 5^\circ$$C, $$T_c = 50^\circ$$C, $$\eta_c = 0.75$$, zero superheat, zero subcooling, $$h_4 = h_3$$

## Part A

**1) From the R-1234yf saturated-temperature table, determine the evaporator pressure at 5°C.**

- Evaporator pressure: $$P_1 = P_4 = P_{sat}(5^\circ\text{C}) = \mathbf{3.731\ bar}$$

**2) Determine the condenser pressure at 50°C.**

- Condenser pressure: $$P_2 = P_3 = P_{sat}(50^\circ\text{C}) = \mathbf{13.023\ bar}$$

**3) Calculate the compressor pressure ratio. Compare it with the R-134a pressure ratio.**

Pressure ratio:

$$
\begin{aligned}
r_p &= \frac{P_2}{P_1}\\[4pt]
r_p &= \frac{13.023\ \text{bar}}{3.731\ \text{bar}}\\[4pt]
r_p &= \mathbf{3.49}
\end{aligned}
$$

Compared to R-134a ($$r_p = 3.64$$):

$$
\frac{3.49 - 3.64}{3.64} \times 100 = \frac{-0.15}{3.64} \times 100 = -4.1\%
$$

The R-1234yf pressure ratio is about 4.1% lower because its evaporator pressure is higher and its condenser pressure is slightly lower than R-134a.

## Part B

**1) State 1: Determine $$h_1$$, $$s_1$$, and $$v_1$$ for saturated R-1234yf vapor at 5°C.**

- Enthalpy: $$h_1 = h_g = \mathbf{366.52\,\frac{kJ}{kg}}$$
- Entropy: $$s_1 = s_g = \mathbf{1.5987\,\frac{kJ}{kg\cdot K}}$$
- Specific volume: $$v_1 = v_g = \mathbf{0.048235\,\frac{m^3}{kg}}$$

**2) State 3: Determine $$h_3$$ for saturated R-1234yf liquid at 50°C.**

- Enthalpy: $$h_3 = h_f = \mathbf{269.85\,\frac{kJ}{kg}}$$

**3) State 4: Apply the isenthalpic expansion-valve relation, $$h_4 = h_3$$. Determine the quality $$x_4$$ at the evaporator pressure.**

- Isenthalpic valve: $$h_4 = h_3 = 269.85\,\frac{\text{kJ}}{\text{kg}}$$
- At 5°C: $$h_f = 206.51\,\frac{\text{kJ}}{\text{kg}},\ h_g = 366.52\,\frac{\text{kJ}}{\text{kg}}$$

Quality:

$$
\begin{aligned}
x_4 &= \frac{h_4 - h_f}{h_g - h_f}\\[4pt]
x_4 &= \frac{269.85 - 206.51}{366.52 - 206.51}\\[4pt]
x_4 &= \frac{63.34}{160.01}\\[4pt]
x_4 &= \mathbf{0.396}
\end{aligned}
$$

R-134a had $$x_4 = 0.329$$, so more of the R-1234yf turns to vapor in the valve.

**4) State 2s: At the condenser pressure, use $$s_{2s} = s_1$$ to determine the isentropic compressor discharge enthalpy $$h_{2s}$$. Check whether this state is in the superheated region or inside the saturation dome.**

- Conditions: $$P_{2s} = P_2 = 13.023$$ bar, $$s_{2s} = s_1 = 1.5987\,\frac{\text{kJ}}{\text{kg}\cdot\text{K}}$$
- At 13.023 bar ($$T_{sat} = 50^\circ$$C): $$s_f = 1.2312\,\frac{\text{kJ}}{\text{kg}\cdot\text{K}},\ s_g = 1.6092\,\frac{\text{kJ}}{\text{kg}\cdot\text{K}}$$

Region check:

$$
s_f = 1.2312 < s_{2s} = 1.5987 < s_g = 1.6092 \implies \text{saturated mixture (inside the dome)}
$$

Since it is inside the dome, the superheated table cannot be used, so find the quality:

$$
\begin{aligned}
x_{2s} &= \frac{s_{2s} - s_f}{s_g - s_f}\\[4pt]
x_{2s} &= \frac{1.5987 - 1.2312}{1.6092 - 1.2312}\\[4pt]
x_{2s} &= \frac{0.3675}{0.3780}\\[4pt]
x_{2s} &= 0.9722
\end{aligned}
$$

At 50°C: $$h_f = 269.85\,\frac{\text{kJ}}{\text{kg}},\ h_g = 391.98\,\frac{\text{kJ}}{\text{kg}}$$

$$
h_{fg} = h_g - h_f = 391.98 - 269.85 = 122.13\,\frac{\text{kJ}}{\text{kg}}
$$

Enthalpy:

$$
\begin{aligned}
h_{2s} &= h_f + x_{2s}\,h_{fg}\\[4pt]
h_{2s} &= 269.85 + 0.9722(122.13)\\[4pt]
h_{2s} &= 269.85 + 118.74\\[4pt]
h_{2s} &= \mathbf{388.59\,\frac{kJ}{kg}}
\end{aligned}
$$

**5) State 2: Use the specified compressor isentropic efficiency of 0.75 to determine the actual discharge enthalpy $$h_2$$.**

Solve the efficiency equation for $$h_2$$:

$$
\begin{aligned}
\eta_c &= \frac{h_{2s} - h_1}{h_2 - h_1}\\[4pt]
h_2 - h_1 &= \frac{h_{2s} - h_1}{\eta_c}\\[4pt]
h_2 &= h_1 + \frac{h_{2s} - h_1}{\eta_c}
\end{aligned}
$$

Plug in:

$$
\begin{aligned}
h_2 &= 366.52 + \frac{388.59 - 366.52}{0.75}\\[4pt]
h_2 &= 366.52 + \frac{22.07}{0.75}\\[4pt]
h_2 &= 366.52 + 29.43\\[4pt]
h_2 &= \mathbf{395.95\,\frac{kJ}{kg}}
\end{aligned}
$$

$$h_2 = 395.95 > h_g = 391.98 \implies$$ actual state 2 is superheated.

Temperature: interpolate in T using the 13 bar superheated block (closest table pressure to 13.023 bar).

At 50°C: $$h = 392.0\,\frac{\text{kJ}}{\text{kg}}$$, at 55°C: $$h = 398.3\,\frac{\text{kJ}}{\text{kg}}$$

$$
\begin{aligned}
\text{fraction} &= \frac{395.95 - 392.0}{398.3 - 392.0} = \frac{3.95}{6.3} = 0.627\\[4pt]
T_2 &= 50 + 0.627(55 - 50)\\[4pt]
T_2 &= 50 + 0.627(5)\\[4pt]
T_2 &= 50 + 3.13\\[4pt]
T_2 &= \mathbf{53.1^\circ C}
\end{aligned}
$$

### R-1234yf state table

| State | Phase | P (bar) | T (°C) | h (kJ/kg) | Other |
|:---:|:---|:---:|:---:|:---:|:---|
| 1 | Sat. vapor | 3.731 | 5 | 366.52 | s = 1.5987, v = 0.048235 |
| 2s | Wet mixture | 13.023 | 50 | 388.59 | x = 0.972, s = 1.5987 |
| 2 | Superheated | 13.023 | 53.1 | 395.95 | |
| 3 | Sat. liquid | 13.023 | 50 | 269.85 | x = 0 |
| 4 | Two-phase | 3.731 | 5 | 269.85 | x = 0.396 |

(s in kJ/(kg·K), v in m³/kg)

## Part C

Calculate the following quantities:

**1) Refrigeration effect, $$q_e = h_1 - h_4$$.**

$$
\begin{aligned}
q_e &= h_1 - h_4\\[4pt]
q_e &= 366.52 - 269.85\\[4pt]
q_e &= \mathbf{96.67\,\frac{kJ}{kg}}
\end{aligned}
$$

**2) Required refrigerant mass flow rate, using $$\dot{Q}_e = 6.50$$ kW.**

$$
\begin{aligned}
\dot{m} &= \frac{\dot{Q}_e}{q_e}\\[4pt]
\dot{m} &= \frac{6.50\,\frac{\text{kJ}}{\text{s}}}{96.67\,\frac{\text{kJ}}{\text{kg}}}\\[4pt]
\dot{m} &= \mathbf{0.06724\,\frac{kg}{s}}
\end{aligned}
$$

**3) Compressor power, $$\dot{W}_c = \dot{m}(h_2 - h_1)$$.**

$$
\begin{aligned}
\dot{W}_c &= \dot{m}(h_2 - h_1)\\[4pt]
\dot{W}_c &= 0.06724(395.95 - 366.52)\\[4pt]
\dot{W}_c &= 0.06724(29.43)\\[4pt]
\dot{W}_c &= 1.979\ \text{kW} \implies \mathbf{1.98\ kW}
\end{aligned}
$$

**4) Cooling COP, $$COP_R = \dot{Q}_e/\dot{W}_c$$.**

$$
\begin{aligned}
COP_R &= \frac{\dot{Q}_e}{\dot{W}_c}\\[4pt]
COP_R &= \frac{6.50}{1.979}\\[4pt]
COP_R &= \mathbf{3.28}
\end{aligned}
$$

**5) Condenser heat-rejection rate, $$\dot{Q}_c = \dot{Q}_e + \dot{W}_c$$.**

$$
\begin{aligned}
\dot{Q}_c &= \dot{Q}_e + \dot{W}_c\\[4pt]
\dot{Q}_c &= 6.50 + 1.979\\[4pt]
\dot{Q}_c &= 8.479\ \text{kW} \implies \mathbf{8.48\ kW}
\end{aligned}
$$

**6) Compressor inlet volumetric flow rate, $$\dot{V}_1 = \dot{m}v_1$$.**

$$
\begin{aligned}
\dot{V}_1 &= \dot{m}\,v_1\\[4pt]
\dot{V}_1 &= 0.06724\,\frac{\text{kg}}{\text{s}} \times 0.048235\,\frac{\text{m}^3}{\text{kg}}\\[4pt]
\dot{V}_1 &= 0.003243\,\frac{\text{m}^3}{\text{s}}\\[4pt]
\dot{V}_1 &= 0.003243 \times 3600 = \mathbf{11.68\,\frac{m^3}{h}}
\end{aligned}
$$

## Part D

Compare the R-1234yf results with the R-134a baseline.

$$
\text{Percent change} = \frac{\text{R-1234yf} - \text{R-134a}}{\text{R-134a}} \times 100
$$

R-134a compressor work per kg (from the baseline):

- Isentropic: $$h_{2s} - h_1 = 277.33 - 250.665 = 26.665\,\frac{\text{kJ}}{\text{kg}}$$
- Actual: $$h_2 - h_1 = 286.22 - 250.665 = 35.555\,\frac{\text{kJ}}{\text{kg}}$$

### Comparison table

| Quantity | R-134a | R-1234yf | Change |
|:---|:---:|:---:|:---:|
| Evaporator pressure (bar) | 3.626 | 3.731 | +2.9% |
| Condenser pressure (bar) | 13.189 | 13.023 | −1.3% |
| Pressure ratio | 3.64 | 3.49 | −4.1% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.2% |
| Mass flow rate (kg/s) | 0.05031 | 0.06724 | +33.7% |
| Isentropic work, h₂ₛ − h₁ (kJ/kg) | 26.67 | 22.07 | −17.2% |
| Actual work, h₂ − h₁ (kJ/kg) | 35.56 | 29.43 | −17.2% |
| Compressor power (kW) | 1.79 | 1.98 | +10.6% |
| Cooling COP | 3.63 | 3.28 | −9.5% |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +2.3% |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.68 | +14.6% |
| Quality after valve, x₄ | 0.329 | 0.396 | +0.067 |

**1) How much does the required refrigerant mass flow rate change (in percent)?**

$$
\frac{0.06724 - 0.05031}{0.05031} \times 100 = \frac{0.01693}{0.05031} \times 100 = \mathbf{+33.7\%}
$$

R-1234yf absorbs less heat per kg (96.67 vs 129.20 kJ/kg), so more mass has to flow to absorb the same 6.50 kW.

**2) How much does the compressor inlet volumetric flow rate change (in percent)?**

$$
\frac{11.68 - 10.19}{10.19} \times 100 = \frac{1.49}{10.19} \times 100 = \mathbf{+14.6\%}
$$

This is smaller than the mass flow change because R-1234yf vapor at the compressor inlet is denser ($$v_1 = 0.04824$$ vs $$0.05625\,\frac{\text{m}^3}{\text{kg}}$$).

**3) If compressor speed and volumetric efficiency remain unchanged, what change in compressor displacement would be required to maintain the same cooling capacity?**

Same speed and volumetric efficiency, so $$\dot{V}_1 = \eta_v V_d N$$ gives:

$$
\begin{aligned}
\frac{V_{d,yf}}{V_{d,134a}} &= \frac{\dot{V}_{1,yf}}{\dot{V}_{1,134a}}\\[4pt]
\frac{V_{d,yf}}{V_{d,134a}} &= \frac{11.68}{10.19}\\[4pt]
\frac{V_{d,yf}}{V_{d,134a}} &= \mathbf{1.146}
\end{aligned}
$$

The compressor needs about 14.6% more displacement.

**4) How does compressor power change?**

$$
\frac{1.979 - 1.79}{1.79} \times 100 = \frac{0.189}{1.79} \times 100 = \mathbf{+10.6\%}
$$

The work per kg drops by about 17%, but the mass flow goes up by 33.7%, so the total power still increases.

**5) How does the cooling COP change?**

$$
\frac{3.284 - 3.63}{3.63} \times 100 = \frac{-0.346}{3.63} \times 100 = \mathbf{-9.5\%}
$$

The same cooling now takes more compressor power, so the system is less efficient.

**6) How does the condenser heat-rejection requirement change?**

$$
\frac{8.479 - 8.29}{8.29} \times 100 = \frac{0.189}{8.29} \times 100 = \mathbf{+2.3\%}
$$

Since $$\dot{Q}_c = \dot{Q}_e + \dot{W}_c$$ and only $$\dot{W}_c$$ went up, the condenser load only goes up slightly.

**7) Which operating pressures change, and by how much?**

- Evaporator pressure: $$3.731 - 3.626 = +0.105$$ bar, $$\frac{0.105}{3.626} \times 100 = \mathbf{+2.9\%}$$
- Condenser pressure: $$13.023 - 13.189 = -0.166$$ bar, $$\frac{-0.166}{13.189} \times 100 = \mathbf{-1.3\%}$$
- Pressure ratio: $$\frac{3.49 - 3.64}{3.64} \times 100 = \mathbf{-4.1\%}$$

These changes are small, so the hoses, seals, and pressure ratings are not the main concern.

**8) Based on your calculations, explain why changing refrigerant may require changes to the compressor and expansion valve even when the cooling capacity and evaporator temperature are unchanged.**

- **Compressor:** it has to move about 15% more inlet volume and about 34% more mass, and it uses about 11% more power. So it needs a larger displacement (or a higher speed), and the drive and clutch should be checked.
- **Expansion valve:** the pressure drop across the valve is
  - R-134a: 13.189 − 3.626 = 9.563 bar
  - R-1234yf: 13.023 − 3.731 = 9.292 bar

  The valve has to pass 33.7% more mass flow across a slightly smaller pressure drop, and the refrigerant leaving it is wetter ($$x_4 = 0.396$$ vs $$0.329$$). A valve sized for R-134a will not meter R-1234yf correctly, so its opening and setting have to be changed.
- **Wet compression:** for R-1234yf, isentropic compression from saturated vapor ends inside the dome ($$x_{2s} = 0.972$$). With the real 75% efficiency the outlet is still superheated (53.1°C), but only by about 3°C, so in a real system a little suction superheat is usually added to protect the compressor.
- **Overall:** even though the cooling capacity and saturation temperatures stay the same, R-1234yf has a different latent heat, vapor density, and entropy behavior. This changes the mass flow, volume flow, and work needed, so the compressor and expansion valve have to be resized for the new refrigerant.

<script src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>