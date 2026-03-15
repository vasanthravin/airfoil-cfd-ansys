# ✈️ CFD Analysis of Airfoil Aerodynamics at Multiple Angles of Attack

[![Ansys Fluent](https://img.shields.io/badge/Solver-Ansys%20Fluent%202021%20R2-orange?style=flat-square)](https://www.ansys.com/products/fluids/ansys-fluent)
[![CFD](https://img.shields.io/badge/Type-Computational%20Fluid%20Dynamics-blue?style=flat-square)]()
[![Turbulence](https://img.shields.io/badge/Models-k--ε%20%7C%20k--ω%20SST-purple?style=flat-square)]()
[![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)]()

---

## 📋 Project Summary

This project presents a 2D steady-state RANS CFD study of an airfoil across six angles of attack (−15° to +20°) using **ANSYS Fluent 2021 R2**. The simulation characterises full aerodynamic performance — lift, drag, and L/D ratio — across the operating envelope including stall, and benchmarks two turbulence models: **k-ε** and **k-ω SST**.

---

## 🔧 Problem Setup

| Parameter | Value |
|---|---|
| Chord length | 1.69 m |
| Domain type | C-Section |
| Angles of attack | −15°, −5°, 0°, 10°, 15°, 20° |
| Solver | Pressure-based, steady-state |
| Turbulence models | k-ε (standard), k-ω SST |
| Geometry tool | ANSYS Design Modeler |
| Solver | ANSYS Fluent 2021 R2 |

---

## 🕸️ Mesh Design

Two meshes were generated and evaluated:

| Mesh | Description | Used |
|------|-------------|:----:|
| **Coarse** | Quad-dominant with inflation layers near surface | ✅ Yes |
| **Fine** | Fully structured uniform quads throughout domain | ❌ No — convergence not achieved |

The **C-Section domain** was selected as it mirrors the curvature of the airfoil, providing a smooth far-field boundary and natural flow separation at the trailing edge.

### Mesh Quality Metrics

| Metric | Min | Max | Average | Std. Dev. |
|--------|-----|-----|---------|-----------|
| Element Quality | −5.007×10⁻⁴ | 0.99947 | 0.308 | 0.330 |
| Skewness | 1.306×10⁻¹⁰ | 0.394 | 0.054 | 0.077 |
| Aspect Ratio | 1.0004 | 76,963 | 573.4 | 3,236.6 |
| Orthogonal Quality | 2.716×10⁻³ | 1.000 | 0.982 | 0.065 |

> ⚠️ Minimum orthogonal quality (2.72×10⁻³) is below 0.01 and flagged by Fluent — localised to a single trailing-edge cell. The high aspect-ratio cells are intentional inflation-layer elements designed to resolve the boundary layer.

---

## 📈 Convergence

Residuals for continuity, x-velocity, y-velocity, k, and ε all dropped below **1×10⁻⁵** within 2,000 iterations. True convergence was assessed by stabilisation of the aerodynamic coefficients:

| Coefficient | Convergence iteration |
|-------------|----------------------|
| C_D | ~400 |
| C_L | ~1,000 |

> Residual drop alone is not a sufficient convergence criterion in aerodynamic simulations — stable C_L and C_D values are the engineering standard.

---

## 📊 Results

### Aerodynamic Coefficients — k-ε Model

| α (°) | C_D | C_L | C_L / C_D |
|:-----:|-----|-----|-----------|
| **−15** | 0.07158 | −1.6415 | −22.93 |
| **−5** | 0.03262 | −0.2135 | −6.55 |
| **0** | 0.03234 | 0.6329 | 19.57 |
| **10** | 0.05766 | 2.1789 | **37.79** |
| **15** | 0.09233 | **2.6332** | 28.52 |
| **20** | 0.17516 | 2.4860 | 14.19 |

---

### 📉 Lift Coefficient vs Angle of Attack

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 320" width="700" height="320" style="background:#fff;border-radius:8px;font-family:system-ui,sans-serif">
  <rect width="700" height="320" rx="8" fill="#fff" stroke="#e0e0e0" stroke-width="1"/>
  <rect x="70" y="30" width="600" height="235" fill="#fafafa" stroke="#e8e8e8" stroke-width="1"/>
  <text x="350" y="18" text-anchor="middle" font-size="13" font-weight="600" fill="#222">Lift Coefficient vs Angle of Attack</text>
  <text x="350" y="312" text-anchor="middle" font-size="11" fill="#666">Angle of Attack α (°)</text>
  <text x="14" y="160" text-anchor="middle" font-size="11" fill="#666" transform="rotate(-90,14,160)">C_L</text>
  <line x1="70" y1="30" x2="70" y2="265" stroke="#aaa" stroke-width="1.5"/>
  <line x1="70" y1="265" x2="670" y2="265" stroke="#aaa" stroke-width="1.5"/>
  <line x1="70" y1="265.0" x2="670" y2="265.0" stroke="#e8e8e8" stroke-width="1"/>
<line x1="70" y1="219.8" x2="670" y2="219.8" stroke="#e8e8e8" stroke-width="1"/>
<line x1="70" y1="174.6" x2="670" y2="174.6" stroke="#e8e8e8" stroke-width="1"/>
<line x1="70" y1="129.4" x2="670" y2="129.4" stroke="#e8e8e8" stroke-width="1"/>
<line x1="70" y1="84.2" x2="670" y2="84.2" stroke="#e8e8e8" stroke-width="1"/>
<line x1="70" y1="39.0" x2="670" y2="39.0" stroke="#e8e8e8" stroke-width="1"/>
<line x1="70" y1="174.6" x2="670" y2="174.6" stroke="#ccc" stroke-width="1" stroke-dasharray="4,3"/>
<line x1="113.9" y1="265" x2="113.9" y2="270" stroke="#888" stroke-width="1"/><text x="113.9" y="282" text-anchor="middle" font-size="11" fill="#555">-15</text>
<line x1="187.1" y1="265" x2="187.1" y2="270" stroke="#888" stroke-width="1"/><text x="187.1" y="282" text-anchor="middle" font-size="11" fill="#555">-10</text>
<line x1="260.2" y1="265" x2="260.2" y2="270" stroke="#888" stroke-width="1"/><text x="260.2" y="282" text-anchor="middle" font-size="11" fill="#555">-5</text>
<line x1="333.4" y1="265" x2="333.4" y2="270" stroke="#888" stroke-width="1"/><text x="333.4" y="282" text-anchor="middle" font-size="11" fill="#555">0</text>
<line x1="406.6" y1="265" x2="406.6" y2="270" stroke="#888" stroke-width="1"/><text x="406.6" y="282" text-anchor="middle" font-size="11" fill="#555">5</text>
<line x1="479.8" y1="265" x2="479.8" y2="270" stroke="#888" stroke-width="1"/><text x="479.8" y="282" text-anchor="middle" font-size="11" fill="#555">10</text>
<line x1="552.9" y1="265" x2="552.9" y2="270" stroke="#888" stroke-width="1"/><text x="552.9" y="282" text-anchor="middle" font-size="11" fill="#555">15</text>
<line x1="626.1" y1="265" x2="626.1" y2="270" stroke="#888" stroke-width="1"/><text x="626.1" y="282" text-anchor="middle" font-size="11" fill="#555">20</text>
<line x1="65" y1="265.0" x2="70" y2="265.0" stroke="#888" stroke-width="1"/><text x="62" y="269.0" text-anchor="end" font-size="11" fill="#555">-2.0</text>
<line x1="65" y1="219.8" x2="70" y2="219.8" stroke="#888" stroke-width="1"/><text x="62" y="223.8" text-anchor="end" font-size="11" fill="#555">-1.0</text>
<line x1="65" y1="174.6" x2="70" y2="174.6" stroke="#888" stroke-width="1"/><text x="62" y="178.6" text-anchor="end" font-size="11" fill="#555">0.0</text>
<line x1="65" y1="129.4" x2="70" y2="129.4" stroke="#888" stroke-width="1"/><text x="62" y="133.4" text-anchor="end" font-size="11" fill="#555">1.0</text>
<line x1="65" y1="84.2" x2="70" y2="84.2" stroke="#888" stroke-width="1"/><text x="62" y="88.2" text-anchor="end" font-size="11" fill="#555">2.0</text>
<line x1="65" y1="39.0" x2="70" y2="39.0" stroke="#888" stroke-width="1"/><text x="62" y="43.0" text-anchor="end" font-size="11" fill="#555">3.0</text>
<polyline points="113.9,248.8 260.2,184.3 333.4,146.0 479.8,76.1 552.9,55.6 626.1,62.3" fill="none" stroke="#185FA5" stroke-width="2.5" stroke-linejoin="round"/>
<circle cx="113.9" cy="248.8" r="5" fill="#185FA5" stroke="white" stroke-width="1.5"/>
<circle cx="260.2" cy="184.3" r="5" fill="#185FA5" stroke="white" stroke-width="1.5"/>
<circle cx="333.4" cy="146.0" r="5" fill="#185FA5" stroke="white" stroke-width="1.5"/>
<circle cx="479.8" cy="76.1" r="5" fill="#185FA5" stroke="white" stroke-width="1.5"/>
<circle cx="552.9" cy="55.6" r="5" fill="#185FA5" stroke="white" stroke-width="1.5"/>
<circle cx="626.1" cy="62.3" r="5" fill="#185FA5" stroke="white" stroke-width="1.5"/>
<line x1="552.9" y1="47.6" x2="552.9" y2="34" stroke="#e53935" stroke-width="1.2" stroke-dasharray="4,3"/>
<text x="558.9" y="46" font-size="10" fill="#e53935">Stall ~16°</text>
<rect x="80" y="35" width="110" height="20" rx="4" fill="#e3f0ff"/>
<rect x="85" y="42" width="18" height="3" rx="1" fill="#185FA5"/>
<text x="108" y="49" font-size="10" fill="#185FA5">k-ε  C_L</text>
</svg>

Linear rise in C_L up to ~15°, followed by a sharp drop at **stall (~16°)** as boundary layer separation overtakes the suction peak.

---

### 📉 Drag Coefficient vs Angle of Attack

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 320" width="700" height="320" style="background:#fff;border-radius:8px;font-family:system-ui,sans-serif">
  <rect width="700" height="320" rx="8" fill="#fff" stroke="#e0e0e0" stroke-width="1"/>
  <rect x="70" y="30" width="600" height="235" fill="#fafafa" stroke="#e8e8e8" stroke-width="1"/>
  <text x="350" y="18" text-anchor="middle" font-size="13" font-weight="600" fill="#222">Drag Coefficient vs Angle of Attack</text>
  <text x="350" y="312" text-anchor="middle" font-size="11" fill="#666">Angle of Attack α (°)</text>
  <text x="14" y="160" text-anchor="middle" font-size="11" fill="#666" transform="rotate(-90,14,160)">C_D</text>
  <line x1="70" y1="30" x2="70" y2="265" stroke="#aaa" stroke-width="1.5"/>
  <line x1="70" y1="265" x2="670" y2="265" stroke="#aaa" stroke-width="1.5"/>
  <line x1="70" y1="265.0" x2="670" y2="265.0" stroke="#e8e8e8" stroke-width="1"/>
<line x1="70" y1="211.6" x2="670" y2="211.6" stroke="#e8e8e8" stroke-width="1"/>
<line x1="70" y1="158.2" x2="670" y2="158.2" stroke="#e8e8e8" stroke-width="1"/>
<line x1="70" y1="104.8" x2="670" y2="104.8" stroke="#e8e8e8" stroke-width="1"/>
<line x1="70" y1="51.4" x2="670" y2="51.4" stroke="#e8e8e8" stroke-width="1"/>
<line x1="113.9" y1="265" x2="113.9" y2="270" stroke="#888" stroke-width="1"/><text x="113.9" y="282" text-anchor="middle" font-size="11" fill="#555">-15</text>
<line x1="187.1" y1="265" x2="187.1" y2="270" stroke="#888" stroke-width="1"/><text x="187.1" y="282" text-anchor="middle" font-size="11" fill="#555">-10</text>
<line x1="260.2" y1="265" x2="260.2" y2="270" stroke="#888" stroke-width="1"/><text x="260.2" y="282" text-anchor="middle" font-size="11" fill="#555">-5</text>
<line x1="333.4" y1="265" x2="333.4" y2="270" stroke="#888" stroke-width="1"/><text x="333.4" y="282" text-anchor="middle" font-size="11" fill="#555">0</text>
<line x1="406.6" y1="265" x2="406.6" y2="270" stroke="#888" stroke-width="1"/><text x="406.6" y="282" text-anchor="middle" font-size="11" fill="#555">5</text>
<line x1="479.8" y1="265" x2="479.8" y2="270" stroke="#888" stroke-width="1"/><text x="479.8" y="282" text-anchor="middle" font-size="11" fill="#555">10</text>
<line x1="552.9" y1="265" x2="552.9" y2="270" stroke="#888" stroke-width="1"/><text x="552.9" y="282" text-anchor="middle" font-size="11" fill="#555">15</text>
<line x1="626.1" y1="265" x2="626.1" y2="270" stroke="#888" stroke-width="1"/><text x="626.1" y="282" text-anchor="middle" font-size="11" fill="#555">20</text>
<line x1="65" y1="265.0" x2="70" y2="265.0" stroke="#888" stroke-width="1"/><text x="62" y="269.0" text-anchor="end" font-size="11" fill="#555">0.00</text>
<line x1="65" y1="211.6" x2="70" y2="211.6" stroke="#888" stroke-width="1"/><text x="62" y="215.6" text-anchor="end" font-size="11" fill="#555">0.05</text>
<line x1="65" y1="158.2" x2="70" y2="158.2" stroke="#888" stroke-width="1"/><text x="62" y="162.2" text-anchor="end" font-size="11" fill="#555">0.10</text>
<line x1="65" y1="104.8" x2="70" y2="104.8" stroke="#888" stroke-width="1"/><text x="62" y="108.8" text-anchor="end" font-size="11" fill="#555">0.15</text>
<line x1="65" y1="51.4" x2="70" y2="51.4" stroke="#888" stroke-width="1"/><text x="62" y="55.4" text-anchor="end" font-size="11" fill="#555">0.20</text>
<polyline points="113.9,188.5 260.2,230.2 333.4,230.5 479.8,203.4 552.9,166.4 626.1,77.9" fill="none" stroke="#993C1D" stroke-width="2.5" stroke-linejoin="round"/>
<circle cx="113.9" cy="188.5" r="5" fill="#993C1D" stroke="white" stroke-width="1.5"/>
<circle cx="260.2" cy="230.2" r="5" fill="#993C1D" stroke="white" stroke-width="1.5"/>
<circle cx="333.4" cy="230.5" r="5" fill="#993C1D" stroke="white" stroke-width="1.5"/>
<circle cx="479.8" cy="203.4" r="5" fill="#993C1D" stroke="white" stroke-width="1.5"/>
<circle cx="552.9" cy="166.4" r="5" fill="#993C1D" stroke="white" stroke-width="1.5"/>
<circle cx="626.1" cy="77.9" r="5" fill="#993C1D" stroke="white" stroke-width="1.5"/>
<rect x="80" y="35" width="110" height="20" rx="4" fill="#fff3ef"/>
<rect x="85" y="42" width="18" height="3" rx="1" fill="#993C1D"/>
<text x="108" y="49" font-size="10" fill="#993C1D">k-ε  C_D</text>
</svg>

Minimum drag occurs near α = 0° (drag bucket). Steep rise beyond ±15° driven by growing separated wake and pressure drag.

---

### 📉 Aerodynamic Efficiency vs Angle of Attack

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 320" width="700" height="320" style="background:#fff;border-radius:8px;font-family:system-ui,sans-serif">
  <rect width="700" height="320" rx="8" fill="#fff" stroke="#e0e0e0" stroke-width="1"/>
  <rect x="70" y="30" width="600" height="235" fill="#fafafa" stroke="#e8e8e8" stroke-width="1"/>
  <text x="350" y="18" text-anchor="middle" font-size="13" font-weight="600" fill="#222">Aerodynamic Efficiency (C_L/C_D) vs Angle of Attack</text>
  <text x="350" y="312" text-anchor="middle" font-size="11" fill="#666">Angle of Attack α (°)</text>
  <text x="14" y="160" text-anchor="middle" font-size="11" fill="#666" transform="rotate(-90,14,160)">C_L / C_D</text>
  <line x1="70" y1="30" x2="70" y2="265" stroke="#aaa" stroke-width="1.5"/>
  <line x1="70" y1="265" x2="670" y2="265" stroke="#aaa" stroke-width="1.5"/>
  <line x1="70" y1="265.0" x2="670" y2="265.0" stroke="#e8e8e8" stroke-width="1"/>
<line x1="70" y1="233.7" x2="670" y2="233.7" stroke="#e8e8e8" stroke-width="1"/>
<line x1="70" y1="202.3" x2="670" y2="202.3" stroke="#e8e8e8" stroke-width="1"/>
<line x1="70" y1="171.0" x2="670" y2="171.0" stroke="#e8e8e8" stroke-width="1"/>
<line x1="70" y1="139.7" x2="670" y2="139.7" stroke="#e8e8e8" stroke-width="1"/>
<line x1="70" y1="108.3" x2="670" y2="108.3" stroke="#e8e8e8" stroke-width="1"/>
<line x1="70" y1="77.0" x2="670" y2="77.0" stroke="#e8e8e8" stroke-width="1"/>
<line x1="70" y1="45.7" x2="670" y2="45.7" stroke="#e8e8e8" stroke-width="1"/>
<line x1="70" y1="171.0" x2="670" y2="171.0" stroke="#ccc" stroke-width="1" stroke-dasharray="4,3"/>
<line x1="113.9" y1="265" x2="113.9" y2="270" stroke="#888" stroke-width="1"/><text x="113.9" y="282" text-anchor="middle" font-size="11" fill="#555">-15</text>
<line x1="187.1" y1="265" x2="187.1" y2="270" stroke="#888" stroke-width="1"/><text x="187.1" y="282" text-anchor="middle" font-size="11" fill="#555">-10</text>
<line x1="260.2" y1="265" x2="260.2" y2="270" stroke="#888" stroke-width="1"/><text x="260.2" y="282" text-anchor="middle" font-size="11" fill="#555">-5</text>
<line x1="333.4" y1="265" x2="333.4" y2="270" stroke="#888" stroke-width="1"/><text x="333.4" y="282" text-anchor="middle" font-size="11" fill="#555">0</text>
<line x1="406.6" y1="265" x2="406.6" y2="270" stroke="#888" stroke-width="1"/><text x="406.6" y="282" text-anchor="middle" font-size="11" fill="#555">5</text>
<line x1="479.8" y1="265" x2="479.8" y2="270" stroke="#888" stroke-width="1"/><text x="479.8" y="282" text-anchor="middle" font-size="11" fill="#555">10</text>
<line x1="552.9" y1="265" x2="552.9" y2="270" stroke="#888" stroke-width="1"/><text x="552.9" y="282" text-anchor="middle" font-size="11" fill="#555">15</text>
<line x1="626.1" y1="265" x2="626.1" y2="270" stroke="#888" stroke-width="1"/><text x="626.1" y="282" text-anchor="middle" font-size="11" fill="#555">20</text>
<line x1="65" y1="265.0" x2="70" y2="265.0" stroke="#888" stroke-width="1"/><text x="62" y="269.0" text-anchor="end" font-size="11" fill="#555">-30</text>
<line x1="65" y1="233.7" x2="70" y2="233.7" stroke="#888" stroke-width="1"/><text x="62" y="237.7" text-anchor="end" font-size="11" fill="#555">-20</text>
<line x1="65" y1="202.3" x2="70" y2="202.3" stroke="#888" stroke-width="1"/><text x="62" y="206.3" text-anchor="end" font-size="11" fill="#555">-10</text>
<line x1="65" y1="171.0" x2="70" y2="171.0" stroke="#888" stroke-width="1"/><text x="62" y="175.0" text-anchor="end" font-size="11" fill="#555">0</text>
<line x1="65" y1="139.7" x2="70" y2="139.7" stroke="#888" stroke-width="1"/><text x="62" y="143.7" text-anchor="end" font-size="11" fill="#555">10</text>
<line x1="65" y1="108.3" x2="70" y2="108.3" stroke="#888" stroke-width="1"/><text x="62" y="112.3" text-anchor="end" font-size="11" fill="#555">20</text>
<line x1="65" y1="77.0" x2="70" y2="77.0" stroke="#888" stroke-width="1"/><text x="62" y="81.0" text-anchor="end" font-size="11" fill="#555">30</text>
<line x1="65" y1="45.7" x2="70" y2="45.7" stroke="#888" stroke-width="1"/><text x="62" y="49.7" text-anchor="end" font-size="11" fill="#555">40</text>
<polyline points="113.9,242.8 260.2,191.5 333.4,109.7 479.8,52.6 552.9,81.6 626.1,126.5" fill="none" stroke="#0F6E56" stroke-width="2.5" stroke-linejoin="round"/>
<circle cx="113.9" cy="242.8" r="5" fill="#0F6E56" stroke="white" stroke-width="1.5"/>
<circle cx="260.2" cy="191.5" r="5" fill="#0F6E56" stroke="white" stroke-width="1.5"/>
<circle cx="333.4" cy="109.7" r="5" fill="#0F6E56" stroke="white" stroke-width="1.5"/>
<circle cx="479.8" cy="52.6" r="5" fill="#0F6E56" stroke="white" stroke-width="1.5"/>
<circle cx="552.9" cy="81.6" r="5" fill="#0F6E56" stroke="white" stroke-width="1.5"/>
<circle cx="626.1" cy="126.5" r="5" fill="#0F6E56" stroke="white" stroke-width="1.5"/>
<line x1="479.8" y1="44.6" x2="479.8" y2="34" stroke="#0F6E56" stroke-width="1.2" stroke-dasharray="4,3"/>
<text x="485.8" y="43" font-size="10" fill="#0F6E56">Peak 37.8 at α=10°</text>
<rect x="80" y="35" width="130" height="20" rx="4" fill="#e6f5f0"/>
<rect x="85" y="42" width="18" height="3" rx="1" fill="#0F6E56"/>
<text x="108" y="49" font-size="10" fill="#0F6E56">k-ε  C_L/C_D</text>
</svg>

Peak efficiency of **C_L/C_D ≈ 37.8 at α = 10°** — the optimal cruise angle for this airfoil under these flow conditions.

---

### 📉 Drag Polar — C_L vs C_D

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 340" width="700" height="340" style="background:#fff;border-radius:8px;font-family:system-ui,sans-serif"><rect width="700" height="340" rx="8" fill="#fff" stroke="#e0e0e0" stroke-width="1"/><rect x="70" y="30" width="600" height="255" fill="#fafafa" stroke="#e8e8e8" stroke-width="1"/><text x="350" y="18" text-anchor="middle" font-size="13" font-weight="600" fill="#222">Drag Polar — C_L vs C_D</text><text x="350" y="332" text-anchor="middle" font-size="11" fill="#666">C_D</text><text x="14" y="170" text-anchor="middle" font-size="11" fill="#666" transform="rotate(-90,14,170)">C_L</text><line x1="70" y1="30" x2="70" y2="285" stroke="#aaa" stroke-width="1.5"/><line x1="70" y1="285" x2="670" y2="285" stroke="#aaa" stroke-width="1.5"/><line x1="70" y1="285.0" x2="670" y2="285.0" stroke="#e8e8e8" stroke-width="1"/><line x1="70" y1="236.0" x2="670" y2="236.0" stroke="#e8e8e8" stroke-width="1"/><line x1="70" y1="186.9" x2="670" y2="186.9" stroke="#e8e8e8" stroke-width="1"/><line x1="70" y1="137.9" x2="670" y2="137.9" stroke="#e8e8e8" stroke-width="1"/><line x1="70" y1="88.8" x2="670" y2="88.8" stroke="#e8e8e8" stroke-width="1"/><line x1="70" y1="39.8" x2="670" y2="39.8" stroke="#e8e8e8" stroke-width="1"/><line x1="70" y1="186.9" x2="670" y2="186.9" stroke="#ccc" stroke-width="1" stroke-dasharray="4,3"/><line x1="70.0" y1="285" x2="70.0" y2="290" stroke="#888" stroke-width="1"/><text x="70.0" y="302" text-anchor="middle" font-size="11" fill="#555">0.02</text><line x1="136.7" y1="285" x2="136.7" y2="290" stroke="#888" stroke-width="1"/><text x="136.7" y="302" text-anchor="middle" font-size="11" fill="#555">0.04</text><line x1="203.3" y1="285" x2="203.3" y2="290" stroke="#888" stroke-width="1"/><text x="203.3" y="302" text-anchor="middle" font-size="11" fill="#555">0.06</text><line x1="270.0" y1="285" x2="270.0" y2="290" stroke="#888" stroke-width="1"/><text x="270.0" y="302" text-anchor="middle" font-size="11" fill="#555">0.08</text><line x1="336.7" y1="285" x2="336.7" y2="290" stroke="#888" stroke-width="1"/><text x="336.7" y="302" text-anchor="middle" font-size="11" fill="#555">0.10</text><line x1="403.3" y1="285" x2="403.3" y2="290" stroke="#888" stroke-width="1"/><text x="403.3" y="302" text-anchor="middle" font-size="11" fill="#555">0.12</text><line x1="470.0" y1="285" x2="470.0" y2="290" stroke="#888" stroke-width="1"/><text x="470.0" y="302" text-anchor="middle" font-size="11" fill="#555">0.14</text><line x1="536.7" y1="285" x2="536.7" y2="290" stroke="#888" stroke-width="1"/><text x="536.7" y="302" text-anchor="middle" font-size="11" fill="#555">0.16</text><line x1="603.3" y1="285" x2="603.3" y2="290" stroke="#888" stroke-width="1"/><text x="603.3" y="302" text-anchor="middle" font-size="11" fill="#555">0.18</text><line x1="65" y1="285.0" x2="70" y2="285.0" stroke="#888" stroke-width="1"/><text x="62" y="289.0" text-anchor="end" font-size="11" fill="#555">-2.0</text><line x1="65" y1="236.0" x2="70" y2="236.0" stroke="#888" stroke-width="1"/><text x="62" y="240.0" text-anchor="end" font-size="11" fill="#555">-1.0</text><line x1="65" y1="186.9" x2="70" y2="186.9" stroke="#888" stroke-width="1"/><text x="62" y="190.9" text-anchor="end" font-size="11" fill="#555">0.0</text><line x1="65" y1="137.9" x2="70" y2="137.9" stroke="#888" stroke-width="1"/><text x="62" y="141.9" text-anchor="end" font-size="11" fill="#555">1.0</text><line x1="65" y1="88.8" x2="70" y2="88.8" stroke="#888" stroke-width="1"/><text x="62" y="92.8" text-anchor="end" font-size="11" fill="#555">2.0</text><line x1="65" y1="39.8" x2="70" y2="39.8" stroke="#888" stroke-width="1"/><text x="62" y="43.8" text-anchor="end" font-size="11" fill="#555">3.0</text><polyline points="241.9,267.4 112.1,197.4 111.1,155.9 195.5,80.1 311.1,57.8 587.2,65.0" fill="none" stroke="#185FA5" stroke-width="2.5" stroke-linejoin="round"/><circle cx="241.9" cy="267.4" r="5" fill="#185FA5" stroke="white" stroke-width="1.5"/><circle cx="112.1" cy="197.4" r="5" fill="#185FA5" stroke="white" stroke-width="1.5"/><circle cx="111.1" cy="155.9" r="5" fill="#185FA5" stroke="white" stroke-width="1.5"/><circle cx="195.5" cy="80.1" r="5" fill="#185FA5" stroke="white" stroke-width="1.5"/><circle cx="311.1" cy="57.8" r="5" fill="#185FA5" stroke="white" stroke-width="1.5"/><circle cx="587.2" cy="65.0" r="5" fill="#185FA5" stroke="white" stroke-width="1.5"/><rect x="80" y="35" width="130" height="20" rx="4" fill="#e3f0ff"/><rect x="85" y="42" width="18" height="3" rx="1" fill="#185FA5"/><text x="108" y="49" font-size="10" fill="#185FA5">k-ε  drag polar</text></svg>

The characteristic parabolic drag polar is reproduced, consistent with attached-flow aerodynamic theory.

---

## 🔬 Turbulence Model Comparison

| α (°) | k-ε C_D | k-ε C_L | k-ω SST C_D | k-ω SST C_L |
|:-----:|---------|---------|------------|------------|
| **−15** | 0.07158 | −1.6415 | 0.10310 | −0.6181 |
| **−5** | 0.03262 | −0.2135 | 0.02162 | 0.2106 |
| **0** | 0.03234 | 0.6329 | 0.03237 | 0.6337 |
| **10** | 0.05766 | 2.1789 | 0.15434 | 1.4281 |
| **15** | 0.09233 | 2.6332 | 0.25589 | 1.7746 |
| **20** | 0.17516 | 2.4860 | 0.37172 | 2.0601 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 320" width="700" height="320" style="background:#fff;border-radius:8px;font-family:system-ui,sans-serif">
  <rect width="700" height="320" rx="8" fill="#fff" stroke="#e0e0e0" stroke-width="1"/>
  <rect x="70" y="30" width="600" height="235" fill="#fafafa" stroke="#e8e8e8" stroke-width="1"/>
  <text x="350" y="18" text-anchor="middle" font-size="13" font-weight="600" fill="#222">Turbulence Model Comparison — C_L vs α</text>
  <text x="350" y="312" text-anchor="middle" font-size="11" fill="#666">Angle of Attack α (°)</text>
  <text x="14" y="160" text-anchor="middle" font-size="11" fill="#666" transform="rotate(-90,14,160)">C_L</text>
  <line x1="70" y1="30" x2="70" y2="265" stroke="#aaa" stroke-width="1.5"/>
  <line x1="70" y1="265" x2="670" y2="265" stroke="#aaa" stroke-width="1.5"/>
  <line x1="70" y1="265.0" x2="670" y2="265.0" stroke="#e8e8e8" stroke-width="1"/>
<line x1="70" y1="219.8" x2="670" y2="219.8" stroke="#e8e8e8" stroke-width="1"/>
<line x1="70" y1="174.6" x2="670" y2="174.6" stroke="#e8e8e8" stroke-width="1"/>
<line x1="70" y1="129.4" x2="670" y2="129.4" stroke="#e8e8e8" stroke-width="1"/>
<line x1="70" y1="84.2" x2="670" y2="84.2" stroke="#e8e8e8" stroke-width="1"/>
<line x1="70" y1="39.0" x2="670" y2="39.0" stroke="#e8e8e8" stroke-width="1"/>
<line x1="70" y1="174.6" x2="670" y2="174.6" stroke="#ccc" stroke-width="1" stroke-dasharray="4,3"/>
<line x1="113.9" y1="265" x2="113.9" y2="270" stroke="#888" stroke-width="1"/><text x="113.9" y="282" text-anchor="middle" font-size="11" fill="#555">-15</text>
<line x1="187.1" y1="265" x2="187.1" y2="270" stroke="#888" stroke-width="1"/><text x="187.1" y="282" text-anchor="middle" font-size="11" fill="#555">-10</text>
<line x1="260.2" y1="265" x2="260.2" y2="270" stroke="#888" stroke-width="1"/><text x="260.2" y="282" text-anchor="middle" font-size="11" fill="#555">-5</text>
<line x1="333.4" y1="265" x2="333.4" y2="270" stroke="#888" stroke-width="1"/><text x="333.4" y="282" text-anchor="middle" font-size="11" fill="#555">0</text>
<line x1="406.6" y1="265" x2="406.6" y2="270" stroke="#888" stroke-width="1"/><text x="406.6" y="282" text-anchor="middle" font-size="11" fill="#555">5</text>
<line x1="479.8" y1="265" x2="479.8" y2="270" stroke="#888" stroke-width="1"/><text x="479.8" y="282" text-anchor="middle" font-size="11" fill="#555">10</text>
<line x1="552.9" y1="265" x2="552.9" y2="270" stroke="#888" stroke-width="1"/><text x="552.9" y="282" text-anchor="middle" font-size="11" fill="#555">15</text>
<line x1="626.1" y1="265" x2="626.1" y2="270" stroke="#888" stroke-width="1"/><text x="626.1" y="282" text-anchor="middle" font-size="11" fill="#555">20</text>
<line x1="65" y1="265.0" x2="70" y2="265.0" stroke="#888" stroke-width="1"/><text x="62" y="269.0" text-anchor="end" font-size="11" fill="#555">-2.0</text>
<line x1="65" y1="219.8" x2="70" y2="219.8" stroke="#888" stroke-width="1"/><text x="62" y="223.8" text-anchor="end" font-size="11" fill="#555">-1.0</text>
<line x1="65" y1="174.6" x2="70" y2="174.6" stroke="#888" stroke-width="1"/><text x="62" y="178.6" text-anchor="end" font-size="11" fill="#555">0.0</text>
<line x1="65" y1="129.4" x2="70" y2="129.4" stroke="#888" stroke-width="1"/><text x="62" y="133.4" text-anchor="end" font-size="11" fill="#555">1.0</text>
<line x1="65" y1="84.2" x2="70" y2="84.2" stroke="#888" stroke-width="1"/><text x="62" y="88.2" text-anchor="end" font-size="11" fill="#555">2.0</text>
<line x1="65" y1="39.0" x2="70" y2="39.0" stroke="#888" stroke-width="1"/><text x="62" y="43.0" text-anchor="end" font-size="11" fill="#555">3.0</text>
<polyline points="113.9,248.8 260.2,184.3 333.4,146.0 479.8,76.1 552.9,55.6 626.1,62.3" fill="none" stroke="#185FA5" stroke-width="2.5" stroke-linejoin="round"/>
<polyline points="113.9,202.5 260.2,165.1 333.4,146.0 479.8,110.1 552.9,94.4 626.1,81.5" fill="none" stroke="#E65100" stroke-width="2" stroke-dasharray="7,4" stroke-linejoin="round"/>
<circle cx="113.9" cy="248.8" r="5" fill="#185FA5" stroke="white" stroke-width="1.5"/>
<circle cx="260.2" cy="184.3" r="5" fill="#185FA5" stroke="white" stroke-width="1.5"/>
<circle cx="333.4" cy="146.0" r="5" fill="#185FA5" stroke="white" stroke-width="1.5"/>
<circle cx="479.8" cy="76.1" r="5" fill="#185FA5" stroke="white" stroke-width="1.5"/>
<circle cx="552.9" cy="55.6" r="5" fill="#185FA5" stroke="white" stroke-width="1.5"/>
<circle cx="626.1" cy="62.3" r="5" fill="#185FA5" stroke="white" stroke-width="1.5"/>
<circle cx="113.9" cy="202.5" r="4" fill="#E65100" stroke="white" stroke-width="1.5"/>
<circle cx="260.2" cy="165.1" r="4" fill="#E65100" stroke="white" stroke-width="1.5"/>
<circle cx="333.4" cy="146.0" r="4" fill="#E65100" stroke="white" stroke-width="1.5"/>
<circle cx="479.8" cy="110.1" r="4" fill="#E65100" stroke="white" stroke-width="1.5"/>
<circle cx="552.9" cy="94.4" r="4" fill="#E65100" stroke="white" stroke-width="1.5"/>
<circle cx="626.1" cy="81.5" r="4" fill="#E65100" stroke="white" stroke-width="1.5"/>
<rect x="400" y="35" width="260" height="40" rx="4" fill="#f5f5f5" stroke="#e0e0e0" stroke-width="0.5"/>
<rect x="410" y="44" width="20" height="3" rx="1" fill="#185FA5"/>
<text x="436" y="50" font-size="10" fill="#185FA5">k-ε</text>
<line x1="470" y1="46" x2="490" y2="46" stroke="#E65100" stroke-width="2" stroke-dasharray="5,3"/>
<text x="496" y="50" font-size="10" fill="#E65100">k-ω SST</text>
</svg>

The k-ω SST model predicts consistently higher drag at large |α|, where adverse pressure gradients and near-wall separation are most significant. Both models agree well near α = 0°. The divergence at extreme angles is expected — k-ω SST blends near-wall k-ω behaviour with free-stream k-ε, making it better suited to separated flows, while the standard k-ε model tends to under-predict separation in strong adverse pressure gradient regions.

---

## 🌀 Flow Visualisation Summary

| α | Key Observation |
|---|----------------|
| **−15°** | Strong separation on lower surface; large wake; high drag |
| **−5°** | Mild negative lift; flow mostly attached |
| **0°** | Near-symmetric flow; thin wake; minimum drag |
| **10°** | Accelerated flow over upper surface; strong suction peak |
| **15°** | Near-stall; incipient trailing-edge separation |
| **20°** | Fully stalled; large separated wake; C_L drops |

Vortex formation is clearly visible at the trailing edge as α increases — a result of progressive boundary layer separation migrating forward along the upper surface. The shed vorticity creates the circulation responsible for lift, until separation becomes too large and the lift collapses at stall.

---

## 📌 Conclusions

- **Stall angle:** ~16°, identified from the C_L vs α curve
- **Optimal cruise angle:** α = 10° with C_L/C_D ≈ 37.8
- **Minimum drag:** α = 0°, C_D ≈ 0.0323
- **Model agreement:** k-ε and k-ω SST converge near zero incidence; diverge substantially at high |α| as expected
- Both models reproduce the expected drag polar shape and lift-curve slope characteristic of this airfoil geometry

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| ANSYS Design Modeler 2021 R2 | Geometry creation |
| ANSYS Meshing 2021 R2 | Mesh generation |
| ANSYS Fluent 2021 R2 | CFD solver & post-processing |

---

*2D steady-state RANS airfoil aerodynamics study — k-ε and k-ω SST turbulence models.*
