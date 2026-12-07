---
title: "Automobile Air Conditioning: R-134a Baseline and Conversion to R-1234yf"
description: "MAE 2210 Thermodynamics portfolio project. Redesigning an automobile A/C vapor-compression cycle for R-1234yf at the same cooling capacity and saturation temperatures."
technologies: [Thermodynamics, Vapor-compression cycle, Property tables]
image: /assets/images/ac-cycle.png
imagealt: "Vapor-compression refrigeration cycle with states 1 to 4"
---

<style>
  p, li, td, th { font-size: 1.15rem; line-height: 1.5; }
  p, ul { margin-top: 0.3em; margin-bottom: 0.3em; }
  h2 { margin-top: 1.2em; margin-bottom: 0.4em; }
  h3 { margin-top: 0.9em; margin-bottom: 0.3em; }
  mjx-container { font-size: 115% !important; }
  mjx-container[display="true"] { margin: 0.3em 0 !important; }
</style>

**Suphia Zhang (sz744)** · 12/7/2026

Saturated R-1234yf values are from the supplied saturated temperature table (rows at exactly 5°C and 50°C, so no interpolation needed). Superheated values are from the supplied Chemours Opteon YF superheated vapor table.

**Given:** $$\dot{Q}_e = 6.50$$ kW, $$T_e = 5^\circ$$C, $$T_c = 50^\circ$$C, $$\eta_c = 0.75$$, zero superheat, zero subcooling, $$h_4 = h_3$$

## Part A

**1) Evaporator pressure at 5°C:** $$P_1 = P_4 = P_{sat}(5^\circ\text{C}) = \mathbf{3.731\ bar}$$

**2) Condenser pressure at 50°C:** $$P_2 = P_3 = P_{sat}(50^\circ\text{C}) = \mathbf{13.023\ bar}$$

**3) Pressure ratio, compared with R-134a:**

$$r_p = \frac{P_2}{P_1} = \frac{13.023}{3.731} = \mathbf{3.49} \qquad \text{vs R-134a: } \frac{3.49 - 3.64}{3.64} \times 100 = -4.1\%$$

The R-1234yf pressure ratio is about 4.1% lower because its evaporator pressure is higher and its condenser pressure is slightly lower than R-134a.

## Part B

**1) State 1 (saturated vapor at 5°C):** $$h_1 = h_g = \mathbf{366.52\ kJ/kg}$$, $$s_1 = s_g = \mathbf{1.5987\ kJ/(kg\cdot K)}$$, $$v_1 = v_g = \mathbf{0.048235\ m^3/kg}$$

**2) State 3 (saturated liquid at 50°C):** $$h_3 = h_f = \mathbf{269.85\ kJ/kg}$$

**3) State 4 (expansion-valve outlet):** $$h_4 = h_3 = 269.85$$ kJ/kg. At 5°C, $$h_f = 206.51$$ and $$h_g = 366.52$$ kJ/kg:

$$x_4 = \frac{h_4 - h_f}{h_g - h_f} = \frac{269.85 - 206.51}{366.52 - 206.51} = \frac{63.34}{160.01} = \mathbf{0.396}$$

R-134a had $$x_4 = 0.329$$, so more of the R-1234yf turns to vapor in the valve.

**4) State 2s (isentropic compressor discharge):** $$P_{2s} = 13.023$$ bar, $$s_{2s} = s_1 = 1.5987$$ kJ/(kg·K). At 13.023 bar ($$T_{sat} = 50^\circ$$C), $$s_f = 1.2312$$ and $$s_g = 1.6092$$ kJ/(kg·K).

**Region check:** $$s_f = 1.2312 < s_{2s} = 1.5987 < s_g = 1.6092 \implies$$ **saturated mixture (inside the dome)**, so the superheated table cannot be used. Find the quality:

$$x_{2s} = \frac{s_{2s} - s_f}{s_g - s_f} = \frac{1.5987 - 1.2312}{1.6092 - 1.2312} = \frac{0.3675}{0.3780} = 0.9722$$

At 50°C, $$h_f = 269.85$$ and $$h_g = 391.98$$ kJ/kg, so $$h_{fg} = 122.13$$ kJ/kg:

$$h_{2s} = h_f + x_{2s}\,h_{fg} = 269.85 + 0.9722(122.13) = 269.85 + 118.74 = \mathbf{388.59\ kJ/kg}$$

**5) State 2 (actual discharge, $$\eta_c = 0.75$$):** solving $$\eta_c = \frac{h_{2s} - h_1}{h_2 - h_1}$$ for $$h_2$$:

$$h_2 = h_1 + \frac{h_{2s} - h_1}{\eta_c} = 366.52 + \frac{388.59 - 366.52}{0.75} = 366.52 + 29.43 = \mathbf{395.95\ kJ/kg}$$

$$h_2 = 395.95 > h_g = 391.98 \implies$$ actual state 2 is **superheated**. Interpolating in the 13 bar superheated block (closest to 13.023 bar), with $$h = 392.0$$ at 50°C and $$h = 398.3$$ at 55°C:

$$T_2 = 50 + \frac{395.95 - 392.0}{398.3 - 392.0}(55 - 50) = 50 + 0.627(5) = \mathbf{53.1^\circ C}$$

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

**1) Refrigeration effect:** $$q_e = h_1 - h_4 = 366.52 - 269.85 = \mathbf{96.67\ kJ/kg}$$

**2) Mass flow rate:** $$\dot{m} = \frac{\dot{Q}_e}{q_e} = \frac{6.50\ \text{kJ/s}}{96.67\ \text{kJ/kg}} = \mathbf{0.06724\ kg/s}$$

**3) Compressor power:** $$\dot{W}_c = \dot{m}(h_2 - h_1) = 0.06724(395.95 - 366.52) = 0.06724(29.43) = 1.979 \approx \mathbf{1.98\ kW}$$

**4) Cooling COP:** $$COP_R = \frac{\dot{Q}_e}{\dot{W}_c} = \frac{6.50}{1.979} = \mathbf{3.28}$$

**5) Condenser heat rejection:** $$\dot{Q}_c = \dot{Q}_e + \dot{W}_c = 6.50 + 1.979 = 8.479 \approx \mathbf{8.48\ kW}$$

**6) Compressor inlet volume flow:** $$\dot{V}_1 = \dot{m}\,v_1 = 0.06724 \times 0.048235 = 0.003243\ \text{m}^3\text{/s} = \mathbf{11.68\ m^3/h}$$

## Part D

$$\text{Percent change} = \frac{\text{R-1234yf} - \text{R-134a}}{\text{R-134a}} \times 100$$

R-134a compressor work per kg (from the baseline): isentropic $$h_{2s} - h_1 = 277.33 - 250.665 = 26.665$$ kJ/kg; actual $$h_2 - h_1 = 286.22 - 250.665 = 35.555$$ kJ/kg.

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

**1) Mass flow rate change:** $$\frac{0.06724 - 0.05031}{0.05031} \times 100 = \mathbf{+33.7\%}$$. R-1234yf absorbs less heat per kg (96.67 vs 129.20 kJ/kg), so more mass has to flow to absorb the same 6.50 kW.

**2) Inlet volumetric flow change:** $$\frac{11.68 - 10.19}{10.19} \times 100 = \mathbf{+14.6\%}$$. This is smaller than the mass flow change because R-1234yf vapor at the compressor inlet is denser ($$v_1 = 0.04824$$ vs $$0.05625$$ m³/kg).

**3) Compressor displacement:** with the same speed and volumetric efficiency, $$\dot{V}_1 = \eta_v V_d N$$ gives

$$\frac{V_{d,yf}}{V_{d,134a}} = \frac{\dot{V}_{1,yf}}{\dot{V}_{1,134a}} = \frac{11.68}{10.19} = \mathbf{1.146}$$

so the compressor needs about 14.6% more displacement.

**4) Compressor power change:** $$\frac{1.979 - 1.79}{1.79} \times 100 = \mathbf{+10.6\%}$$. The work per kg drops by about 17%, but the mass flow goes up by 33.7%, so the total power still increases.

**5) COP change:** $$\frac{3.284 - 3.63}{3.63} \times 100 = \mathbf{-9.5\%}$$. The same cooling now takes more compressor power, so the system is less efficient.

**6) Condenser heat rejection change:** $$\frac{8.479 - 8.29}{8.29} \times 100 = \mathbf{+2.3\%}$$. Since $$\dot{Q}_c = \dot{Q}_e + \dot{W}_c$$ and only $$\dot{W}_c$$ went up, the condenser load only goes up slightly.

**7) Operating pressure changes:**
- Evaporator: $$3.731 - 3.626 = +0.105$$ bar ($$\mathbf{+2.9\%}$$)
- Condenser: $$13.023 - 13.189 = -0.166$$ bar ($$\mathbf{-1.3\%}$$)
- Pressure ratio: $$3.64 \to 3.49$$ ($$\mathbf{-4.1\%}$$)

These changes are small, so the hoses, seals, and pressure ratings are not the main concern.

**8) Why the compressor and expansion valve must change:**

**Compressor:** changing the refrigerant may require changes to the compressor because it has to move about 15% more inlet volume and about 34% more mass, and it uses about 11% more power. Therefore, it would need a larger displacement, and the drive and clutch would need to be checked.

**Expansion valve:** the pressure drop across the valve is different: R-134a: $$13.189 - 3.626 = 9.563$$ bar; R-1234yf: $$13.023 - 3.731 = 9.292$$ bar. The valve has to pass more mass flow (33.7% more) across a smaller pressure drop, and the refrigerant leaving it is wetter ($$x_4 = 0.396$$ vs $$0.329$$). A valve sized for R-134a would not let the right amount of R-1234yf through, so its opening size and setting have to be changed.

**Overall:** even though the cooling capacity and saturation temperatures stay the same, R-1234yf has different properties:
- Heat absorbed per kg: $$q_e = 96.67$$ kJ/kg vs $$129.20$$ kJ/kg for R-134a (−25.2%)
- Vapor density at the compressor inlet, $$\rho_1 = 1/v_1$$: R-1234yf $$\rho_1 = \frac{1}{0.048235} = 20.73\ \text{kg/m}^3$$; R-134a $$\rho_1 = \frac{1}{0.05625} = 17.78\ \text{kg/m}^3$$ (+16.6% denser)
- Entropy: R-134a's isentropic outlet is superheated, but R-1234yf's ends inside the dome ($$s_1 = 1.5987 < s_g = 1.6092$$, $$x_{2s} = 0.972$$)

This changes the mass flow, volume flow, and work needed, so the compressor and expansion valve have to be resized for the new refrigerant, as shown by:
- Mass flow rate: +33.7%
- Inlet volumetric flow rate: +14.6% (displacement ratio = 1.146)
- Compressor power: +10.6%
- Work per kg: 29.43 vs 35.56 kJ/kg (−17.2%)

<script src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
