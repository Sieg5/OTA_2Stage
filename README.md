# Two-Stage Operational Transconductance Amplifier (OTA)

This repository contains the design and simulation of a high-performance, 1.8V two-stage Operational Transconductance Amplifier (OTA) implemented on a 180nm process node using LTspice. The design integrates an NMOS differential input pair, a cascoded second stage for boosted gain, and an RC Miller compensation scheme to ensure excellent frequency stability.


## Circuit Design & Topology

1. First Stage (Differential Gain Stage)
- Input Pair: NMOS transistors (M3 and M4) forming a differential input configuration, biased by a steady current-tail source (M5).
- Active Load: A PMOS current mirror (M0 and M1) converts the differential output to a single-ended signal while maximizing the first-stage voltage gain.

2. Second Stage (Cascode Output Stage)
- Topology: To drastically boost the output impedance and achieve a high gain, the second stage utilizes a cascoded architecture using PMOS (M6, M9) and NMOS (M8, M7)   transistor branches.
- Loading: The amplifier is designed to cleanly drive a heavy 2 pF capacitive load (CL).

3. Frequency Compensation Network
- Miller Stabilization: A 1 pF compensation capacitor (C) bridges the input and output of the high-gain second stage to split the dominant and non-dominant poles.
- RHP Zero Elimination: A 75 kΩ series nulling resistor (Rz) is integrated in the feed-forward path to shift the Right-Half-Plane (RHP) zero to higher frequencies eliminating phase degradation and ensuring a stable 65° phase margin.


## Simulation Results & Stability Characterization
Frequency response behavior is characterized by executing an AC small-signal sweep to evaluate open-loop gain and phase characteristics across frequency domains.

### Bode Plot Analysis
- DC Gain: The low-frequency differential gain baseline measures at 70 dB.
- Gain Crossover: The magnitude profile drops down to 0 dB at a frequency intersection of 6 MHz, establishing the Unity-Gain Bandwidth.
- Phase Margin: At the 0 dB crossover point, the system exhibits a cumulative phase shift of -115°. This yields a total Phase Margin (PM) of: 180° - 115° = 65°.

The smooth phase roll-off and safe phase margin verify that the amplifier remains unconditionally stable under closed-loop configurations.


## How to Run the Simulation
To open, inspect, and run the AC sweep yourself:

1. Clone or download this repository onto your machine.
2. Ensure that OTA_2Stage.asc, the tsmc018.lib file, and the custom cmosp/cmosn symbols reside in the same local folder.
3. Launch LTspice and open OTA_2Stage.asc.
4. Click the Run icon on the main toolbar.
5. Probe the node labeled Vout to observe the gain and phase Bode plots.