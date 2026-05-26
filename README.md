# Exoplanet Resonance Simulations

> Investigating mean-motion resonance formation in exoplanetary systems via hydrodynamic simulations of planet–disk interactions.

Bachelor's thesis project at **Adam Mickiewicz University in Poznań, Institute Astronomical Observatory** (2024).
Supervisor: **dr Edyta Podlewska-Gaca**. Final grade: **4.5 / 5**.

| | |
|---|---|
| **Tools** | FARGO3D · Python (NumPy, matplotlib) · LaTeX · Linux |
| **Systems studied** | K2-414 (two super-Earths) · HD 116029 (two gas giants) |
| **Method** | 2D hydrodynamic simulations of planet–disk interactions |
| **Resonance investigated** | 6:5 mean-motion resonance |

---

## TL;DR

Two extrasolar systems show planets locked in an unusual **6:5 mean-motion resonance** — but they look nothing alike: K2-414 hosts two super-Earths, HD 116029 hosts two super-Jupiters. I ran hydrodynamic simulations in **FARGO3D** to test whether convergent orbital migration in a protoplanetary disk could reproduce each architecture.

**Result:** K2-414 can be reproduced from convergent migration **only if the disk is inviscid** — a viscous disk traps the planets one resonance too early (5:4). HD 116029 cannot be reproduced under simple migration at all — the planets are too massive, repel each other strongly, and end up locked in 5:3 instead, with **outward** migration through a shared gap (a mechanism analogous to the *Grand Tack* scenario proposed for Jupiter and Saturn). The 6:5 capture in HD 116029 must therefore have happened earlier, when the planets had not yet reached their final masses.

---

## Background

A **mean-motion resonance (MMR)** occurs when two planets have orbital periods related by a small integer ratio (e.g. 3:2, 2:1, 6:5). Resonances stabilize multi-planet systems but can also destabilize them and eject planets entirely. In our own Solar System, the Galilean moons Io–Europa–Ganymede sit in a 4:2:1 Laplace resonance, and Neptune–Pluto are in 3:2.

The simplest mechanism for capturing two planets into resonance is **convergent orbital migration**: planets embedded in a gas-rich protoplanetary disk exchange angular momentum with the disk, drift, and lock into resonance when their period ratio crosses an integer ratio.

This project tests that mechanism against two real systems with the same observed resonance (6:5) but radically different planet masses.

### The two systems

| | K2-414 | HD 116029 |
|---|---|---|
| Planet b mass | 1.98 M⊕ | 2.1 M_Jup |
| Planet c mass | 4.39 M⊕ | 1.27 M_Jup |
| Period b | 4.37 d | 670 d |
| Period c | 6.67 d | 907 d |
| Discovery | Transit (K2 mission, 2022) | Radial velocity (2011 / 2016) |
| Host star | K-type, 0.8 M☉ | K1IV, 1.33 M☉ |

<p align="center">
  <img src="figures/01_k2-414_planet_sizes.png" width="45%" alt="K2-414 planet sizes vs Solar System">
  <img src="figures/02_hd-116029_planet_sizes.png" width="45%" alt="HD 116029 planet sizes vs Solar System">
</p>

*Left: K2-414 super-Earths. Right: HD 116029 super-Jupiters. Solar System planets shown for scale.*

---

## Methods

Simulations were run in **FARGO3D** (Benítez-Llambay & Masset 2016) — a GPU-oriented hydrodynamics code that solves the Navier–Stokes and continuity equations on an Eulerian grid (cylindrical geometry, 128 radial × 484 azimuthal cells).

<p align="center">
  <img src="figures/03_fargo3d_eulerian_grid.png" width="55%" alt="FARGO3D Eulerian staggered grid">
</p>

For each system I set up:
- A 2D gaseous disk with isothermal equation of state and aspect ratio H/r = 0.05
- Two planets on initially circular orbits at r = 1.0 and r = 1.2 (code units, normalized to the inner planet's semi-major axis)
- Periodic azimuthal boundaries, open/absorbing radial boundaries
- Masses and surface density tuned per system; viscosity α treated as a free parameter (10⁻⁵ vs. inviscid)

Output diagnostics: time evolution of semi-major axes, semi-major axis ratio (a₂/a₁), eccentricities, and disk surface density maps.

---

## Results

### K2-414 — convergent migration reproduces the 6:5 resonance, but only without viscosity

With a viscous disk (ν = 10⁻⁵), relative migration is too slow and the planets get **caught in 5:4 instead of 6:5**:

<p align="center">
  <img src="figures/04_k2-414_axes_ratio_viscous.png" width="65%" alt="K2-414 viscous disk - capture in 5:4">
</p>

With an inviscid disk, the planets migrate faster, pass through 5:4 without capture, and lock into the observed **6:5 resonance**:

<p align="center">
  <img src="figures/05_k2-414_axes_ratio_inviscid.png" width="65%" alt="K2-414 inviscid disk - capture in 6:5">
</p>

The resonance is stable on long timescales (extended to 30,000 orbits — no sign of chaotic behaviour):

<p align="center">
  <img src="figures/06_k2-414_longterm_30k_orbits.png" width="65%" alt="K2-414 long-term stability over 30000 orbits">
</p>

Side-by-side comparison of the two cases:

<p align="center">
  <img src="figures/07_k2-414_viscous_vs_inviscid.png" width="65%" alt="K2-414 viscous vs inviscid comparison">
</p>

The faster relative migration in the inviscid case is driven by the outer (more massive) planet — visible in the individual semi-major axis tracks:

<p align="center">
  <img src="figures/08_k2-414_individual_semimajor_axes.png" width="65%" alt="K2-414 individual semi-major axes evolution">
</p>

As a consequence of resonance capture, **eccentricities are excited** (a first peak as the planets pass through 5:4, then a sustained excitation in 6:5). The less massive (inner) planet ends up with the larger eccentricity:

<p align="center">
  <img src="figures/09_k2-414_eccentricities.png" width="65%" alt="K2-414 eccentricity evolution">
</p>

The disk shows spiral density waves excited by the planets, but the super-Earths are not massive enough to open a gap:

<p align="center">
  <img src="figures/10_k2-414_gas_density_waves.png" width="55%" alt="K2-414 gas surface density with spiral waves">
</p>

**Conclusion for K2-414:** The observed 6:5 configuration is reproducible via convergent migration in a low-viscosity disk. The migration rate (set by disk viscosity) controls which resonance the planets settle into.

### HD 116029 — simple migration cannot reproduce the observed architecture

For the two gas giants, the situation is qualitatively different. The planets are massive enough to open a **shared gap** in the disk. Inside this shared gap they repel each other strongly, jump apart, and end up in a **5:3 resonance** (not the observed 6:5), with the inner planet **migrating outward**:

<p align="center">
  <img src="figures/11_hd-116029_axes_ratio.png" width="65%" alt="HD 116029 axes ratio evolution - locks into 5:3">
</p>

<p align="center">
  <img src="figures/12_hd-116029_common_gap.png" width="55%" alt="HD 116029 gas density with planets in shared gap">
</p>

To rule out a numerical artifact in the initial jump, I re-ran with the planets held fixed first (letting the disk relax and the gap form), then released them. The qualitative behaviour persisted — the initial jump is a real consequence of the planets' large masses, not a numerical glitch:

<p align="center">
  <img src="figures/13_hd-116029_restart_simulation.png" width="65%" alt="HD 116029 restart simulation">
</p>

**Conclusion for HD 116029:** The observed 6:5 resonance cannot be produced by simple migration of planets at their current masses — they interact too strongly. The 6:5 capture must therefore have occurred at an earlier evolutionary stage, when the planets had not yet finished accreting. Tracking that scenario would require an accretion routine, which is not implemented in FARGO3D out of the box and was beyond the scope of this thesis.

The **outward migration in a shared gap** observed here is the same mechanism invoked in the *Grand Tack* model for Jupiter and Saturn (Chametla et al. 2020) — Jupiter is thought to have migrated inward to ~1.5 AU, locked into resonance with Saturn, and then reversed direction back to 5.2 AU.

---

## Repository contents

```
.
├── README.md                          ← you are here
├── thesis.pdf                         ← full BSc thesis (Polish, 37 pages)
└── figures/                           ← all key plots, extracted from the thesis
    ├── 01_k2-414_planet_sizes.png
    ├── 02_hd-116029_planet_sizes.png
    ├── 03_fargo3d_eulerian_grid.png
    ├── 04_k2-414_axes_ratio_viscous.png
    ├── 05_k2-414_axes_ratio_inviscid.png
    ├── 06_k2-414_longterm_30k_orbits.png
    ├── 07_k2-414_viscous_vs_inviscid.png
    ├── 08_k2-414_individual_semimajor_axes.png
    ├── 09_k2-414_eccentricities.png
    ├── 10_k2-414_gas_density_waves.png
    ├── 11_hd-116029_axes_ratio.png
    ├── 12_hd-116029_common_gap.png
    └── 13_hd-116029_restart_simulation.png
```

The original FARGO3D configuration files and analysis scripts were developed on a Linux workstation in 2024 and are not preserved in this repository. The thesis PDF documents all simulation parameters explicitly (Chapter 2, "Methodology") so the runs are reproducible by anyone with FARGO3D installed.

---

## Document & abstract

📄 **[Full thesis (PDF, Polish)](thesis.pdf)** — 37 pages, including derivations of the migration torque equations (Type I/II/III), full parameter tables for both systems, and the bibliography.

### Abstract (English)

> The aim of this thesis is to investigate the processes of mean-motion resonance formation in the K2-414 and HD 116029 systems using hydrodynamic simulations in the FARGO program. These are systems where mean-motion resonances are observed between planets.
>
> The K2-414 system contains two super-Earths (planets with masses of several Earth masses) in a 6:5 resonance. Planets in the HD 116029 system are also in a 6:5 resonance, but in this case, they are gas giants with masses greater than Jupiter's mass.
>
> Numerical simulations have shown that the observed architecture of the planets in the K2-414 system could have been established due to convergent orbital migration in the early stages of evolution.
>
> However, the evolution of the HD 116029 system must have been much more complicated. Due to their very large masses, the evolution proceeds much more violently, and it is not possible to achieve the observed configuration assuming a simple orbital migration scenario for planets with the observed masses. Therefore, the conclusion is that the resonance configuration could have been established at earlier stages when the planets had not reached yet their final masses.

---

## Key references

- Benítez-Llambay & Masset (2016) — *FARGO3D: a new GPU-oriented MHD code*, ApJS 223, 11
- Batygin (2015) — *Capture of planets into mean-motion resonances and the origins of extrasolar orbital architectures*, MNRAS 451
- Chametla et al. (2020) — *Capture and migration of Jupiter and Saturn in mean motion resonance in a gaseous protoplanetary disc*, MNRAS 492
- Tanaka, Takeuchi & Ward (2002) — *Three-dimensional interaction between a planet and an isothermal gaseous disk*, ApJ 565
- Wolszczan & Frail (1992) — *A planetary system around the millisecond pulsar PSR1257+12*, Nature 355

Full bibliography in the thesis PDF.

---

## Acknowledgments

Supervised by **dr Edyta Podlewska-Gaca** at the Institute Astronomical Observatory, Adam Mickiewicz University in Poznań.

---

*Author: Tymoteusz Miciak · 2024 · [github.com/micivk](https://github.com/micivk)*
