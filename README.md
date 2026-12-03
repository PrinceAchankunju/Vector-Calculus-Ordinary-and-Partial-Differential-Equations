Source Code

---
title: "24BSE1211-C: Vector Calculus, Ordinary and Partial Differential Equations"
subtitle: "Interactive Theory-Companion & Computational Mathematics Manual (Structural, Civil & Allied Branches)"
author: "Department of Mathematics | Saintgits College of Engineering (Autonomous)"
date: last-modified
format:
  html:
    theme: cosmo
    toc: true
    toc-depth: 3
    toc-location: left
    number-sections: false
    code-copy: true
filters:
  - pyodide
---

## Institutional Overview & Course Outcomes {.unnumbered}

### Vision & Mission
* **Vision:** To become a globally recognised dynamic institution fostering excellence in education, research and innovation leading to a sustainable and progressive society, while upholding a value system with trust and empowerment at all levels.
* **Mission:**
  * Transform adults into professionals capable of augmenting positive change.
  * Inculcate confidence and commitment by ensuring holistic development.
  * Create an ecosystem that fosters advances in technology, research and innovation.

### Course Outcomes (COs) & OBE Compliance Matrix

| Code | Course Outcome Description | Theory Checkpoint Output | Numerical Algorithm Implemented (CO Mandate) | PO Mapping |
| :--- | :--- | :--- | :--- | :--- |
| **CO1** | Apply the concepts of vector differentiation to compute gradients, divergences, and curl of vector fields and use computational mathematics to implement vector differentiation algorithms. | Symbolic $\nabla f$, $\nabla \cdot \mathbf{F}$, $\nabla \times \mathbf{F}$ | Central Finite-Difference Stencil ($O(h^2)$) | PO1(3), PO2(3), PO4(2), PO5(3), PO9(1) |
| **CO2** | Apply the concept of vector line integrals and conservative vector fields in calculating work, flux, circulation, and scalar potentials along curves, analyzing results graphically and numerically. | Parameterized $\mathbf{F}(\mathbf{r}(t))\cdot \mathbf{r}'(t)$, Curl Test $\nabla \times \mathbf{F} = \mathbf{0}$, Exact Potential $\phi(x,y,z)$ | Composite Trapezoidal Quadrature & Path-Independence Verifier | PO1(3), PO2(3), PO4(2), PO5(3), PO9(1) |
| **CO3** | Solve homogeneous linear ordinary differential equations (ODEs) with constant coefficients analytically and implement numerical time-stepping algorithms. | Auxiliary Roots $m_1, m_2$, Complementary $y_c(t)$, Wronskian $W$ | 4th-Order Runge-Kutta (`RK4`) State-Space Solver | PO1(3), PO2(3), PO4(2), PO5(3), PO9(1) |
| **CO4** | Apply techniques such as variation of parameters and operator method to solve non-homogeneous linear ODEs and implement computational mathematics for solving non-homogeneous linear ODEs numerically. | Operator $\frac{1}{f(D)}$ & Wronskian Particular Integral $y_p(t)$ | Forced `RK4` Structural Wind-Load Simulator | PO1(3), PO2(3), PO4(2), PO5(3), PO9(1) |
| **CO5** | Formulate partial differential equations and solve linear 1D Heat and Wave PDEs using theoretical Separation of Variables and computational Finite-Difference methods. | Separation of Variables Eigenmodes & Stability Numbers ($r \le 0.5$, $\beta \le 1$) | Explicit FTCS Parabolic & CTCS Hyperbolic Finite-Difference Solvers | PO1(3), PO2(3), PO4(2), PO5(3), PO9(1) |

---
