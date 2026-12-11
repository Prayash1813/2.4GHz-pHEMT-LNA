# 2.4GHz-pHEMT-LNA
Design, layout, and Harmonic Balance simulation of a 2.4 GHz Low-Noise Amplifier (ATF-2110/2111 pHEMT) in Keysight ADS.
@'
# Design, Layout, and Simulation of a 2.4 GHz Low-Noise Amplifier (LNA)

**Authors:** Prayash Sahoo (123EE0327) & Abinash Sahu (123EE0328)  
**Supervisor:** Prof. Rakesh Sinha  
**Institution:** Department of Electrical Engineering, National Institute of Technology (NIT) Rourkela  
**EDA Tool:** Keysight Advanced Design System (ADS)

📄 **[Download / View the Full Project Report (PDF)](docs/LNA_final.pdf)**

---

## Overview

This repository presents the circuit architecture, microstrip PCB layout, and simulation results for a **2.4 GHz Low-Noise Amplifier (LNA)** targeting the **2.35–2.45 GHz** ISM band.

Built around an **ATF-2110/ATF-2111 pHEMT** transistor on a **Rogers RO4350** substrate ($\varepsilon_r = 3.66$, $H = 20\text{ mil} / 0.508\text{ mm}$, $35\ \mu\text{m}$ copper), the design flow covers DC curve tracing and bias selection, resistive stabilization, distributed microstrip bias network synthesis, Smith-chart impedance matching, layout-linked co-simulation with ground via stitching, and large-signal Harmonic Balance (HB) non-linear analysis.

---

## Performance Summary (2.4 GHz Layout-Linked Simulation)

| Parameter | Target Specification | Simulated Result | Status |
| :--- | :---: | :---: | :---: |
| **Operating Frequency** | 2.35 – 2.45 GHz | 2.40 GHz | Met |
| **Forward Gain ($S_{21}$)** | $> 14\text{ dB}$ | **15.552 dB** | Met |
| **Input Return Loss ($S_{11}$)** | $< -15\text{ dB}$ | **-11.630 dB** | Not Met |
| **Output Return Loss ($S_{22}$)** | $< -15\text{ dB}$ | **-23.485 dB** | Met |
| **Noise Figure ($NF$)** | $\le 1.4\text{ dB}$ | **1.272 dB** | Met |
| **Stability Factors ($\mu, \mu'$)** | $> 1$ | **1.473, 1.331** | Met |
| **Output 1-dB Compression ($P_{1dB,out}$)** | $> 10\text{ dBm}$ | **$\approx 14.4\text{ dBm}$** ($P_{sat} \approx 17.1\text{ dBm}$) | Met |
| **Output IP3 ($OIP3$)** | $> 20\text{ dBm}$ | **28.309 / 28.327 dBm** | Met |

---

## Circuit Architecture & Design Stages

1. **Active Device & DC Biasing:** ATF-2110/ATF-2111 pHEMT biased at $V_{DS} = 3.0\text{ V}$ and $V_{GS} = -0.4\text{ V}$, drawing $I_{DS} = 47\text{ mA}$ ($P_{DC} = 0.142\text{ W}$) with $NF_{\min} = 0.963\text{ dB}$ at 2.4 GHz.
2. **Stabilization Network:** Shunt RC branch at the gate ($R_3 = 420\ \Omega$ in series with $C_1 = 2.2\text{ pF}$) and a series $15\ \Omega$ resistor ($R_2$) at the drain, ensuring unconditional stability ($\mu = 1.022$, $\mu' = 1.008$ pre-matching; $\mu = 1.473$, $\mu' = 1.331$ post-matching).
3. **Microstrip Bias Network:** Distributed network using `MLIN`, `MTEE_ADS`, `MSTEP`, `MGAP`, and a $470\text{ pF}$ bypass capacitor, exhibiting $-0.015\text{ dB}$ insertion loss at 2.4 GHz and $-28.272\text{ dB}$ attenuation at the 4.8 GHz second harmonic.
4. **Impedance Matching:** Synthesized via the ADS Smith-chart matching utility targeting $\Gamma_S = 0.448\angle 173.445^\circ$ ($Z_S = 19.112 + j2.446\ \Omega$) using open-circuited stubs (`MLOC`) and high-Q DC-blocking capacitors (`CAPQ`).

### Input & Output Microstrip Matching Networks
| Input Matching Network | Output Matching Network |
| :---: | :---: |
| ![Input Matching Network](images/input_matching.png) | ![Output Matching Network](images/output_matching.png) |

---

## PCB Layout (Rogers RO4350)

The physical layout is implemented on a two-layer **Rogers RO4350** laminate ($\varepsilon_r = 3.66$, $20\text{ mil}$ dielectric thickness, $35\ \mu\text{m}$ copper). A dense array of plated through-hole ground vias stitches the top-side ground pour to the bottom ground plane to provide low-inductance source/bypass grounding, suppress parallel-plate modes, and isolate the input and output stages.

![PCB Layout with Ground Vias](images/pcb_layout.png)

---

## Simulation Results

### 1. Post-Layout Small-Signal S-Parameters, Noise Figure & Stability (2.2 – 2.6 GHz)
![Post-Layout S-Parameters and Noise Figure](images/sparameters_nf.png)

### 2. Non-Linear Harmonic Balance: Gain Compression ($P_{1dB}$) & Output Spectrum
* Single-tone sweep at 2.4 GHz ($-30\text{ dBm}$ to $+10\text{ dBm}$, harmonics up to 12 GHz).
* Output $P_{1dB} \approx 14.446\text{ dBm}$ (at $P_{in} = 0\text{ dBm}$) with saturated output power $P_{sat} = 17.085\text{ dBm}$ at $P_{in} = 9\text{ dBm}$.

![Harmonic Balance Compression](images/harmonic_balance.png)

### 3. Linearity: Two-Tone Intermodulation ($OIP3$)
* Two tones at $f_1 = 2.399\text{ GHz}$ and $f_2 = 2.401\text{ GHz}$ ($2\text{ MHz}$ spacing, $-30\text{ dBm}$ per tone).
* Third-order intermodulation products at $2.397\text{ GHz}$ and $2.403\text{ GHz}$ yield $OIP3_{\text{lower}} = 28.309\text{ dBm}$ and $OIP3_{\text{upper}} = 28.327\text{ dBm}$.

![Two-Tone OIP3 Spectrum](images/oip3_twotone.png)

---

## Key Takeaways & Future Work

1. **Input Return Loss Optimization:** $S_{11}$ reaches $-11.630\text{ dB}$ at 2.4 GHz (short of the $-15\text{ dB}$ target) due to the noise-match vs. conjugate-match trade-off. Re-tuning the input stub dimensions via ADS optimization can bring $S_{11} < -15\text{ dB}$ while keeping $NF \le 1.4\text{ dB}$.
2. **Full-Wave EM Verification:** Perform Keysight Momentum electromagnetic co-simulation on the physical layout to capture via inductance, trace cross-coupling, and edge radiation effects.
3. **Fabrication & Measurement:** Fabricate the RO4350 board and validate $S$-parameters, noise figure, $P_{1dB}$, and $OIP3$ using a Vector Network Analyzer (VNA) and Spectrum Analyzer.
'@ | Out-File -FilePath README.md -Encoding utf8
