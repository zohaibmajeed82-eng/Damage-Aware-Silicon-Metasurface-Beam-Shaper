**Damage-aware meta-atom selection for fabrication-robust silicon metasurface beam shapers at 1064 nm**

**Author:** Muhammad Zohaib Majeed
---

## 📄 Documents
- **[Full Report (PDF)](Damage-aware_silicon_report.pdf)**
- **[Presentation Slides (PDF)](Damage-aware_ppt.pdf)**

## Overview
High-power laser processing (welding, cutting, annealing, cleaning) often needs a **flat-top beam**
instead of a Gaussian one. Metasurfaces can reshape a beam in a layer thinner than a micron, but their
nanostructures concentrate light, and optics usually fail where the internal field or heating is highest.

Standard metasurface design picks each meta-atom only for the phase it adds. This project shows that many
silicon fins give the **same phase but very different internal fields**, and uses that freedom to design a
1064 nm Gaussian-to-flat-top beam shaper with **lower internal field and absorption**.

To our knowledge, this is the first study to use internal field enhancement as the selection criterion
among phase-degenerate meta-atoms.

## Key Results
- **Same phase, different field:** fins with the same phase differ in peak internal field by a median of **2.32×** (90% CI 1.97–3.41)
- **Two separate damage channels:** field and absorbed power rank fins differently (Spearman ρ = 0.24)
- **Fabrication-robust design:** a gradient-based optimiser keeps the worst-case peak field at **~8.6–8.9** under ±10 nm width and ±5 nm height errors with only 2–4 etch heights, against **24–34** for a standard lookup design on the same heights
- **Performance kept:** ~87% transmission and much better beam uniformity (**0.93** vs 0.50–0.60)
- **Trade-off:** costs 3–6 points of transmission; with a single etch height the benefit mostly disappears
- **Thermal design:** a sapphire substrate runs about **22× cooler** than fused silica

**Recommended design:** crystalline silicon fins on fused silica, or on sapphire for amorphous silicon, with 2–4 etch heights.

## Methods
| Level | Method | Purpose |
|---|---|---|
| Hand calculations | Diffraction limit, 2π phase height, thermal resistance | Set the design window before simulation |
| Single fin | RCWA library of 1,105 fins (65 widths × 17 heights) | Phase, transmission, internal field, absorption |
| Full device | Gradient-based damage-aware optimiser + beam propagation | Flat-top design, robustness to fabrication errors |
| Heat | Analytic thermal model | Temperature rise per fin on each substrate |
| Validation | Ansys Lumerical FDTD, COMSOL Multiphysics, full rerun on a second computer | Independent checks of optics and heat |

## Validation
- **Lumerical FDTD:** transmission within 0.009 of RCWA; peak field 3–5% lower
- **COMSOL heat model:** analytic model agrees within 7%
- **Reproducibility:** the whole toolkit was rerun on a second computer

## Scope
The study claims lower internal field and absorption, which are recognised damage proxies. It does not
report a measured laser-induced damage threshold (LIDT).

## Related Work
Follow-up project: [Single-Etch Damage-Aware Dielectric Metasurfaces for High-Power Circular Flat-Top Beam Shaping](https://github.com/zohaibmajeed82-eng/Single-Etch-Damage-Aware-Dielectric-Metasurfaces-for-High-Power-Circular-Flat-Top-Beam-Shaping), which replaces multiple etch heights with multiple 2D pillar shapes at a single etch depth.

## Files
- `report.pdf`: full report
- `slides.pdf`: presentation slides
- `README.md`: this page

## Contact
Muhammad Zohaib Majeed · zohaib.majeed@live.com · [LinkedIn](https://linkedin.com/in/muhammad-zohaib-majeed)

---
© 2026 Muhammad Zohaib Majeed. All rights reserved. 
