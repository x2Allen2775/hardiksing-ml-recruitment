# Bonus Objective: Call the Next Meeting

## Part 1: Network Meetings in the Test Period (22 Feb – 2 Mar 2025)

Pattern learned from training period: **Taxi 9 (Ghost)** and **Taxi 339 (Contact, switched from 426 on 12 Feb)** meet every **48 hours on even-numbered dates at 03:00 in La Defense** (`km_driven < 1.2 km`, `longest_stop_min ~ 20–36 min`).

| Date | Hour | Zone | Taxi IDs | Evidence |
|---|---|---|---|---|
| 2025-02-22 | 03:00 | La Defense | 9, 339 | Both directly observed: Taxi 9 in `train.csv` night shift (`row_id=23546`, `km=0.50`, `stop=32.5m`); Taxi 339 in `test.csv` (`row_id=27166`, `to_predict=1`, `km=0.75`, `stop=36.1m`). |
| 2025-02-24 | 03:00 | La Defense | 9, 339 | Both directly observed in `test.csv` history: Taxi 9 (`row_id=29348`, `km=0.79`, `stop=20.2m`) and Taxi 339 (`row_id=28495`, `km=0.30`, `stop=20.5m`). |
| 2025-02-26 | 03:00 | La Defense | 9, 339 | Both directly observed in `test.csv` history: Taxi 9 (`row_id=27403`, `km=0.75`, `stop=23.2m`) and Taxi 339 (`row_id=31525`, `km=0.84`, `stop=22.1m`). |
| 2025-02-28 | 03:00 | La Defense | 9, 339 | Taxi 9 directly observed (`row_id=26893`, `to_predict=1`, `km=0.99`, `stop=28.6m`). Taxi 339's shift is cut off at 01:00 (`row_id=26679`), 2h before the scheduled 48h slot. |
| 2025-03-02 | 03:00 | La Defense | 9, 339 | Taxi 339 directly observed (`row_id=28576`, `to_predict=1`, `km=0.61`, `stop=22.4m`). Taxi 9's shift is cut off at 02:00 (`row_id=29581`), 1h before the scheduled 48h slot. |

## Part 2: `to_predict = 1` Rows Whose Next Hour Is a Network Meeting

- **`row_id = 29581`** (Taxi `9`, `2025-03-02 02:00:00`, `Saint-Germain`, current `km_driven = 29.19 km`): Next hour is `2025-03-02 03:00`, an even-day 03:00 slot where Taxi 339 is confirmed waiting in `La Defense` (`row_id=28576`). **Predicted `next_hour_km`: `0.78 km`** (training-period meeting-hour median = `0.78 km`, range `0.26–1.19 km`, because the Ghost pulls over for ~20–36 min).
