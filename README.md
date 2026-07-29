# 2D RANS CFD & Grid Independence Study on NACA 0012 Airfoil

[![SimScale Project](https://img.shields.io/badge/SimScale-Interactive%203D%20Simulation-blue)](https://www.simscale.com/projects/arismech/naca_0012_verification_project_-_copy_2/)

## 📌 Project Overview
This repository contains a Computational Fluid Dynamics (CFD) investigation and formal Grid Independence Study for high-angle-of-attack flow ($\alpha = 15^\circ$) over a **NACA 0012 airfoil** at $Mach = 0.15$ (incompressible flow regime). 

The primary objective was to perform Verification & Validation (V&V) using the **Grid Convergence Index (GCI)** methodology based on NASA Glenn and ASME guidelines (Celik et al., Stern et al.) to quantify discretization uncertainty.

🔗 **Interactive Cloud Model:** [View Full 3D Setup & Results on SimScale](https://www.simscale.com/projects/arismech/naca_0012_verification_project_-_copy_2/)

---

## 🔬 Methodology & Numerical Setup
* **Flow Solver:** SimScale (Finite Volume Method, SIMPLE algorithm)
* **Turbulence Model:** $k-\omega$ SST (Two-Equation Eddy-Viscosity)
* **Flow Regime:** Steady-state, 2D Pseudo-Domain (1-cell extrusion with `Empty 2D` boundary conditions)
* **Freestream Velocity:** $U_x = 50.3 \text{ m/s}$, $U_z = 13.48 \text{ m/s}$ ($U_{\infty} = 52.07 \text{ m/s}$)
* **Boundary Layer Resolution:** $y^+ \approx 1$ achieved across the airfoil wall for viscous sublayer resolution.

---

## 📐 Grid Independence Study (GCI)
A structured refinement approach was executed using 3 mesh densities with an effective refinement ratio of $r = 1.4$:

| Mesh Level | Cell Count | Lift Coefficient ($C_L$) | Drag Coefficient ($C_D$) |
| :--- | :--- | :--- | :--- |
| **Coarse** | 117,700 | 1.484 | 0.020 |
| **Moderate** | 218,500 | 1.475 | 0.019 |
| **Fine** | 416,600 | 1.510 | 0.019 |

### Discretization Uncertainty
* **Order of Convergence ($p$):** $4.04$
* **Grid Uncertainty ($U_G$):** Estimated at **$1.75\%$** (Stern et al. formulation), confirming bounded discretization errors.
* **Selection:** The **Moderate mesh (218k cells)** was selected as the optimal compromise between computational cost and spatial accuracy.

---

## 🌀 Physical Flow Insights
1. **Stagnation Point Shift:** Located slightly on the lower surface of the leading edge, matching the $15^\circ$ angle of attack physics.
2. **Boundary Layer Separation:** Captured flow separation on the upper suction surface (initiating around the final 20% of the chord) driven by strong adverse pressure gradients.
3. **Residual Oscillations:** Turbulence parameter residuals ($k$, $\omega$) exhibited physical oscillations due to the inherently unsteady nature of the trailing-edge wake separation handled by a steady RANS solver.
4. **Engineering Convergence:** Aerodynamic force coefficients ($C_L, C_D, C_m$) reached complete flat-lining stability.

---

## 📁 Repository Contents
* `README.md`: Project overview, numerical setup parameters, and GCI uncertainty analysis.
* `NACA0012_Aerodynamic_Flow_Analysis_Report.pdf`: Full technical analysis report detailing the methodology, grid convergence study, and fluid dynamic findings.

---

## 📖 References
1. NASA Glenn Research Center, *Examining Spatial (Grid) Convergence*, 2008.
2. Celik, I. B., et al., *Procedure for Estimation and Reporting of Uncertainty Due to Discretization in CFD Applications*, ASME J. Fluids Eng., 2008.
3. Stern, F., et al., *Comprehensive Framework for Verification and Validation of CFD Simulations*, ASME J. Fluids Eng., 2001.
