# AWS D1.1:2020 & AWS A2.4 — Visual Weld Inspection Quick-Reference

Public structural steel welding inspection math, AWS D1.1 Table 8.1 visual acceptance thresholds, weld symbol reading order, and WPS/PQR/WPQ document controls for AWS CWI candidates.

> **Interactive Tools:** [Fillet Weld Throat Calculator](https://tradeexamlab.com/tools/aws-cwi-weld-throat-fillet-calculator/) · [D1.1 Visual Tolerance Checker](https://tradeexamlab.com/tools/cwi-visual-inspection-tolerance-checker/) · [AWS D1.1 Clause Lookup Drill](https://tradeexamlab.com/codebook-drills/aws-d11-clause-lookup/)

---

## 1. Equal-Leg Fillet Weld Throat Geometry

For a standard 90° equal-leg fillet weld with leg size `S` and theoretical (effective) throat `E`:

```text
E = 0.707 × S
S = E / 0.707 ≈ 1.414 × E
```

| Specified Fillet Leg Size (`S`) | Decimal Leg (in.) | Theoretical Throat (`E = 0.707 × S`) | Metric Approx. Leg (mm) |
| --- | --- | --- | --- |
| `3/16 in.` | 0.188 | 0.133 in. | 4.8 mm |
| `1/4 in.` | 0.250 | 0.177 in. | 6.4 mm |
| `5/16 in.` | 0.313 | 0.221 in. | 7.9 mm |
| `3/8 in.` | 0.375 | 0.265 in. | 9.5 mm |
| `1/2 in.` | 0.500 | 0.354 in. | 12.7 mm |
| `5/8 in.` | 0.625 | 0.442 in. | 15.9 mm |
| `3/4 in.` | 0.750 | 0.530 in. | 19.1 mm |

---

## 2. AWS D1.1:2020 Table 8.1 — Visual Inspection Acceptance Criteria (Summary)

*Always verify exact clause notes in the current edition of AWS D1.1 Table 8.1 (formerly Table 6.1 in D1.1:2015).*

| Discontinuity Category | Statically Loaded Nontubular Connections | Cyclically Loaded Nontubular Connections |
| --- | --- | --- |
| **1. Crack Prohibition** | **0 cracks** permitted in weld or base metal | **0 cracks** permitted in weld or base metal |
| **2. Weld / Base-Metal Fusion** | Thorough fusion required between adjacent layers and base metal | Thorough fusion required between adjacent layers and base metal |
| **3. Crater Cross Section** | All craters filled to provide full weld size (except ends of intermittent fillets outside effective length) | All craters filled to provide full weld size |
| **4. Weld Profiles** | Must conform to AWS D1.1 Clause 7.23 (convexity / reinforcement limits) | Must conform to AWS D1.1 Clause 7.23 |
| **5. Time of Inspection** | Immediately after ambient cooling; **48 hours minimum** after completion for **ASTM A514, A517, A709 Gr. 100/100W** steels | Same — **48 hours minimum** wait for quenched-and-tempered steels (A514/A517/HPS 100W) |
| **6. Undersized Fillet Welds** | Single continuous fillet may be undersized by up to `1/16 in.` (≤3/16" leg), `3/32 in.` (1/4" leg), or `1/8 in.` (≥5/16" leg) for **≤10% of weld length** | Same 10% length allowance; web-to-flange girder welds prohibited from undersize at ends (`2×` web width) |
| **7. Undercut** | For material `< 1 in.`: max `1/32 in.` (up to `1/16 in.` for accumulated length ≤2 in. in any 12 in.). For material `≥ 1 in.`: max `1/16 in.` | Primary members **transverse** to tensile stress: max **`0.01 in.` (0.25 mm)**. All other cases: max **`1/32 in.` (1 mm)** |
| **8. Porosity (CJP Groove)** | Transverse to tensile stress: **0 piping porosity**. Other groove/fillet welds: sum of visible piping porosity `≥ 1/32 in.` shall not exceed `3/8 in.` in any linear inch (nor `3/4 in.` in any 12 in.) | Transverse CJP groove: **0 piping porosity**. Fillet welds: max `1` visible pore per 4 in. (`≤ 3/32 in.` max diameter) |

---

## 3. AWS A2.4 — Welding Symbol Reading Rules

- **Arrow Side vs. Other Side:**
  - Symbol **below** the reference line = **Arrow Side**
  - Symbol **above** the reference line = **Other Side**
  - Symbol on **both** sides = **Both Sides**
- **Dimensions Placement:**
  - **Left of symbol** = weld size (fillet leg size `S`, or groove depth / effective throat `(E)`)
  - **Right of symbol** = length and pitch (`L-P`, e.g., `2-6` means 2 in. weld length on 6 in. center-to-center pitch)
  - **Gap between intermittent welds:** `Gap = Pitch − Length` (for `2-6`, gap is `6 − 2 = 4 in.`)
- **Field Weld Flag:** Flag at junction of reference line and arrow line = weld performed in the field.
- **Weld-All-Around Circle:** Circle at the junction = continuous weld around the entire joint perimeter.

---

## 4. Document Control & NDT Quick Matrix

### WPS vs. PQR vs. WPQ
| Document | Full Name | Purpose |
| --- | --- | --- |
| **WPS** | Welding Procedure Specification | Shop-floor recipe given to the welder (base metal, filler, amps/volts, preheat, joint geometry) |
| **PQR** | Procedure Qualification Record | Actual test record & destructive mechanical test results proving a non-prequalified WPS works |
| **WPQ / WPQR** | Welder Performance Qualification Record | Proves an individual welder has the manual skill to deposit sound weld metal within essential variable limits (F-number, position, thickness) |

### NDT Method Selection
| Method | Surface vs. Subsurface | Material Constraint | Best Use Case |
| --- | --- | --- | --- |
| **VT** (Visual) | Surface only | Any | Always first — profile, undercut, cracks, weld size |
| **PT** (Liquid Penetrant) | Surface-breaking only | Non-porous (ideal for non-magnetic stainless/aluminum) | Fine surface cracks, laps, porosity |
| **MT** (Magnetic Particle) | Surface & slight subsurface | **Ferromagnetic only** (carbon/low-alloy steel) | Fast detection of surface/near-surface cracks |
| **UT** (Ultrasonic) | Subsurface / Volumetric | Sound-conductive metals | Planar discontinuities (lack of fusion, cracks, laminations) |
| **RT** (Radiographic) | Subsurface / Volumetric | Access to both sides required | Volumetric discontinuities (slag, porosity), permanent film/digital record |

---

## Related Free Resources on TradeExamLab
- [Interactive Fillet Weld Throat Calculator](https://tradeexamlab.com/tools/aws-cwi-weld-throat-fillet-calculator/)
- [Interactive AWS D1.1 Visual Tolerance Checker](https://tradeexamlab.com/tools/cwi-visual-inspection-tolerance-checker/)
- [WPS, PQR & WPQ Audit Guide](https://tradeexamlab.com/cwi-practice-test/wps-pqr-wpqr-explained/)
- [AWS CWI Welding Discontinuity Glossary](https://tradeexamlab.com/glossary/aws-cwi-welding-discontinuity-glossary/)
