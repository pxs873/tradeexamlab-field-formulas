# ASME B30.5 & OSHA 1926 Subpart CC — Mobile Crane & Rigging Formulas

Public load chart, rigging geometry, ground bearing pressure, and electrical clearance reference for mobile crane operators and NCCCO-style exam candidates.

> **Interactive Tools:** [Crane Net Capacity Calculator](https://tradeexamlab.com/tools/crane-net-capacity-calculator/) · [Sling Angle Tension Calculator](https://tradeexamlab.com/tools/nccco-sling-angle-tension-calculator/) · [Outrigger Pad Load Calculator](https://tradeexamlab.com/tools/nccco-crane-outrigger-pad-load-calculator/) · [Wind Derating Calculator](https://tradeexamlab.com/tools/nccco-crane-wind-speed-derating-calculator/)

---

## 1. Gross vs. Net Capacity Deduction Equation (ASME B30.5)

A crane's published load chart lists **Gross Rated Capacity**. Every component suspended below the boom tip (plus stowed or erected auxiliary attachments as specified by the manufacturer's notes) must be deducted before comparing against the payload weight.

```text
Net_Capacity = Gross_Rated_Capacity − Total_Deductions

Total_Deductions = Hook_Block
                 + Overhaul_Ball (if rigged)
                 + Jib_Deduction (stowed or erected, per chart notes)
                 + Slings_Shackles_Spreader_Beam
                 + Auxiliary_Boom_Head (if installed)
                 + Hoist_Rope_Weight (if required by manufacturer notes)
```

### Dual Ceiling Rule (Chart Capacity vs. Parts of Line)
Never exceed **either** the load chart limit **or** the wire rope line-pull limit:
```text
Max_Line_Pull_Capacity = Parts_of_Line × Permissible_Single_Line_Pull

Governing_Gross_Capacity = min(Load_Chart_Gross_Capacity, Max_Line_Pull_Capacity)
```

### Non-Interpolation Rule (Between Listed Boom Lengths or Radii)
- **Never interpolate** between published rows or columns on a mobile crane load chart unless explicitly authorized by the crane manufacturer.
- If the actual boom length or operating radius falls **between** two listed values, always use the **next longer boom length** and/or **next greater operating radius** (the more conservative, **lower** rated capacity).

### Structural vs. Tipping Capacity (Bold Line / Shaded Area)
- Values **above the bold line** (or shaded, depending on manufacturer legend) are governed by **structural strength** — overloading risks catastrophic boom buckling without any tipping warning.
- Values **below the bold line** are governed by **stability (tipping)** (typically ≤85% of tipping load for outriggers on firm level ground, ≤75% for crawlers / on-rubber per ASME B30.5).

---

## 2. Rigging Sling Angle & Tension Multipliers (ASME B30.9)

For a symmetrical 2-leg bridle sling lifting weight `W` at horizontal sling angle `θ` (measured from the **horizontal** load plane):

```text
Tension_per_Leg = (W / 2) × (1 / sin(θ))
                = (W / 2) × (Sling_Length / Vertical_Headroom)
```

| Horizontal Angle (`θ`) | Tension Multiplier (`1 / sin(θ)`) | Rated Capacity Efficiency (`sin(θ)`) | Field Guidance |
| --- | --- | --- | --- |
| **90°** | `1.000` | 100.0% | Vertical lift (no horizontal compression) |
| **60°** | `1.155` | 86.6% | Preferred practical rigging angle |
| **45°** | `1.414` | 70.7% | Moderate angle; monitor horizontal load crush |
| **30°** | `2.000` | 50.0% | **Minimum standard threshold** — leg tension equals full load weight! |
| **< 30°** | `> 2.000` | `< 50.0%` | Avoid without engineered spreader bar / special approval |

### Standard Sling Hitch Multipliers (Approximate Rule-of-Thumb)
| Hitch Type | Approximate Factor vs. Vertical WLL | Key Caveat |
| --- | --- | --- |
| **Vertical (Straight)** | `1.00×` | Full rated WLL |
| **Choker** | `0.75×` (75%) | Applies only when choke angle is ≥120°; sharper choke angles reduce capacity further |
| **Vertical Basket** | `2.00×` (200%) | Requires vertical legs (`90°`) and adequate `D/d` bend ratio |

---

## 3. Outrigger Pad Ground Bearing Pressure (GBP)

```text
Ground_Bearing_Pressure (psf) = Maximum_Outrigger_Reaction (lb) / Pad_Area (sq ft)
```
*For PSI conversion:* `GBP (psi) = GBP (psf) / 144`

### Square Timber / Steel Pad Sizing
```text
Required_Pad_Area (sq ft) = Max_Outrigger_Reaction (lb) / Allowable_Soil_Bearing_Capacity (psf)
Min_Square_Side (ft)      = sqrt(Required_Pad_Area)
```
*Rule-of-thumb worst-case single-outrigger check (when manufacturer reaction software is unavailable):* Crane weight + gross load concentrated over one corner during slewing over the outrigger can approach `75%–85%` of total combined weight depending on geometry; always consult manufacturer reaction data for engineered lifts.

---

## 4. OSHA 1926 Subpart CC — Power Line Minimum Clearance Tables

### Operating Near Energized Lines — OSHA 1926.1408 Table A
| Nominal Voltage (kV, phase-to-phase) | Minimum Clearance Distance |
| --- | --- |
| Up to 50 kV | **10 ft** |
| Over 50 to 200 kV | **15 ft** |
| Over 200 to 350 kV | **20 ft** |
| Over 350 to 500 kV | **25 ft** |
| Over 500 to 750 kV | **35 ft** |
| Over 750 to 1,000 kV | **45 ft** |
| Over 1,000 kV | Established by utility owner/operator or registered PE |

### Traveling Under Lines (No Load, Boom Lowered) — OSHA 1926.1411 Table T
| Nominal Voltage (kV) | Minimum Clearance While Traveling |
| --- | --- |
| Up to 0.75 kV | **4 ft** |
| Over 0.75 to 50 kV | **6 ft** |
| Over 50 to 345 kV | **10 ft** |
| Over 345 to 750 kV | **16 ft** |
| Over 750 to 1,000 kV | **20 ft** |

---

## Related Free Resources on TradeExamLab
- [Interactive Crane Net Capacity Calculator](https://tradeexamlab.com/tools/crane-net-capacity-calculator/)
- [Interactive Sling Angle Tension Calculator](https://tradeexamlab.com/tools/nccco-sling-angle-tension-calculator/)
- [OSHA Power Line Clearance Table Guide](https://tradeexamlab.com/nccco-crane-practice-test/osha-power-line-clearance-table/)
- [Wire Rope Inspection & Removal Criteria](https://tradeexamlab.com/nccco-crane-practice-test/wire-rope-inspection-removal-criteria/)
