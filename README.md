# SrNiO₃ from first principles: a DFT and DFT+U reproduction study

VASP input and output files for the structural, elastic, electronic, magnetic and optical properties of cubic SrNiO₃ (PBE and PBE+U), reproducing a published study.

| | |
|---|---|
| **Author** | Rahiatul Jannat Mim, Department of Physics, University of Dhaka |
| **Contact** | rahiatuljannatmim.du@gmail.com |
| **Type** | Independent computational project (2026) |
| **Code** | VASP 6.1 |
| **Report** | [`SrNiO3_Recalculated.pdf`](SrNiO3_Recalculated.pdf) |

## 1. Purpose and reference

This project is an independent check of the results in:

> M. M. Hasan, A. Kabir, Md. Kamruzzaman, "The structural, elastic, electronic, magnetic and optical properties of SrNiO₃ perovskite: A DFT and DFT+U study", *Results in Physics* **41**, 105920 (2022). https://doi.org/10.1016/j.rinp.2022.105920

It was done to learn the full first-principles workflow (relaxation, self-consistent field, band structure, density of states, elastic constants, equation of state, optics, Hubbard U). It is a reproduction, not a new scientific result. Where my numbers differ from the paper, the differences are reported openly in Section 5.

## 2. Computational details

| Item | Setting |
|---|---|
| Code and potentials | VASP 6.1; PAW potentials Sr_sv, Ni, O |
| Structure | Cubic perovskite, Pm-3m, 5 atoms per cell |
| Functional | GGA-PBE; PBE+U (Dudarev, `LDAUTYPE = 2`) on Ni 3d, U_eff = 2, 5, 6.2, 8, 11 eV |
| Spin | Spin-polarised, ferromagnetic start (`MAGMOM = 0 2 0 0 0`) |
| Plane-wave cutoff | 500 eV |
| k-mesh | 9×9×9 for relaxation and elastic constants; 12×12×12 for SCF/DOS and optics |
| Relaxation | `IBRION = 2`, `ISIF = 3`, `EDIFFG = -0.001` (forces below 0.001 eV/Å), `ISMEAR = 0`, `SIGMA = 0.05`. Repeated (`POSCAR_initial` → `POSCAR_2nd` → `CONTCAR`) to remove Pulay stress |
| SCF and DOS | `EDIFF = 1E-8`, tetrahedron method (`ISMEAR = -5`), `LORBIT = 11`, `NEDOS = 3001` |
| Band structure | Non-self-consistent (`ICHARG = 11`) along a high-symmetry path, reading the charge density of the SCF run |
| Elastic constants (finite differences) | `IBRION = 6`, `ISIF = 3`, `NFREE = 4`, `POTIM = 0.015`; moduli are read from the "TOTAL ELASTIC MODULI" block of `OUTCAR` (kBar) |
| Elastic constants (stress–strain) | Strains of ±0.5 % (`xx`, `xy`) from the equilibrium structure, static runs with `ISMEAR = 1`, `SIGMA = 0.1`; C11, C12 and C44 from the stress response |
| Equation of state | 7 volumes, V/V₀ = 0.94 to 1.06; Vinet fit |
| Optics | `LOPTICS = .TRUE.`, `CSHIFT = 0.1`, `NBANDS = 64`; interband transitions only |

Smearing is not identical in every calculation (see the table above): it differs between the relaxation/elastic runs, the DOS runs and the stress–strain runs. This is a known source of small differences between data sets.

## 3. Repository contents

```
SrNiO3_Recalculated.pdf   full report
PBE/                      plain PBE
  1_relax/                  structure relaxation
  2_scf/                    self-consistent run, DOS
  3_elastic/                finite-difference elastic constants
  4_band/                   band structure (needs the SCF charge density)
PBE_U6.2/                 PBE+U, U_eff = 6.2 eV (same four steps)
U_scan/                   U_eff = 2, 5, 8, 11 eV
  U2/ U5/ U8/ U11/          each with 1_relax, 2_scf, 3_band
elastic_check/            stress–strain elastic constants
  PBE/ PBE_U6.2/            each with eq, xx_m, xx_p, xy_m, xy_p (strain −/+ 0.5 %)
EOS/                      equation of state
  PBE/ PBE_U6.2/            each with V_0.94 ... V_1.06 (7 volumes)
optics/                   dielectric function and absorption
  PBE/ PBE_U6.2/
```

Each calculation folder contains `INCAR`, `KPOINTS`, `POSCAR` and the main outputs (`OUTCAR`, `OSZICAR`, and where relevant `CONTCAR`, `DOSCAR`, `EIGENVAL`, `DYNMAT`).

**Where to find each quantity**

| Quantity | Location |
|---|---|
| Lattice constant, final energy | `*/1_relax/OUTCAR`, `CONTCAR` |
| Ni and total magnetic moments | `*/2_scf/OUTCAR` (magnetization block) |
| Density of states | `*/2_scf/DOSCAR` |
| Band structure | `*/4_band/EIGENVAL` (PBE, PBE+U 6.2); `U_scan/U*/3_band/EIGENVAL` |
| Elastic constants, finite differences | `*/3_elastic/OUTCAR` ("TOTAL ELASTIC MODULI") |
| Elastic constants, stress–strain | `elastic_check/*/` (stress in each `OUTCAR`) |
| Equation of state | `EOS/*/V_*/OSZICAR` (energy per volume) |
| Optical spectra | `optics/*/OUTCAR` (dielectric function) |

**Not included**

- `POTCAR` files: the VASP pseudopotentials are licensed and cannot be redistributed.
- Large binary files (`WAVECAR`, `CHGCAR`, `vasprun.xml`, `WAVEDER`, `PROCAR`) were removed to keep the repository small. The calculations can be regenerated from the inputs provided.

## 4. How to reproduce a calculation

1. Provide your own VASP licence and build the `POTCAR` for Sr_sv, Ni, O (in the order of `POSCAR`).
2. Choose a folder, for example `PBE_U6.2/`, and run in order: `1_relax` → `2_scf` → `3_elastic` and `4_band`.
3. `4_band` must be run **after** `2_scf`, because it reads the SCF charge density (`ICHARG = 11`). Copy `CHGCAR` from `2_scf` into `4_band` first.
4. Use the relaxed `CONTCAR` as the `POSCAR` of the following steps.

## 5. Main results compared with the reference

**Structure and elasticity**

| Quantity | PBE (this work) | PBE (ref.) | PBE+U 6.2 eV (this work) | PBE+U 6.2 eV (ref.) |
|---|---|---|---|---|
| a (Å) | 3.846 | 3.846 | 3.879 | 3.813 |
| Ni–O (Å) | 1.923 | 1.922 | 1.940 | 1.905 |
| C11 (GPa) | 162.0 | 193.2 | 216.2 | 209.0 |
| C12 (GPa) | 132.6 | 123.7 | 63.8 | 115.1 |
| C44 (GPa) | 72.0 | 78.3 | 42.9 | 84.8 |
| B from Cᵢⱼ (GPa) | 142.4 | 146.8 | 114.6 | 146.4 |

PBE elastic constants are from the stress–strain method (`elastic_check/PBE`). PBE+U values are from the finite-difference method (`PBE_U6.2/3_elastic`).

**Electronic and magnetic properties**

- Plain PBE gives a metal in both spin channels.
- A Hubbard U on Ni 3d opens a gap in the spin-down channel only. This gives half-metallic behaviour for U = 5–8 eV (spin-down gap 1.53, 2.25 and 3.08 eV at U = 5, 6.2 and 8 eV), in agreement with the reference.
- Ni magnetic moment (µB), from `*/2_scf/OUTCAR`:

| U (eV) | 2 | 5 | 6.2 | 8 | 11 |
|---|---|---|---|---|---|
| This work | 0.583 | 1.212 | 1.358 | 1.534 | 1.804 |
| Reference | 0.814 | 1.223 | 1.360 | 1.536 | 1.783 |

**Optics** (from `optics/*/OUTCAR`; interband transitions only; the energy grid in `OUTCAR` is coarse, about 0.32 eV):

| Quantity | PBE (this work) | PBE (ref.) | PBE+U 6.2 eV (this work) | PBE+U 6.2 eV (ref.) |
|---|---|---|---|---|
| Strongest absorption peak (eV) | 23.8 | 23.02 | 23.9 | 23.11 |
| Main low-energy ε₂ peak (eV) | 1.59 | 1.54 | 1.26 | 2.96 |
| ε₁ maximum (eV) | 7.6 | 7.36 | 5.7 | 7.88 |
| Reflectivity minimum (eV) | 19.3 | 18.41 | 18.8 | 18.56 |
| R(0) | 0.74 | 0.884 | 0.56 | 0.875 |

PBE agrees well. For PBE+U the ε₂ and ε₁ peaks differ from the reference. R(0) is lower, probably because only interband transitions are included.

## 6. Differences, limitations and known issues

- **PBE+U lattice constant.** The reference does not state the U value used for its PBE+U entry in Table 1, and U = 6.2 eV is assumed here. My relaxed lattice constant at U = 6.2 eV is 3.879 Å, about 1.7 % larger than the reference (3.813 Å). This is the most likely reason for the softer C12 and C44 below.
- **PBE+U elastic constants.** C12 (63.8 vs 115.1 GPa) and C44 (42.9 vs 84.8 GPa) differ strongly from the reference. A stress–strain check (`elastic_check/PBE_U6.2`) gives similar values (roughly 207 / 63 / 41 GPa), so the difference is not an artefact of the finite-difference method. Repeating the elastic calculation at the reference lattice constant is the next test.
- **PBE elastic constants.** The Ni moment changes with strain and volume, so these calculations are sensitive. The file `PBE/3_elastic/ELASTIC_TENSOR` is the finite-difference PBE result (about 134.9 / 98.9 / 76.5 GPa for C11 / C12 / C44). It is kept for completeness but is **not** the value used in the report, which uses the stress–strain result above.
- **U = 8 eV and U = 11 eV: SCF not converged.** In `U_scan/U8/2_scf` and `U_scan/U11/2_scf` the electronic loop stopped at the 120-step limit (`NELM = 120`) without reaching `EDIFF = 1E-8`; the energy was still changing at the 10⁻⁴ eV level. The U = 8 eV gap and half-metal result and all U = 11 eV results should therefore be treated as provisional. The other runs (PBE, U = 2, 5, 6.2 eV) converged normally.
- **U = 11 eV, structure and magnetism.** The relaxation in `U_scan/U11/1_relax` did not reach the force criterion, and its lattice constant equals the U = 6.2 eV value, so the SCF ran on that lattice. The run also ended in a different magnetic state (oxygen moments parallel to Ni, spin-down channel metallic; total moment about 2.44 µB at the last step, still drifting). This point needs a repeat calculation and is not a result.
- **U = 2 eV.** The Ni moment (0.583 µB) differs from the reference (0.811 µB).
- **Optics** include interband transitions only.
- **Magnetic order.** All results are for a ferromagnetic starting configuration. An antiferromagnetic comparison is not part of this repository.

## 7. Possible extensions

- Elastic constants at the reference lattice constant, to test the lattice explanation above.
- Convergence of the U = 11 eV relaxation and magnetic solution.
- Ferromagnetic versus antiferromagnetic total-energy comparison.
- Determination of U from linear response instead of scanning values.

## 8. Notes on use

The files are provided for transparency and learning. Please cite the original paper above for the scientific results. VASP is commercial software; no VASP source code or pseudopotentials are distributed here.
