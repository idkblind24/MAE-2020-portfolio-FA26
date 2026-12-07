---
title: "Automobile A/C Conversion: R-134a to R-1234yf"
description: "MAE 2210 portfolio project. Thermodynamic redesign of a vapor-compression A/C cycle after switching from R-134a to R-1234yf at the same cooling capacity and saturation temperatures."
technologies: [Thermodynamics, Vapor-compression cycle, Property tables]
image: /assets/images/ac-cycle.png
imagealt: "Vapor-compression refrigeration cycle with states 1 to 4"
---

**Property sources.** Saturated R-1234yf properties come from the supplied *Temperature Table* (ASHRAE data, 5 °C increments), which has rows exactly at 5 °C and 50 °C, so no interpolation is needed for states 1, 3 and 4. Superheated properties come from the supplied Chemours Opteon YF superheated-vapor table.

**Given (both refrigerants):** $$\dot Q_e = 6.50$$ kW, $$T_e = 5\,^\circ\mathrm{C}$$, $$T_c = 50\,^\circ\mathrm{C}$$, zero superheat, zero subcooling, $$\eta_c = 0.75$$, $$h_4 = h_3$$.

## Part A: Operating pressures

From the R-1234yf saturated-temperature table (T = 5 °C and T = 50 °C rows):

$$
\begin{aligned}
P_1 = P_4 &= P_\text{sat}(5\,^\circ\mathrm{C}) = \mathbf{3.7308\ bar\ abs}\\
P_2 = P_3 &= P_\text{sat}(50\,^\circ\mathrm{C}) = \mathbf{13.023\ bar\ abs}\\
r_p &= \frac{P_2}{P_1} = \frac{13.023}{3.7308} = \mathbf{3.49}
\end{aligned}
$$

**Comparison:** R-134a has $$r_p = 3.64$$. The R-1234yf pressure ratio is about **4.1% lower**, because its evaporator pressure is higher (+2.9%) while its condenser pressure is slightly lower (−1.3%).

## Part B: Thermodynamic states

### State 1: saturated vapor at 5 °C

Read directly from the saturated table (T = 5 °C row, vapor columns):

$$
h_1 = h_g = 366.52\ \mathrm{kJ/kg},\qquad s_1 = s_g = 1.5987\ \mathrm{kJ/(kg\,K)},\qquad v_1 = v_g = 0.048235\ \mathrm{m^3/kg}
$$

### State 3: saturated liquid at 50 °C

$$
h_3 = h_f(50\,^\circ\mathrm{C}) = 269.85\ \mathrm{kJ/kg}
$$

### State 4: expansion-valve outlet

Isenthalpic valve: $$h_4 = h_3 = 269.85\ \mathrm{kJ/kg}$$. At 5 °C: $$h_f = 206.51\ \mathrm{kJ/kg}$$, $$h_g = 366.52\ \mathrm{kJ/kg}$$.

$$
x_4 = \frac{h_4 - h_f}{h_g - h_f} = \frac{269.85 - 206.51}{366.52 - 206.51} = \frac{63.34}{160.01} = \mathbf{0.396}
$$

(R-134a had $$x_4 = 0.329$$, so more of the R-1234yf flashes to vapor in the valve.)

### State 2s: isentropic compressor discharge

Conditions: $$P_{2s} = P_2 = 13.023$$ bar, $$s_{2s} = s_1 = 1.5987\ \mathrm{kJ/(kg\,K)}$$.

**Dome check.** At 50 °C (which is $$T_\text{sat}$$ at 13.023 bar):

$$
s_f = 1.2312,\qquad s_g = 1.6092\ \mathrm{kJ/(kg\,K)}
$$

Since $$s_f < s_{2s} = 1.5987 < s_g$$, **state 2s lies inside the saturation dome** (a slightly wet mixture), not in the superheated region. So the superheated table cannot be used; use the quality instead:

$$
x_{2s} = \frac{s_{2s} - s_f}{s_g - s_f} = \frac{1.5987 - 1.2312}{1.6092 - 1.2312} = \frac{0.3675}{0.3780} = 0.9722
$$

With $$h_f = 269.85$$ and $$h_g = 391.98\ \mathrm{kJ/kg}$$ at 50 °C:

$$
h_{2s} = h_f + x_{2s}(h_g - h_f) = 269.85 + 0.9722(122.13) = \mathbf{388.59\ kJ/kg}
$$

### State 2: actual compressor discharge

$$
h_2 = h_1 + \frac{h_{2s} - h_1}{\eta_c} = 366.52 + \frac{388.59 - 366.52}{0.75} = 366.52 + 29.42 = \mathbf{395.94\ kJ/kg}
$$

Since $$h_2 = 395.94 > h_g = 391.98\ \mathrm{kJ/kg}$$, the *actual* state 2 is **superheated**. Interpolating in the superheated table using the p = 13 bar block ($$T_\text{sat} = 49.93\,^\circ\mathrm{C}$$), the closest tabulated pressure to 13.023 bar (0.2% difference):

| T (°C) | h (kJ/kg) | s (kJ/(kg·K)) |
|:---:|:---:|:---:|
| 50 | 392.0 | 1.6090 |
| 55 | 398.3 | 1.6290 |

$$
T_2 = 50 + (55-50)\frac{395.94 - 392.0}{398.3 - 392.0} = 50 + 5(0.626) \approx 53.1\,^\circ\mathrm{C}
$$

### R-1234yf state table

| State | Description | P (bar abs) | T (°C) | h (kJ/kg) | Other |
|:---:|:---|:---:|:---:|:---:|:---|
| 1 | Sat. vapor, comp. inlet | 3.731 | 5 | 366.52 | s = 1.5987, v = 0.048235 |
| 2s | Isentropic outlet (wet) | 13.023 | 50 | 388.59 | x = 0.972, s = 1.5987 |
| 2 | Actual outlet (superheated) | 13.023 | 53.1 | 395.94 | — |
| 3 | Sat. liquid, cond. outlet | 13.023 | 50 | 269.85 | x = 0 |
| 4 | Valve outlet (two-phase) | 3.731 | 5 | 269.85 | x = 0.396 |

*Units: s in kJ/(kg·K), v in m³/kg.*

## Part C: R-1234yf system performance

$$
\begin{aligned}
q_e &= h_1 - h_4 = 366.52 - 269.85 = \mathbf{96.67\ kJ/kg}\\[3pt]
\dot m_{yf} &= \frac{\dot Q_e}{q_e} = \frac{6.50}{96.67} = \mathbf{0.06724\ kg/s}\\[3pt]
\dot W_c &= \dot m(h_2 - h_1) = 0.06724(395.94 - 366.52) = 0.06724(29.42) = \mathbf{1.98\ kW}\\[3pt]
\mathrm{COP}_R &= \frac{\dot Q_e}{\dot W_c} = \frac{6.50}{1.978} = \mathbf{3.29}\\[3pt]
\dot Q_c &= \dot Q_e + \dot W_c = 6.50 + 1.98 = \mathbf{8.48\ kW}\\[3pt]
\dot V_1 &= \dot m v_1 = (0.06724)(0.048235) = 0.003243\ \mathrm{m^3/s} = \mathbf{11.68\ m^3/h}
\end{aligned}
$$

## Part D: Evaluation of the conversion

### Comparison table

| Quantity | R-134a | R-1234yf | Change |
|:---|:---:|:---:|---:|
| Evaporator pressure (bar abs) | 3.626 | 3.731 | +2.9% |
| Condenser pressure (bar abs) | 13.189 | 13.023 | −1.3% |
| Pressure ratio | 3.64 | 3.49 | −4.1% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.2% |
| Mass flow rate (kg/s) | 0.05031 | 0.06724 | +33.7% |
| Isentropic work, h₂ₛ − h₁ (kJ/kg) | 26.67 | 22.07 | −17.2% |
| Actual work, h₂ − h₁ (kJ/kg) | 35.56 | 29.42 | −17.3% |
| Compressor power (kW) | 1.79 | 1.98 | +10.5% |
| Cooling COP | 3.63 | 3.29 | −9.5% |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +2.3% |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.68 | +14.6% |
| Quality after valve, x₄ | 0.329 | 0.396 | +0.067 |

### Answers

1. **Mass flow rate:** increases by $$\dfrac{0.06724 - 0.05031}{0.05031} = \mathbf{+33.7\%}$$. R-1234yf has a much smaller refrigeration effect per kg (96.7 vs 129.2 kJ/kg), so more mass must be circulated to absorb the same 6.50 kW.

2. **Inlet volumetric flow:** increases by $$\dfrac{11.68 - 10.19}{10.19} = \mathbf{+14.6\%}$$. This is less than the mass-flow increase because R-1234yf vapor at the compressor inlet is denser ($$v_1 = 0.04824$$ vs $$0.05625\ \mathrm{m^3/kg}$$).

3. **Compressor displacement:** with the same $$\eta_v$$ and $$N$$,

   $$
   \frac{V_{d,yf}}{V_{d,134a}} = \frac{\dot V_{1,yf}}{\dot V_{1,134a}} = \frac{11.68}{10.19} = 1.146
   $$

   so the compressor needs about **14.6% more displacement** (or about 14.6% higher speed if displacement is kept).

4. **Compressor power:** increases from 1.79 to 1.98 kW, **+10.5%**. The work per kg is 17% lower, but the 33.7% larger mass flow more than cancels that out.

5. **COP:** drops from 3.63 to 3.29, **−9.5%**. The same cooling costs more compressor power.

6. **Condenser heat rejection:** increases from 8.29 to 8.48 kW, **+2.3%**, since $$\dot Q_c = \dot Q_e + \dot W_c$$ and only the compressor power term grew. The existing condenser should be checked for this slightly larger load.

7. **Operating pressures:** the evaporator (low-side) pressure rises by 0.105 bar (+2.9%); the condenser (high-side) pressure falls by 0.166 bar (−1.3%); the pressure ratio falls from 3.64 to 3.49 (−4.1%). These pressure changes are small, so the existing hoses, seals and pressure ratings are not the main concern.

8. **Why components must change:**
   - *Compressor:* it must move about 15% more inlet volume and about 34% more mass, and draw about 11% more power. That calls for a larger displacement (or higher speed/variable displacement setting) and a check of the drive and clutch. The lower pressure ratio slightly helps volumetric efficiency, but not nearly enough to cover the 15% gap.
   - *Expansion valve:* it must pass 34% more mass flow at a slightly smaller pressure drop (9.29 vs 9.56 bar), and the fluid leaving it is wetter ($$x_4 = 0.396$$ vs $$0.329$$). A TXV sized and calibrated (superheat spring, sensing-bulb charge) for R-134a's pressure/temperature curve will not meter R-1234yf correctly, so the valve orifice and setting must be re-specified.
   - *Wet compression risk:* for R-1234yf, isentropic compression from saturated vapor ends inside the dome ($$x_{2s} = 0.972$$). With real (75%) efficiency the discharge is still superheated (53.1 °C), but only by about 3 K, so in practice a small amount of suction superheat (or an internal heat exchanger) is usually designed in to protect the compressor.

   Even though cooling capacity and saturation temperatures are unchanged, the refrigerant's different latent heat, vapor density, and entropy shape change the required mass flow, volume flow, and work, so the compressor and valve must be resized for the new fluid.

*Note on the baseline:* the supplied R-134a values give $$P_\text{sat}(5\,^\circ\mathrm{C}) = 3.626$$ bar. Standard R-134a data gives about 3.50 bar at 5 °C (3.626 bar corresponds to roughly 6 °C). All comparisons above use the supplied baseline as instructed, so the evaporator-pressure comparison in item 7 should be read with this in mind.

<script src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
