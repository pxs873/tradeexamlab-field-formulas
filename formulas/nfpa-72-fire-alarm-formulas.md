# NFPA 72 (2022) & NEC Article 760 — Fire Alarm Field Formulas

Public governing-code engineering formulas for fire alarm technicians and NICET Fire Alarm Systems Level 1 candidates.

> **Interactive Tools:** [NFPA 72 Battery Calculator](https://tradeexamlab.com/tools/nicet-fire-alarm-battery-calculator/) · [Spacing & Battery Formula Reference](https://tradeexamlab.com/formulas/nicet-nfpa-72-spacing-battery-formulas/) · [NFPA 72 & NEC 760 Lookup Drill](https://tradeexamlab.com/codebook-drills/nfpa-72-nec-760-lookup/)

---

## 1. Secondary Power (Battery) Capacity Sizing — NFPA 72 §10.6.7.2

Per **NFPA 72 (2022) §10.6.7.2.1** and **§10.6.7.2.14**, standby batteries must support the fire alarm system under normal standby load followed by full alarm load, with a mandatory **20% safety / aging derating margin** (implemented in NFPA 72 2022 as a **1.25× multiplier**, equivalent to `÷ 0.80` end-of-life capacity retention).

### Core Formula
```text
Required_Ah = [ (I_standby × T_standby) + (I_alarm × T_alarm) ] × 1.25
```

| Variable | Meaning | Standard Values |
| --- | --- | --- |
| `I_standby` | Total quiescent / supervisory current (Amps) | Sum of FACP + modules + detectors in standby |
| `T_standby` | Standby duration (Hours) | **24 hours** (standard protected premises, §10.6.7.2.1) |
| `I_alarm` | Total full-alarm current (Amps) | FACP alarm + NAC strobes/horns + speakers/relays |
| `T_alarm` | Alarm duration (Hours) | **5 min = 0.0833 h** (standard) · **15 min = 0.25 h** (EVACS / voice evacuation) |
| `1.25` | NFPA 72 (2022) §10.6.7.2.14 safety factor | Accounts for 80% end-of-life battery capacity (`1 / 0.80 = 1.25`) |

> **Edition Note:** Earlier editions (NFPA 72 2016/2019) commonly applied a `1.20` (20% additive) multiplier. NFPA 72 2022 §10.6.7.2.14 standardized the `1.25` factor (`20%` reserve of rated capacity). Always confirm which code edition your authority having jurisdiction (AHJ) or exam blueprint specifies.

### Series vs. Parallel Battery Bank Rules
- **Two 12 V batteries in series (standard 24 V FACP):** Voltages **add** (`12 V + 12 V = 24 V`); Amp-hour rating **stays the same** (two 12 V / 18 Ah batteries in series = **24 V / 18 Ah**, NOT 36 Ah).
- **Parallel strings (when permitted by manufacturer listing):** Amp-hour ratings **add**; voltage stays constant.

### Worked Example (EVACS Voice System)
- `I_standby = 0.45 A` for `24 h` → `10.80 Ah`
- `I_alarm = 4.20 A` for `15 min (0.25 h)` → `1.05 Ah`
- Unadjusted load: `10.80 + 1.05 = 11.85 Ah`
- With `1.25×` factor: `11.85 × 1.25 = 14.81 Ah` → Select next standard commercial pair: **two 12 V, 18 Ah batteries wired in series** (yields 24 V, 18 Ah).

---

## 2. NAC Voltage Drop (2-Wire DC Circuit)

Notification Appliance Circuits (NACs) must deliver at least the appliance's **minimum listed operating voltage** (typically 16 VDC for UL 1971 24 V appliances) at the **end-of-discharge battery voltage**, NOT the 24 VDC nominal AC power supply rating.

### Key Baseline Voltages
- **24 V nominal battery end-of-discharge baseline:** `20.4 VDC` (`85%` of 24 V, commonly used per UL 864 / manufacturer voltage-drop guidelines)
- **Maximum allowable drop (lumped end-of-line check):** `V_drop_max = V_source_min − V_device_min` (e.g., `20.4 V − 16.0 V = 4.4 V`)

### Lumped-Load Voltage Drop Formula (Worst-Case End-of-Line)
```text
V_drop = (2 × R × I × L) / 1000
```
- `2` = round-trip multiplier (supply + return conductor)
- `R` = DC resistance per 1,000 ft of uncoated solid copper conductor at 75 °C (NEC Chapter 9, Table 8)
- `I` = total circuit alarm current (Amps)
- `L` = one-way cable run length (Feet)

### Common Copper Conductor Resistance Reference (NEC Ch. 9, Table 8 — Solid Uncoated Cu, 75 °C)
| AWG Size | Circular Mils (CM) | Approximate DC Resistance (Ω / 1,000 ft) |
| --- | --- | --- |
| **18 AWG** | 1,620 | 7.77 |
| **16 AWG** | 2,580 | 4.89 |
| **14 AWG** | 4,110 | 3.07 |
| **12 AWG** | 6,530 | 1.93 |

*Alternate circular-mil form (approximate `K = 12.9 Ω·CM/ft` for copper at 75 °C):*
```text
V_drop = (2 × K × I × L) / CM
```

---

## 3. Smooth-Ceiling Detector Spacing & the 0.7× Rule — NFPA 72 Ch. 17

| Detector Type | Standard Smooth-Ceiling Nominal Spacing (`S`) | Wall Distance Limit (`0.5 × S`) | Max Diagonal / Corner Distance (`0.7 × S`) |
| --- | --- | --- | --- |
| **Spot Smoke Detector** (§17.7.3.2.3) | `30 ft` (9.1 m) | `15 ft` (4.6 m) | `21 ft` (6.4 m) |
| **Spot Heat Detector** (§17.6.3.1.1) | Per listed spacing `S` (e.g., 30 ft or 50 ft) | `0.5 × S` | `0.7 × S` (e.g., `35 ft` for 50 ft listed) |

- **Corridor / Rectangular Spacing:** Any point on a smooth ceiling must lie within `0.7 × S` of at least one detector.
- **High-Ceiling Heat Detector Derating (§17.6.3.5.1):** Above `10 ft` ceiling height, listed heat detector spacing `S` must be multiplied by the NFPA 72 Table 17.6.3.5.1 reduction factor (e.g., `0.91` at 10–12 ft, `0.84` at 12–14 ft, down to `0.34` at 28–30 ft).

---

## 4. NEC Article 760 — PLFA vs. NPLFA Conductor Separation

| Rule | NEC 760 Reference | Field Requirement |
| --- | --- | --- |
| **PLFA vs. Electric Light / Power / Class 1 / NPLFA** | `NEC 760.136(A)` | Must NOT be placed in the same cable, enclosure, raceway, or compartment unless separated by a permanent barrier or specific exception applies. |
| **Open-Air Separation Distance** | `NEC 760.136(G)` | Minimum **2 in. (50 mm)** separation from open power / light / Class 1 / NPLFA conductors, unless separated by continuous nonconductor or power conductors are in raceway/MC/AC/NM cable. |
| **Enclosure Entry Separation** | `NEC 760.136(D)` | Maintain **0.25 in. (6.35 mm)** minimum separation inside enclosures where PLFA conductors enter solely to connect to equipment associated with power conductors. |

---

## Related Free Resources on TradeExamLab
- [Interactive NFPA 72 Battery Calculator](https://tradeexamlab.com/tools/nicet-fire-alarm-battery-calculator/)
- [NICET Fire Alarm Exam Score Calculator](https://tradeexamlab.com/tools/nicet-fire-alarm-exam-score-calculator/)
- [NEC Article 760 PLFA vs. NPLFA Wiring Guide](https://tradeexamlab.com/nicet-fire-alarm-practice-test/nec-article-760-plfa-nplfa-wiring-guide/)
- [NFPA 72 & NEC 760 Glossary](https://tradeexamlab.com/glossary/nicet-fire-alarm-nfpa-72-terms/)
