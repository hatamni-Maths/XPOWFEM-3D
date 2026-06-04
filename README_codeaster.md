# XPOWFEM-3D — Code_Aster Implementation

**Extended Polynomial Orthogonal Weighted Finite Element Method — 3D Validation**  
Numerical simulation for Section 7 of the paper:

> E. Atamni, O. Koubaiti — *XPOWFEM: A Weighted Enriched Finite Element Framework for Crack Problems with Uniform Fredholm Stability and Three-Dimensional Stress-Intensity-Factor Evaluation*, submitted to *Computers & Structures*, 2026.

---

## Description

This repository contains the Code_Aster implementation of XPOWFEM applied to a three-dimensional cracked cylindrical pipe subjected to combined internal pressure and axial loading. The simulation reproduces all numerical results reported in Section 7 of the paper, including stress-intensity-factor evaluation, path-independence verification, convergence analysis, and conditioning comparison with classical XFEM.

The method implements a defect-correction (point-fixe) iteration that incorporates the distance-based weight function ρ^α directly into the variational formulation, improving both accuracy and conditioning relative to classical XFEM.

---

## Contents

| File | Description |
|---|---|
| `xpowfem.comm` | Code_Aster command file — XPOWFEM defect-correction loop + CALC_G |
| `cracked_pipe_h50.med` | FE mesh — coarse (h = 50 mm) |
| `cracked_pipe_xpowfem_final.med` | FE mesh — refined final mesh used in paper |

---

## Problem description

### Geometry

| Parameter | Value |
|---|---|
| Inner radius Rᵢ | 100 mm |
| Outer radius Rₒ | 110 mm |
| Wall thickness t | 10 mm |
| Pipe length L | 200 mm |
| Crack depth a | 4 mm |
| Relative depth a/t | 0.4 |
| Crack type | Circumferential internal surface crack, plane z = 0 |
| Crack front | Closed circle at r = 104 mm |

### Material

| Parameter | Value |
|---|---|
| Young's modulus E | 210 000 MPa |
| Poisson's ratio ν | 0.3 |

### Loading

| Boundary condition | Value |
|---|---|
| Internal pressure (INNER) | P = 10 MPa |
| Axial force (TOP) | σz = 50 MPa |
| Clamped base (BASE) | DX = DY = DZ = 0 |

### XFEM crack definition

Elliptical crack with equal semi-axes (circular front):
- Semi-axes: 40 mm × 40 mm
- Centre: (100, 0, 100)
- Normal direction: VECT_Y = (0, 0, 1)

---

## XPOWFEM algorithm

The `.comm` file implements a defect-correction fixed-point iteration:

1. **Iteration 0** — classical XFEM solution (u⁰, σ⁰)
2. **Correction loop** — at each iteration k:
   - Compute correction stress: σ_corr = θ · w · σᵏ, where w = 1 − ρ^(α/2)
   - Assemble corrective nodal forces Fc from σ_corr
   - Solve K u^(k+1) = F_ext + Fc (reusing the factorised stiffness matrix)
   - Check convergence: ‖u^(k+1) − uᵏ‖ / ‖u^(k+1)‖ < TOL
3. **Stress-intensity factor** extracted via interaction integral (CALC_G, option CALC_K_G)

| Parameter | Value |
|---|---|
| Weight exponent α | 0.5 |
| Convergence tolerance TOL | 1×10⁻⁶ |
| Maximum iterations | 20 |
| KI extraction contours | 10 points along crack front |
| Integration domain | R_inf = 1 mm, R_sup = 5 mm |

---

## Key results (Section 7)

| Criterion | LEFM (analytical) | XPOWFEM | Classical XFEM |
|---|---|---|---|
| Mean KI [MPa·mm⁰·⁵] | 750.15 | 750.00 | 793.16 |
| Relative error [%] | 0.00 | 0.02 | 5.73 |
| Condition number κ (h=0.5 mm) | — | 7.2×10⁷ | 2.0×10⁹ |
| κXFEM / κXPOW | — | 1 | 28 |

Analytical reference: Tada, Paris & Irwin, *The Stress Analysis of Cracks Handbook*, 3rd ed., ASME Press, 2000.

---

## Requirements

- Code_Aster 16.x or later (open-source, available at [code-aster.org](https://www.code-aster.org))
- Python interface enabled (standard in recent Code_Aster distributions)
- MED format support for mesh reading

### Running the simulation

```bash
as_run xpowfem.comm
```

with `cracked_pipe_xpowfem_final.med` assigned to logical unit 20 in the execution configuration file (`.export`).

---

## Notes

- The weight field w = 1 − ρ^(α/2) is computed nodally from the XFEM level-set field (LTNO) and projected to Gauss points (ELGA) before the correction loop.
- The stiffness matrix K is factorised once (MULT_FRONT) and reused at each iteration, making the defect-correction loop computationally efficient.
- KI values reported in the paper correspond to the median over contours 3–5 of CALC_G, ensuring path-independence.
- The spectral condition number κ(Kα) reported in Section 7 corresponds to the assembled free-dof stiffness matrix after elimination of boundary conditions, as returned by Code_Aster. See Remark 7.1 of the paper for the distinction with the generalized condition number κ(Kα, Mα) of Theorem 5.5.

---

## Citation

If you use these files, please cite:

```
E. Atamni, O. Koubaiti,
XPOWFEM: A Weighted Enriched Finite Element Framework for Crack Problems
with Uniform Fredholm Stability and Three-Dimensional Stress-Intensity-Factor Evaluation,
submitted to Computers & Structures, 2026.
```

---

## License

This code is released under the [MIT License](LICENSE).

---

## Contact

El Houssin Atamni — elhoussinatamni@gmail.com  
Laboratory of Pure Mathematics and Applications (LMPA)  
Faculty of Sciences and Techniques, Errachidia — University Moulay Ismail, Morocco
