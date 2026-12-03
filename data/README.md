# TEP dataset (Braatz version)

44 data files, about 26 MB in total. Every value is separated by spaces, and there is **no header row**.

## The files

| File | Rows × columns | What it is |
|------|----------------|------------|
| `d00.dat` | **52 × 500** (transposed!) | Normal operation, training data |
| `d00_te.dat` | 960 × 52 | Normal operation, test data |
| `d01.dat` … `d21.dat` | 480 × 52 | Faulty training data, one file per fault (1–21) |
| `d01_te.dat` … `d21_te.dat` | 960 × 52 | Faulty test data, one file per fault (1–21) |

- One **row** = one time step. Samples are taken every **3 minutes**.
- One **column** = one variable (sensor or valve).

### ⚠️ d00.dat is transposed
`d00.dat` is stored the other way round: 52 rows (variables) and 500 columns (time steps).
Fix it right after loading:

```python
import pandas as pd
d00 = pd.read_csv("d00.dat", sep=r"\s+", header=None).T   # .T = transpose -> 500 x 52
```

All other files are already in the normal shape (time steps as rows).

### When does the fault start?
- **Test files (`dXX_te.dat`, 960 rows = 48 hours):** the fault is introduced after
  8 hours, so **rows 0–159 are normal and rows 160–959 are faulty**.
- **Faulty training files (`d01.dat`–`d21.dat`, 480 rows):** recorded after the fault was
  introduced, so treat all rows as faulty.

## The 52 columns

Columns 1–41 are measurements (`XMEAS_1` … `XMEAS_41`), columns 42–52 are manipulated
variables / valve positions (`XMV_1` … `XMV_11`).

| Column | Name | Description |
|--------|------|-------------|
| 1 | XMEAS_1 | A feed (stream 1) |
| 2 | XMEAS_2 | D feed (stream 2) |
| 3 | XMEAS_3 | E feed (stream 3) |
| 4 | XMEAS_4 | A and C feed (stream 4) |
| 5 | XMEAS_5 | Recycle flow (stream 8) |
| 6 | XMEAS_6 | Reactor feed rate (stream 6) |
| 7 | XMEAS_7 | Reactor pressure |
| 8 | XMEAS_8 | Reactor level |
| 9 | XMEAS_9 | Reactor temperature |
| 10 | XMEAS_10 | Purge rate (stream 9) |
| 11 | XMEAS_11 | Product separator temperature |
| 12 | XMEAS_12 | Product separator level |
| 13 | XMEAS_13 | Product separator pressure |
| 14 | XMEAS_14 | Product separator underflow (stream 10) |
| 15 | XMEAS_15 | Stripper level |
| 16 | XMEAS_16 | Stripper pressure |
| 17 | XMEAS_17 | Stripper underflow (stream 11) |
| 18 | XMEAS_18 | Stripper temperature |
| 19 | XMEAS_19 | Stripper steam flow |
| 20 | XMEAS_20 | Compressor work |
| 21 | XMEAS_21 | Reactor cooling water outlet temperature |
| 22 | XMEAS_22 | Separator cooling water outlet temperature |
| 23–28 | XMEAS_23–28 | Reactor feed composition (components A–F) |
| 29–36 | XMEAS_29–36 | Purge gas composition (components A–H) |
| 37–41 | XMEAS_37–41 | Product composition (components D–H) |
| 42 | XMV_1 | D feed flow |
| 43 | XMV_2 | E feed flow |
| 44 | XMV_3 | A feed flow |
| 45 | XMV_4 | A and C feed flow |
| 46 | XMV_5 | Compressor recycle valve |
| 47 | XMV_6 | Purge valve |
| 48 | XMV_7 | Separator pot liquid flow |
| 49 | XMV_8 | Stripper liquid product flow |
| 50 | XMV_9 | Stripper steam valve |
| 51 | XMV_10 | Reactor cooling water flow |
| 52 | XMV_11 | Condenser cooling water flow |

Composition measurements (XMEAS_23–41) come from analysers and are updated less often
(every 6 or 15 minutes), so they look like "steps" when you plot them.

## The 21 faults

| Fault | Description | Type |
|-------|-------------|------|
| 1 | A/C feed ratio, B composition constant | Step |
| 2 | B composition, A/C ratio constant | Step |
| 3 | D feed temperature | Step |
| 4 | Reactor cooling water inlet temperature | Step |
| 5 | Condenser cooling water inlet temperature | Step |
| 6 | A feed loss | Step |
| 7 | C header pressure loss | Step |
| 8 | A, B, C feed composition | Random variation |
| 9 | D feed temperature | Random variation |
| 10 | C feed temperature | Random variation |
| 11 | Reactor cooling water inlet temperature | Random variation |
| 12 | Condenser cooling water inlet temperature | Random variation |
| 13 | Reaction kinetics | Slow drift |
| 14 | Reactor cooling water valve | Sticking |
| 15 | Condenser cooling water valve | Sticking |
| 16–20 | Unknown | Unknown |
| 21 | Valve for stream 4 fixed at steady-state position | Constant position |

Faults 3, 9 and 15 are known to be very hard to detect: the data barely changes.

## Source and licence

Data from Prof. Richard Braatz's group (University of Illinois), mirrored at
https://github.com/camaramm/tennessee-eastman-profBraatz.
The licence and copyright notice are in `LICENSE_Braatz_TEP.txt` and must stay with the data.
