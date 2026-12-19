# Gas Sensor Wake-Up Comparator (LTspice)

A 3.3 V Schmitt trigger comparator circuit designed to interface with a resistive gas sensor (e.g., MQ-series) and generate a clean digital `WAKE_UP` signal for a microcontroller without false triggering from noise.

## Circuit Overview
- **Supply Voltage (`VDD`):** 3.3 V
- **Reference Voltage (`V_REF`):** 1.65 V (via 10 kΩ / 10 kΩ divider)
- **Hysteresis Network:** `R5` = 10 kΩ (input), `R6` = 100 kΩ (positive feedback)
- **Comparator:** Ideal rail-to-rail behavioral model (`0 V` / `3.3 V`)

## Simulation Results
A transient triangle-wave sweep (`0 V → 3.3 V → 0 V` over `2 ms`) verifies the Schmitt trigger transfer curve:
- **Upper Trip Point ($V_{TH}$):** ~1.82 V
- **Lower Trip Point ($V_{TL}$):** ~1.48 V
- **Hysteresis Window ($\Delta V_H$):** ~0.33 V

![Hysteresis Loop](docs/hysteresis_loop.png)

## How to Run
1. Open `gas_comparator.cir` in **LTspice**.
2. Click **Run**.
3. Plot `V(wake_up)` and change the horizontal axis quantity from `time` to `V(v_sens)` to view the hysteresis loop.

## Simulation Waveform
LTspice DC sweep of the gas sensor comparator (`gas_comparator.cir.txt`) showing `V(wake_up)` hysteresis switching behavior against `V(v_sens)`.

![Gas Sensor Comparator LTspice Waveform](docs/gas_comparator_hysteresis.png)
