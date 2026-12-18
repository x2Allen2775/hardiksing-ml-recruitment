# Operation Paris: The Ghost Taxi — Mission Report

**Code:** `ghost_taxi.ipynb` (runs end-to-end from `data/raw/` to `submission.csv` and `bonus.md`)

---

## 1. Mission 1: Data Cleaning Log

All rules are applied identically to `train.csv` (26,183 raw -> 25,923 clean) and `test.csv` (5,798 raw -> 5,741 clean). All learned imputation medians/ratios are fit on `train.csv` only, and **all 1,334 `to_predict = 1` rows are preserved and repaired**.

| # | Problem | How Found | Train Rows | Test Rows | Action Taken |
|---|---|---|---:|---:|---|
| 1 | Mixed timestamp formats | Regex check (`YYYY-MM-DD` vs `DD/MM/YYYY`) | 2,614 | 581 | Parsed both formats explicitly into `datetime64` |
| 2 | Zone casing & whitespace | `zone.nunique()` was 83/76 vs 17 real zones | 1,308 | 288 | Stripped whitespace & mapped to 17 canonical zones |
| 3 | Duplicate rows (new `row_id`) | `duplicated()` excluding `row_id` & raw ts | 260 | 57 | Dropped exact duplicates (prioritising `to_predict=1`) |
| 4 | `km_driven` in metres (`>200`) | `km_driven / (avg_speed * active_min / 60) ≈ 1000` | 352 | 68 | Divided values `> 200` by `1000.0` |
| 5 | Negative `km_driven` | `km_driven < 0`; `|km|` matches physics | 39 | 9 | Took `abs(km_driven)` |
| 6 | Negative `gps_jitter_m` | `gps_jitter_m < 0` (`-19.5` to `-2.5` m) | 78 | 16 | Took `abs(gps_jitter_m)` |
| 7 | Sentinel `gps_jitter_m = 9999` | Spike at `9999.0` in distribution | 184 | 42 | Replaced with NaN, added flag, imputed train median (`8.60` m) |
| 8 | `active_min + idle_min > 60` | Sum > 60 min; `active_min` inflated | 39 | 9 | Recomputed `km / avg_speed * 60`, clipped to `60 - idle_min` |
| 9 | `active_min == 0` with `km > 0` | `active_min == 0` while `km` in `0.16–0.20` | 4 | 0 | Recomputed via train median speed (`31.4 km/h`) |
| 10 | Missing `avg_speed_kmh` | `isna().sum()` check | 899 | 195 | Imputed from physics: `km_driven / (active_min / 60)` |
| 11 | Extreme `max_speed_kmh > 200` | Values `210–392` above 150 km/h cap | 39 | 9 | Set to NaN; imputed `avg_speed * 1.99` (capped at 150) |
| 12 | Missing `max_speed_kmh` | `isna().sum()` check | 125 | 23 | Imputed `avg_speed * 1.99` (capped at 150) |
| 13 | Missing `zone` | `isna().sum()` check | 778 | 172 | Added `zone_missing` flag; past-only `ffill` in shift, else `'Unknown'` |

---

## 2. Mission 2: Exploratory Data Analysis & The Lying Column

![Daily & Weekly Rhythm](../outputs/figures/fig1_daily_weekly_rhythm.png)
- **Takeaway 1:** Fleet activity peaks 13:00–17:00 on weekdays (~2× weekend volume), while mean distance per hour rises overnight (00:00–05:00) due to lighter traffic.

![Zone Activity](../outputs/figures/fig2_zone_activity.png)
- **Takeaway 2:** Le Marais (4,592 rows) and Champs-Elysees (3,932 rows) dominate volume, while Charles de Gaulle Airport (`17.8 km`) and La Defense (`17.4 km`) have the longest hourly distances.

![Zone x Hour Heatmap](../outputs/figures/fig3_zone_hour_heatmap.png)
- **Takeaway 3:** Central nightlife/business zones peak in afternoon/evening, whereas airports and stations show distinct early-morning and late-evening arrival waves.

![Unusual Day 13 Feb](../outputs/figures/fig4_unusual_day_feb13.png)
- **Takeaway 4 (Unusual Day — 13 Feb 2025):** Active taxis drop ~65% (71 vs ~200 on normal Thursdays), yet every hour (00:00–23:00) and zone stays proportional, `gps_jitter_m` is normal (`8.91` m), `idle_min` *drops* (`22.8` vs `28.3` min), and `km_driven` *rises* (`15.1` vs `13.3` km)—consistent with a **real-world fleet strike/disruption** (fewer taxis = less waiting for fares), not broken data.

![Surprising Long Stops](../outputs/figures/fig5_surprising_long_stops.png)
- **Takeaway 5 (Surprising Finding):** Belleville (`64.1%`) and Parc des Princes (`63.7%`) have nearly double the `longest_stop_min >= 10` rate of Bastille (`34.7%`), proving that naive meeting counts are biased toward high-idle zones.

### The Lying Column: `shift_total_km`
![Lying Column Proof](../outputs/figures/fig6_lying_column_shift_total_km.png)
- **Takeaway 6:** **The lying column is `shift_total_km`.** In `train.csv`, it holds the **full-shift total distance including future hours** (`r = 0.894` with full shift sum, `r = 0.478` with `next_hour_km`, vs `r = 0.562` with past-only `cum_km`). In `test.csv`, because shifts are cut off at `to_predict = 1`, it holds only the **cumulative distance up to the cut-off** (`r = 0.928` with `cum_km`). Using it inflates validation MAE from `6.57` to `6.03` km via future leakage that vanishes at test time, so we drop it and compute our own past-only `cum_km_so_far`.

---

## 3. Mission 3: Unmasking the Network

- **Network Taxi IDs (detected programmatically):** **Ghost = `9`**, **Contact = `426` (1–10 Feb) → `339` (12 Feb–2 Mar)** (switched IDs mid-month).
- **Meeting Pattern:** **Zone = `La Defense`**, **Hour = `03:00` Paris time**, **Frequency = every 48 hours on even-numbered dates** (`2, 4, 6, 8, 10, 12, 14, 16, 18, 20 Feb` in training; 10/10 even days). During these meetings, both taxis pull over (`km_driven = 0.26–1.19 km`, `active_min = 1.0–2.9 min`, `longest_stop_min = 18.9–36.6 min`), whereas outside `03:00 La Defense` they average `22.2–24.5 km/h`.

![Network Timeline](../outputs/figures/fig7_network_timeline.png)
- **Takeaway 7:** Taxi `9` meets `426` (Feb 2–10) and `339` (Feb 12–20) strictly every 48 hours at `03:00` in `La Defense` with `< 1.2 km` driven; rare off-hour overlaps are normal-driving hours.

### Look-Alike Suspects Ruled Out
| Pair | Raw Meetings | Top `(Zone, Hour)` Count | Low-km (`<2 km`) Meetings | Mean `km_driven` (A / B) | Why Ruled Out |
|---|---:|---:|---:|---|---|
| `(135, 351)` | 19 | 2 (`Champs-Elysees`, 10h) | 0 | `9.28 / 7.53` | Scattered across 4 zones & 11 daytime hours; both actively driving |
| `(62, 112)` | 18 | 3 (`Champs-Elysees`, 16h) | 0 | `14.27 / 10.41` | Scattered across 3 busy hubs & 11 hours; normal fares (`10–14 km`) |
| `(6, 262)` | 17 | 3 (`Champs-Elysees`, 7h) | 0 | `8.27 / 9.56` | Scattered across 3 zones & 12 hours; no fixed schedule |
| `(191, 353)` | 16 | 2 (`Le Marais`, 9h) | 0 | `8.28 / 6.70` | Scattered across 4 zones & 10 hours; erratic gaps (`1–66h`) |
| `(252, 443)` | 16 | 2 (`Champs-Elysees`, 17h) | 0 | `8.47 / 8.20` | Scattered across 3 zones & 10 hours; normal driving |

---

## 4. Mission 4: Feature Engineering, Validation & Prediction

- **Rules Compliance:** Shifts rebuilt from consecutive hours; split by **`shift_start`** (`1–17 Feb` train: 16,912 rows; `18–21 Feb` val: 5,079 rows); strictly past-only features verified by a perturbation unit test; lags (`1h, 2h, 3h`) set to `NaN` across gaps; `shift_total_km` excluded; final model retrained on all `1–21 Feb` shifts.
- **Features:** Current-hour kinematics & ratios, exact `1–3h` lags & deltas, past-only within-shift cumulative/expanding stats, cyclic current & next-hour time encodings, strictly past taxi expanding stats, smoothed train-only target encodings (`zone`, `hour`, `zone×hour`, `taxi_id`), and `is_net_next_meet` (for network taxis whose next hour is `03:00` on an even date, predicting train meeting median `0.78 km`).

![Model Comparison](../outputs/figures/fig8_model_comparison.png)

| Model | Validation MAE (18–21 Feb) | Improvement vs Baseline |
|---|---:|---:|
| Simple Baseline (`next_hour_km = km_driven`) | **8.6506 km** | — |
| Global Median | 7.1211 km | −17.7% |
| Ridge Regression | 6.9636 km | −19.5% |
| `HistGradientBoostingRegressor(loss="absolute_error")` | 6.5679 km | −24.1% |
| **`HistGradientBoostingRegressor` + Network Rule** | **6.5579 km** | **−24.2%** |

*(Final `submission.csv`: 1,334 rows matching `sample_submission.csv`, 0 NaNs, min `0.78`, median `11.06`, max `27.95` km. Bonus answers in `bonus.md`.)*
