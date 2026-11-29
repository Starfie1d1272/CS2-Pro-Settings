# CS2 Professional Settings Snapshot — 2026-11

[中文版](./latest.zh-CN.md)

2026-11-29 · VRS Top 30 (2026-11-02) · 30 teams · 156 players · 153/156 settings · `vrs-core-v2`

## 1. Highlights

- **800 median eDPI** (n=148)
- **4:3** at 81.1%; **1280x960** at 70.1% (n=148 / 147)
- **Stretched scaling** at 85.1% (n=148)
- **1000 Hz polling** at 67.6%; 4000 Hz+ at 15.5% (n=148)
- **Dot + outline both off** for 88.9% (n=153)

## 2. Mouse

![mouse.png](../figures/latest/mouse.png)

- Median: **800** · Mean: **834.1** · n=148
- 600–1000 eDPI covers 67.6% of valid observations (100/148).
- Arithmetic QC: 148/148 consistent; **0 flagged** using max(2 eDPI, 1.0%) tolerance.
- DPI — 800: **53.4%** · 400: 42.6% · 1600+: 3.4% (n=148)
- Zoom sensitivity — median **1**; 1 79.9% · 0.9 4.0% · 1.1 4.0% (n=149)
- Polling — 1000: 67.6% · 2000: 16.9% · 4000: 14.2% · 8000 Hz: 1.4% (n=148)

## 3. Display

![display.png](../figures/latest/display.png)

- Aspect ratio — 4:3 81.1% · 16:9 8.1% · 5:4 6.8% (n=148)
- Resolution — 1280x960 70.1% · 1920x1080 7.5% · 1024x768 6.8% (n=147)
- Scaling mode — Stretched 85.1% · Native 8.1% · Black Bars 6.8% (n=148)
- Boost Player Contrast — enabled **82.9%** (87/105 known); disabled 18/105; missing/unknown 51/156.

## 4. Crosshair

Pixel geometry is grouped by format and reference screen height; Custom includes direct RGB. Initialize a new crosshair baseline. Custom includes direct RGB, not an inferred legacy mode selection.

| Format / units / reference height | Size median (n) | Gap median (n) | Thickness median (n) |
|---|---:|---:|---:|
| cs2-v1:px@1024 | 2 (8) | 1.5 (8) | 1.5 (8) |
| cs2-v1:px@1050 | 2 (1) | 1 (1) | 2 (1) |
| cs2-v1:px@1080 | 2.5 (20) | 1.5 (20) | 2 (20) |
| cs2-v1:px@768 | 2 (7) | 2 (7) | 1 (7) |
| cs2-v1:px@800 | 3 (1) | 2 (1) | 1 (1) |
| cs2-v1:px@864 | 2 (3) | 2 (3) | 1 (3) |
| cs2-v1:px@900 | 2 (1) | 1 (1) | 2 (1) |
| cs2-v1:px@960 | 2 (111) | 1 (111) | 2 (111) |
| cs2-v1:px@990 | 2 (1) | 1 (1) | 2 (1) |

Outline (none / full / half): 142 / 7 / 4 (n=153)

![crosshair_geometry.png](../figures/latest/crosshair_geometry.png)

- Style codes — 4 98.0% · 5 2.0% (n=153); source-provided codes, with no mechanism interpretation.
- Alpha — median **255**; 255 96.7% · 200 1.3% · 159 0.7% (n=153)
- Dot enabled — **5.9%** (9/153 known)
- Outline enabled — **7.2%** (11/153 known)
- Dot and outline both disabled: **88.9%** (n=153, both fields known)

![crosshair_color.png](../figures/latest/crosshair_color.png)

- Color categories: Custom 100.0% (n=153)
- Custom RGB: **153/153** players with complete RGB (100.0%) · 57 unique exact colors · top **0,255,0** (22.2%)

## 5. Viewmodel

- `viewmodel_fov 68`: **86.3%** (n=153)
- Dominant offset: **X=2.5, Y=0, Z=-1.5**

## 6. Radar

![radar.png](../figures/latest/radar.png)

- Radar zoom — median **0.4**; 0.4 27.1% · 0.7 19.5% · 0.35 11.3% (n=133). Values are descriptive; no directional interpretation is applied.
- Radar centered enabled: 80.4% (n=143)

## 7. Extended segments

| Segment | Teams | Players | Median eDPI |
|---|---:|---:|---:|
| VRS ∩ HLTV Consensus | 22 | 116 | 800 |
| Ranked Union | 37 | 195 | 800 |
| Core + Watchlist | 31 | 161 | 800 |
| All tracked | 38 | 200 | 800 |

## 8. Changes since previous snapshot

- Previous snapshot: 2026-11-28
- Core cohort: 155 → 156 players
- Roster turnover: 0.0%
- Matched players: 156

Matched panel (same players in both snapshots):
- dpi: 0/148 changed
- edpi: 0/148 changed
- resolution: 0/147 changed
- polling_rate: 0/148 changed

## 9. Coverage & quality

| Field | valid_n / cohort |
|---|---|
| eDPI | 148 / 156 |
| DPI | 148 / 156 |
| Zoom sensitivity | 149 / 156 |
| Mouse polling rate | 148 / 156 |
| Resolution | 147 / 156 |
| Aspect ratio | 148 / 156 |
| Scaling mode | 148 / 156 |
| Boost Player Contrast | 105 / 156 |
| Crosshair color | 153 / 156 |
| Crosshair style | 153 / 156 |
| Crosshair size | 0 / 156 |
| Crosshair gap | 0 / 156 |
| Crosshair thickness | 0 / 156 |
| Crosshair alpha | 153 / 156 |
| Crosshair dot | 153 / 156 |
| Crosshair outline | 153 / 156 |
| Viewmodel FOV | 153 / 156 |
| Radar zoom | 133 / 156 |
| Radar centered | 143 / 156 |
| Radar rotating | 0 / 156 |
| Monitor refresh rate | 0 / 156 |
| fps_max | 0 / 156 |

153/156 Core players currently have at least one usable settings field.
eDPI arithmetic QC flags 0/148 comparable observations; flags remain quality signals and do not overwrite source values.

## 10. Data & code

- Snapshot date: 2026-11-29
- Source: cs2settings
- Snapshot data: [`data/aggregate/2026-11.json`](../data/aggregate/2026-11.json)
- Project & methodology: [`README.md`](../README.md)
