# Tactical Verdict Engine
### A Reasoning Layer for Stats Perform (Opta) Event Data
**Ramith Vaid | NTU Singapore | Data Science & Artificial Intelligence**

---

## Overview

The Tactical Verdict Engine is an automated tactical reasoning system built entirely to the **Stats Perform (Opta) MA3 feed specification**. It converts coordinate-level match event data into dynamic two-team tactical verdicts, detecting five key tactical patterns per match.

This project demonstrates direct compatibility with Opta's MA3 event feed structure — including event type IDs, the 100×100 coordinate system, and qualifier mappings — and is designed to accept a live Opta feed with zero pipeline changes.

---

## How It Works

```
StatsBomb Open Data  ──►  schema_mapper.py  ──►  Opta MA3 Format  ──►  tactical_engine.py  ──►  Verdicts
       (demo)               (coord conversion          (100×100                (5 detectors,
                             + event ID mapping)        coordinate space)       dynamic verdicts)
```

The schema mapper converts StatsBomb open data into Opta's format purely for demonstration purposes. The tactical engine itself is written entirely in Opta's language — event type IDs, coordinate space, and qualifier structure. Plugging in a live Opta MA3 feed requires only replacing the data source.

---

## Five Tactical Detectors

### 1. False High Line Detector
Identifies teams with a dangerously high defensive line combined with insufficient pressing intensity — the structural vulnerability no single metric can detect alone.

- **Defensive line**: P15 of outfield defensive event x-coordinates (GK excluded)
- **Pressing intensity**: PPDA (Opta passes per defensive action)
- **Fires when**: avg_x > 50u AND PPDA > 4.4 (passive press threshold, WC-calibrated)
- **Opta events used**: Type 1 (Pass), Type 4/7/8/12/49 (defensive actions)

### 2. Momentum Shift Detector
Measures the change in progressive pass volume between first and second half, identifying tactical resets at half time.

- **Progressive pass definition**: Euclidean gain toward goal exceeding zone-based thresholds (Opta space)
- **Half-time shift**: Δ progressive passes (H2 − H1)
- **Drama scored**: |delta| × 0.25, capped at 10.0
- **Also measures**: Defensive line height shift between halves

### 3. Press Bypass Detector
Goes beyond PPDA to measure whether the press was actually being beaten — and how much ground was gained each time it was.

- **Press break definition**: Completed pass under Opta qualifier 72 (Under Pressure) where Euclidean gain > 12.5u
- **Metrics**: total passes under pressure, exit count, exit rate %, average gain per exit
- **Opta qualifier used**: Qualifier 72 (Under Pressure flag on pass events)

### 4. Clinical Efficiency Detector
Separates progressive pass volume from danger — measuring how many passes actually arrived in a genuine threat position.

- **Danger corridor (Opta 100×100)**: x ∈ [73.3, 100], y ∈ [22.5, 77.5]
- **Clinical efficiency**: danger arrivals / total progressive passes
- **Verdict branches**: High (≥35%), Moderate (20-35%), Low (<20%)

### 5. Progress Trap Detector
Identifies exactly where a team's forward passes are dying — and why.

- **Stall zones**: Defensive Third (x<33), Middle Third (33-67), Final Third (x>67)
- **Block depth**: P15 of opponent outfield defensive events (GK excluded)
- **Forced wide**: passes completing through y > 16.7u from centre
- **Five verdict branches**: stall gap, both struggling, forced wide asymmetry, symmetric wide-forcing, default

---

## Opta MA3 Compatibility

| Component | Opta Spec | Implementation |
|---|---|---|
| Coordinate system | 100×100 (percentage-based) | ✅ Full conversion from StatsBomb 120×80 |
| Event type IDs | Integer IDs (1, 4, 7, 8, 12, 49...) | ✅ Mapped via `schema_mapper.py` |
| Pass completion | `outcome` field | ✅ Mapped via `qualifier_pass_success` |
| Under pressure | Qualifier ID 72 | ✅ Mapped via `qualifier_72_under_pressure` |
| Period labels | FirstHalf, SecondHalf, ExtraFirstHalf... | ✅ Full period mapping |
| GK exclusion | Position field on events | ✅ Goalkeeper excluded from defensive line P15 |
| Live feed swap | Replace `load_match_as_opta()` with MA3 API call | ✅ Single function swap |

---

## Calibrated Thresholds

All thresholds calibrated against 2022 FIFA World Cup data and converted to Opta 100×100 coordinate space.

| Metric | Threshold (Opta space) | Basis |
|---|---|---|
| Low Block | avg_x < 37.5u | P10 — Morocco (StatsBomb: 40.25u / 1.2) |
| High Line | avg_x > 50.0u | P90 — Spain (StatsBomb: 60u / 1.2) |
| Aggressive Press | PPDA < 2.5 | P25 — Argentina (coordinate-independent) |
| Passive / False HL | PPDA > 4.4 | P75 — Spain (coordinate-independent) |
| Compact Shape | IQR < 30.8u | P25 C_v (StatsBomb: 37u / 1.2) |
| Gapped Shape | IQR > 35.0u | P75 C_v (StatsBomb: 42u / 1.2) |
| Danger Corridor x | 73.3 – 100u | StatsBomb 88-120 / 1.2 |
| Danger Corridor y | 22.5 – 77.5u | StatsBomb 18-62 / 0.8 |
| Press Break | gain > 12.5u | StatsBomb 15u / 1.2 |

---

## Sample Output

```
══════════════════════════════════════════════════════════
  TACTICAL VERDICT ENGINE — MATCH REPORT
  Argentina vs France (FIFA World Cup 2022 Final)
══════════════════════════════════════════════════════════

── 1. FALSE HIGH LINE ──
  Argentina: Line 12.2u | PPDA 1.95 (Aggressive Press) | Gapped | FHL: No
  France: Line 11.9u | PPDA 2.57 (Moderate Press) | Gapped | FHL: No
  VERDICT: Both teams left space between their lines — Argentina 33.8u,
  France 40.2u. Creative midfielders on either side had room to operate.

── 2. MOMENTUM SHIFT ──
  Argentina: H1=21 → H2=27 (+6) | Line shift: -7.8u
  France: H1=19 → H2=27 (+8) | Line shift: -0.1u
  VERDICT: The momentum story is clear. France's progressive passing surged
  by 8 between halves — from 19 in the first half to 27 in the second.
  The half-time tactical adjustment was the defining moment.

── 3. PRESS BYPASS ──
  Argentina: PPDA 1.95 | 2 exits / 39 under pressure = 5% | Avg gain 15.3u
  France: PPDA 2.57 | 4 exits / 76 under pressure = 5% | Avg gain 17.3u
  VERDICT: Both teams pressed with similar intent. Press-breaking exit
  rates were comparable: 5% vs 5%. Neither press dominated decisively.

── 4. CLINICAL EFFICIENCY ──
  Argentina: 22/72 danger arrivals = 31% | Moderate Clinical Efficiency
  France: 14/53 danger arrivals = 26% | Moderate Clinical Efficiency
  VERDICT: Both teams closely matched in danger corridor efficiency —
  Argentina 31% vs France 26%.

── 5. PROGRESS TRAP ──
  Argentina: 27% stall rate | Defensive Third | vs Extreme Low Block | 63% wide
  France: 35% stall rate | Middle Third | vs Extreme Low Block | 61% wide
```

---

## Stack

- **Language**: Python 3.13
- **Libraries**: pandas, numpy, statsbombpy (demo data only)
- **Data source (demo)**: StatsBomb open data (2022 World Cup, Euro 2024, Copa América 2024)
- **Target data source**: Stats Perform MA3 feed via `penaltyblog` Opta connector
- **Live feed integration**: Replace `load_match_as_opta()` with `penaltyblog.matchflow.opta.events(fixture_uuid)`

---

## Relation to Sideline AI

This engine is the analytical backbone of [Sideline AI](https://sideline-engine.vercel.app) — a fully deployed tactical reasoning platform covering 147 matches across three international tournaments. The Tactical Verdict Engine is the standalone, Opta-native version of the same methodology, built specifically to demonstrate compatibility with Stats Perform's data infrastructure.

---

*Built by Ramith Vaid | NTU Singapore | ramith001@e.ntu.edu.sg*
