# Bionic Exoskeleton Arm — ODrive FOC Torque Control & Viscoelastic Muscle Transmission

![Tremor Reduction](https://img.shields.io/badge/Tremor%20Reduction%20Ratio-85%25-brightgreen)
![Latency](https://img.shields.io/badge/Control%20Loop%20Latency-28.5%20ms-1f6feb)
![Damping](https://img.shields.io/badge/Viscoelastic%20Damping-%CE%B6%20%3D%200.92-orange)
![Hardware](https://img.shields.io/badge/Control-ODrive%20FOC%20%2B%20ESP32%20MIT%20Mode-blueviolet)
![License](https://img.shields.io/badge/license-MIT-blue)

A lightweight, compliant upper-limb exoskeleton arm designed for **Parkinson's disease tremor suppression**, **post-stroke & frozen-shoulder rehabilitation**, and **repetitive-strain occupational protection**. The system replaces heavy rigid gearboxes with a **viscoelastic bionic muscle transmission** driven by **ODrive Field-Oriented Control (FOC)** and an **ESP32 real-time Adaptive Notch Filter (ANF)** loop.

- **Full 36-Page Research Paper**: [docs/Bionic_Exoskeleton_Paper.pdf](docs/Bionic_Exoskeleton_Paper.pdf)
- **Scientific Conference Poster (PDF)**: [docs/Bionic_Exoskeleton_Poster.pdf](docs/Bionic_Exoskeleton_Poster.pdf)

---

## Verified Experimental Performance

| Metric | Measured Result | Engineering Impact |
| :--- | :--- | :--- |
| **Average Tremor Reduction Ratio (TRR)** | **85%** (3–10 Hz band) | Active anti-phase cancellation of patient-specific hand tremors |
| **Closed-Loop Control Latency** | **28.5 ms** (sub-reflex response) | Suppresses tremors before involuntary muscular feedback amplifies oscillation |
| **Bionic Transmission Damping Ratio** | **$\zeta = 0.92$** (near critical damping) | **40% reduction in peak-to-peak torque overshoot** vs. rigid linkages |
| **Torque Resolution & Weight Savings** | **0.01 N·m** resolution / **40% lighter** | Rope-driven speed reducer + 3D-printed frame eliminates heavy gearboxes |

---

## System Architecture

```mermaid
flowchart LR
    A["Patient Arm Sensors<br/>sEMG + IMU (3–10 Hz)"] --> B["ESP32 Real-Time Controller<br/>Adaptive Notch Filter (ANF)"]
    B -->|"Anti-Phase + Assist Torque<br/>MIT Control Mode"| C["ODrive FOC Driver<br/>High-Speed Iq Current Loop"]
    C --> D["Rope-Driven Speed Reducer<br/>Zero-Backlash Pulley Stage"]
    D --> E["Viscoelastic Bionic Muscle<br/>Elastic Band Transmission (ζ = 0.92)"]
    E --> F["Compliant Upper-Limb<br/>3D-Printed Exoskeleton"]
    F -.->|"Biomechanical Feedback"| A
```

### Four Synergistic Innovations

1. **Viscoelastic Bionic Muscle Transmission**: High-tension elastic bands emulate biological muscle–tendon units ($M\ddot{\theta} + B\dot{\theta} + k\theta = 0$), providing intrinsic viscoelastic damping ($\zeta = 0.92$) that absorbs impacts and prevents iatrogenic muscle strain.
2. **Active Tremor Suppression via Adaptive Notch Filter (ANF)**: Inspired by active noise cancellation, the controller continuously tracks individual tremor frequency $\hat{\omega}_T$ and phase $\hat{\phi}_T$ in the 3–10 Hz band and injects real-time counter-torque $\tau_{\text{cancel}}(t) = -\hat{A}_T \sin(\hat{\omega}_T t + \hat{\phi}_T)$.
3. **High-Fidelity ODrive FOC + ESP32 MIT Control Mode**: The ESP32 fuses sEMG intent signals (filtering → full-wave rectification → smoothing → normalization/thresholding) with IMU tremor kinematics to compute feedforward MIT torque commands $\tau = \tau_{ff} + K_p(P_{\text{des}} - P) + K_d(V_{\text{des}} - V)$, executed at high bandwidth via ODrive's $I_q$ FOC current loop.
4. **Rope-Driven Zero-Backlash Reducer & Accessible Fabrication**: Eliminates bulky planetary gearboxes via a quiet, cost-effective rope-driven pulley stage mounted on a modular 3D-printed frame designed for clinic and home deployment.

---

## Research Poster Overview

<p align="center">
  <img src="docs/assets/poster.png" alt="Bionic Exoskeleton Arm Scientific Poster" width="880">
</p>

---

## Authors

**Don Lou (Lou Sio Tong)** & **Sin Chak Ken (Xian Ze Qin)** — August 2025.
