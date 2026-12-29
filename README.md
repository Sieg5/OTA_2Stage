# Two-Stage OTA (180 nm, LTspice)

My first two-stage amplifier design, simulated in LTspice at 1.8 V.

> I later redesigned this amplifier in SKY130 with proper on-chip biasing. See [OTA_Sky130](https://github.com/Sieg5/OTA_Sky130).

![Schematic](OTA_Ckt.png)

## Circuit

- **First stage:** NMOS differential pair (M3, M4) with a PMOS current mirror load (M1, M2) and a tail current source (M5).
- **Second stage:** PMOS driver (M6) with cascode transistors (M8, M9) for higher gain, and an NMOS current source (M7).
- **Compensation:** Rz (75 kΩ) and C (1 pF) in series, from the first-stage output to the node between M6 and M9.
- **Load:** 2 pF.

## Results

| | Value |
|---|---|
| DC gain | 70 dB |
| Unity-gain frequency | 6 MHz |
| Phase margin | about 64° |

![AC analysis](OTA_AcAnalysis.png)

## Limitation

The bias voltages are ideal sources, so the gain changes a lot if they shift by even a few millivolts. The SKY130 version uses current mirrors instead.

## Run it

1. Put `OTA_2Stage.asc` in the same folder as the files from `Library and Symbols`.
2. Open it in LTspice and click **Run**.
3. Plot `Vout` to see the gain and phase.
