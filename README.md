# Damage-aware meta-atom selection for fabrication-robust silicon metasurface beam shapers at 1064 nm

**Author:** Muhammad Zohaib Majeed

---

## 📄 Documents
- **[Full Report (PDF)](metasurface_report_final.pdf)**
- **[Presentation Slides (PDF)](Damage-aware_silicon_beam_ppt.pdf)**

## Overview
High-power laser processing (welding, cutting, annealing, cleaning) often needs a **flat-top beam**
instead of a Gaussian one. Metasurfaces can reshape a beam in a layer thinner than a micron, but their
nanostructures concentrate light, and optics usually fail where the internal field or heating is highest.

Standard metasurface design picks each meta-atom only for the phase it adds. This project shows that many
silicon fins give the **same phase but very different internal fields**, and uses that freedom to design a
1064 nm Gaussian-to-flat-top beam shaper whose hottest spot stays low **even with realistic fabrication errors**.

Earlier work selected silicon meta-atoms whose strongest field lies in air
([Yu 2021](https://doi.org/10.3390/photonics8040107), [Tang 2022](https://doi.org/10.3390/photonics9010039)).
This project quantifies how much the internal peak field varies among fins of equal phase, and selects fins by
their fluence-weighted peak field under fabrication errors. To our knowledge, this worst-case,
fabrication-aware selection has not been reported before.

## Key Results
- **Same phase, different field:** fins with the same phase differ in peak internal field by a median of **2.32×** across 28 phase bins; the fin a standard design picks (highest transmission) carries a median **1.50×** more field than the gentlest one.
- **Field and heat are only loosely linked:** field and absorbed power rank fins differently (Spearman ρ = 0.24), partly because larger fins absorb more (ρ = 0.58 once fin size is removed).
- **Damage metric:** the hottest local intensity in the silicon, I_max = max(field enhancement × local fluence), always reported as the worst case over fabrication errors.
- **Recommended design:** fins chosen by field from a resonance-free height band (**500 and 525 nm, two etch heights**) keep the worst-case I_max at **2.48 × the beam peak** under ±10 nm width bias, ±5 nm height error and random 3–5 nm fin-to-fin errors, against **19.95** for a standard lookup using all heights. Transmission ≈ 0.89, worst-case flatness ≈ 0.88.
- **Full-wave check:** a 21-fin Lumerical FDTD model confirms the recommended design (every fin within **−9.6% to +2.1%** of the single-fin model). It also shows a limit of the usual single-fin approach: in a free-height optimised design, a sharp height step between neighbours made one fin **3× hotter** than predicted, so that design's apparent advantage is not confirmed.
- **Heat:** with the substrate cooled at its rim, silicon on 0.5 mm fused silica heats by ~70 K at 100 W (COMSOL: hottest point ~21% above the thickness average). Because silicon absorbs more as it warms (~1.2–1.4% per K at 1064 nm), glass is estimated stable only up to **~40 W**; **sapphire** keeps the rise near **3 K** and is the substrate for 100 W.

**Recommended design:** crystalline silicon fins on **sapphire**, two etch heights (500 / 525 nm), each fin chosen for low internal field; avoid sharp height steps between neighbouring fins and avoid resonant fins.

## Methods
| Level | Method | Purpose |
|---|---|---|
| Hand calculations | Diffraction limit, 2π phase height, thermal resistance | Set the design window before simulation |
| Single fin | RCWA library of 1,105 fins (65 widths × 17 heights) | Phase, transmission, internal field, absorption |
| Full device | Library lookups (standard, damage-aware, robust) and a gradient-based optimiser, with beam propagation | Flat-top design and worst-case behaviour under fabrication errors |
| Fabrication | Width bias −10…+10 nm (1 nm steps), height ±5 nm, random fin-to-fin errors, 88° sidewall | Robustness |
| Heat | Analytic rim-cooled substrate model with temperature-dependent silicon absorption | Temperature rise and safe power on each substrate |
| Validation | Ansys Lumerical FDTD (single fins and 21-fin sections), COMSOL Multiphysics (single fin and whole substrate) | Independent checks of optics and heat |

## Validation
- **Lumerical FDTD, 10 single fins (2.5 nm mesh):** transmission within 0.012 of RCWA; peak field 2.5–3.9% lower
- **Lumerical FDTD, 21-fin sections:** recommended design within −9.6% to +2.1% of the model
- **COMSOL:** single-fin heat model within 7%; 3D whole-substrate model matches the analytic model within 0.1%
- **Reproducibility:** one command rebuilds every number, and an automatic comparison checks every value against the stored results

## Scope
The study claims lower internal field and absorption, which are recognised damage proxies, strongest for
femtosecond and picosecond pulses. It does not report a measured laser-induced damage threshold (LIDT).

## Related Work
Follow-up project: [Single-Etch Damage-Aware Dielectric Metasurfaces for High-Power Circular Flat-Top Beam Shaping](https://github.com/zohaibmajeed82-eng/Single-Etch-Damage-Aware-Dielectric-Metasurfaces-for-High-Power-Circular-Flat-Top-Beam-Shaping), which replaces multiple etch heights with multiple 2D pillar shapes at a single etch depth.

## Files
- `metasurface_report_final.pdf`: full report
- `Damage-aware_silicon_beam_ppt.pdf`: presentation slides
- `README.md`: this page

## Contact
Muhammad Zohaib Majeed · zohaib.majeed@live.com · [LinkedIn](https://linkedin.com/in/muhammad-zohaib-majeed)

---
© 2026 Muhammad Zohaib Majeed. All rights reserved.
