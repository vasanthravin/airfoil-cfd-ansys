# ✈️ Airfoil CFD Analysis — Multiple Angles of Attack

[![Ansys Fluent](https://img.shields.io/badge/Solver-Ansys%20Fluent%202021%20R2-orange?style=flat-square)](https://www.ansys.com/products/fluids/ansys-fluent)
[![CFD](https://img.shields.io/badge/Type-Computational%20Fluid%20Dynamics-blue?style=flat-square)]()
[![Turbulence](https://img.shields.io/badge/Models-k--ε%20%7C%20k--ω%20SST-purple?style=flat-square)]()
[![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)]()

---

## 📋 Project Summary

2D steady-state RANS CFD simulation of an airfoil across six angles of attack (−15° to +20°) using **ANSYS Fluent 2021 R2**. The study characterises lift, drag, and aerodynamic efficiency across the full operating envelope including stall, and compares two turbulence models: **k-ε** and **k-ω SST**.

---

## 🔧 Setup

| Parameter | Value |
|---|---|
| Chord length | 1.69 m |
| Domain type | C-Section |
| Angles of attack | −15°, −5°, 0°, 10°, 15°, 20° |
| Solver | Pressure-based, steady-state |
| Turbulence models | k-ε (standard), k-ω SST |

---

## 🕸️ Mesh

A C-Section domain was used — its curvature matches the airfoil geometry and ensures clean upstream flow and natural trailing-edge separation. Two meshes were tested; the coarse quad-dominant mesh with inflation layers was used for all production runs as the fine mesh failed to converge.

---

## 📊 Results

### Aerodynamic Coefficients — k-ε Model

| α (°) | C_D | C_L | C_L / C_D |
|:-----:|-----|-----|-----------|
| −15 | 0.07158 | −1.6415 | −22.93 |
| −5 | 0.03262 | −0.2135 | −6.55 |
| 0 | 0.03234 | 0.6329 | 19.57 |
| 10 | 0.05766 | 2.1789 | **37.79** |
| 15 | 0.09233 | **2.6332** | 28.52 |
| 20 | 0.17516 | 2.4860 | 14.19 |

---

### Lift Coefficient vs Angle of Attack

![CL vs Alpha](cl_vs_alpha.png)

---

### Drag Coefficient vs Angle of Attack

![CD vs Alpha](cd_vs_alpha.png)

---

### Aerodynamic Efficiency vs Angle of Attack

![CL/CD vs Alpha](clcd_vs_alpha.png)

---

### Drag Polar — C_L vs C_D

![Drag Polar](drag_polar.png)

---

## 🔬 Turbulence Model Comparison

| α (°) | k-ε C_D | k-ε C_L | k-ω SST C_D | k-ω SST C_L |
|:-----:|---------|---------|------------|------------|
| −15 | 0.07158 | −1.6415 | 0.10310 | −0.6181 |
| −5 | 0.03262 | −0.2135 | 0.02162 | 0.2106 |
| 0 | 0.03234 | 0.6329 | 0.03237 | 0.6337 |
| 10 | 0.05766 | 2.1789 | 0.15434 | 1.4281 |
| 15 | 0.09233 | 2.6332 | 0.25589 | 1.7746 |
| 20 | 0.17516 | 2.4860 | 0.37172 | 2.0601 |

![Model Comparison](model_comparison.png)

Both models agree well near α = 0°. Divergence at high |α| is expected — k-ω SST better handles the strong adverse pressure gradients and near-wall separation present at extreme angles of attack.

---

## 🌀 Flow Visualisation

Velocity and pressure contours, pathlines, and velocity vectors were captured at each angle of attack. Trailing-edge vortex formation grows progressively with α as boundary layer separation migrates forward along the upper surface, driving the lift collapse at stall.

| α | Observation |
|---|-------------|
| −15° | Strong lower-surface separation; large wake |
| −5° | Mild negative lift; mostly attached flow |
| 0° | Near-symmetric flow; minimum drag |
| 10° | Strong upper-surface suction peak |
| 15° | Incipient trailing-edge separation |
| 20° | Fully stalled; C_L drops sharply |

---

## 📌 Conclusions

- **Stall angle:** ~16°
- **Peak efficiency:** C_L/C_D ≈ 37.8 at α = 10°
- **Minimum drag:** α = 0°, C_D ≈ 0.0323
- k-ε and k-ω SST converge near zero incidence and diverge at high angles of attack, as expected for separated flows

---

## 🛠️ Tools

| Tool | Purpose |
|------|---------|
| ANSYS Design Modeler 2021 R2 | Geometry |
| ANSYS Meshing 2021 R2 | Mesh generation |
| ANSYS Fluent 2021 R2 | CFD solver & post-processing |

---

*2D steady-state RANS airfoil aerodynamics — k-ε and k-ω SST turbulence models.*
