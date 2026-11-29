# Missing water, stage 5: emulated groundwater-irrigation pumping, calibrated per country (2026-11-29)

Calibration and test: Eurostat env_wat_abs groundwater abstraction for irrigation (agriculture where irrigation is not split), USGS state irrigation groundwater (USA, summed) and CGWB 2022 (India, one year), 32 countries with 5+ years, 2005-2024. Emulator: W = k x groundwater-equipped irrigated area (GMIA v5) x crop water deficit (CRU TS PET - GPCC P), per 1-degree cell.

| test | result |
|---|---|
| how much, ranking countries (Spearman, mean S vs reported) | +0.87 (countries reporting 10+ hm3: +0.86, n=16) |
| how much, uncalibrated (leave-one-country-out median k): median emulated / reported | 0.98x; within x3 for 50%, within x10 for 88% |
| which years, within a country (Pearson r, series that move, n=27) | median +0.38; positive for 81% |
| k, median over all calibrated countries | 0.233 |
| k for uncalibrated countries: median of the 6 large irrigators (>= 1 km3/yr) | 0.625; held out among them, emulated / reported ES 1.75x, FR 2.95x, GR 0.63x, IN 1.27x, TR 0.79x, US 0.78x (all within x3: True) |
| aridity as a covariate of k (as in grace_pumping_k_regime) | not used: Spearman of log k with the deficit across countries +0.19, no gain held out |

Per country:

| iso2   |   years | use         |      W_hm3 |     k |   ratio_loo |   r_year |      cv |
|:-------|--------:|:------------|-----------:|------:|------------:|---------:|--------:|
| AL     |       8 | ABS_AGR_IR  |      8.08  | 1.056 |       0.223 |    0.159 |   0.119 |
| BA     |      14 | ABS_AGR     |      1.691 | 0.406 |       0.563 |    0.016 |   0.254 |
| BE     |      18 | ABS_AGR     |     38.511 | 1.669 |       0.14  |    0.842 |   0.152 |
| BG     |      20 | ABS_AGR_IR  |      5.407 | 0.006 |      36.47  |    0.522 |   0.485 |
| CY     |      20 | ABS_AGR_IR  |    119.27  | 0.322 |       0.708 |   -0.161 |   0.077 |
| CZ     |      20 | ABS_AGR_IR  |      0.6   | 0.07  |       2.89  |    0.494 |   0.541 |
| DE     |      16 | ABS_AGR     |    201.824 | 0.158 |       1.472 |    0.484 |   0.287 |
| DK     |      20 | ABS_AGR_IR  |    201.34  | 0.273 |       0.837 |    0.752 |   0.331 |
| EE     |      20 | ABS_AGR_IR  |      1.658 | 0.497 |       0.074 |   -0.524 |   1.23  |
| ES     |      16 | ABS_AGR_IR  |   4533.22  | 0.401 |       0.569 |  nan     | nan     |
| FR     |      19 | ABS_AGR     |   1153.39  | 0.237 |       0.923 |    0.889 |   0.172 |
| GB     |      10 | ABS_AGR_IR  |     36.385 | 0.195 |       1.262 |    0.83  |   0.307 |
| GR     |      20 | ABS_AGR_IR  |   4432.55  | 0.867 |       0.258 |    0.044 |   0.151 |
| HU     |      14 | ABS_AGR_IR  |     23.784 | 0.063 |       2.899 |   -0.117 |   0.639 |
| IE     |       7 | ABS_AGR_IR  |      0.554 | 1.868 |       0.12  |  nan     | nan     |
| IN     |       1 | CGWB_IRR    | 208475     | 0.55  |       0.415 |  nan     | nan     |
| LT     |      20 | ABS_AGR_IR  |      0.21  | 0.042 |       5.62  |    0.228 |   0.68  |
| LV     |      20 | ABS_AGR_IR  |      0.243 | 0.228 |       1.046 |    0.35  |   0.344 |
| ME     |       5 | ABS_AGR_IR  |      7.256 | 1.235 |       0.188 |  nan     | nan     |
| MK     |      20 | ABS_AGR_IR  |      0.694 | 0.006 |      11.301 |   -0.158 |   1.96  |
| MT     |      20 | ABS_AGR_IR  |     21.174 | 1.073 |       0.212 |   -0.193 |   0.157 |
| NL     |      19 | ABS_AGR_IR  |     73.466 | 0.105 |       1.801 |    0.868 |   0.812 |
| PL     |       5 | ABS_AGR_IR  |      2.102 | 0.058 |       4.372 |  nan     | nan     |
| RO     |      20 | ABS_AGR_IR  |     10.15  | 0.009 |      18.737 |    0.507 |   0.924 |
| RS     |      20 | ABS_AGR_IR  |      2.753 | 0.056 |       4.342 |    0.439 |   0.566 |
| SE     |      16 | ABS_AGR_IR  |      9.688 | 0.08  |       2.964 |    0.135 |   0.212 |
| SI     |      20 | ABS_AGR_IR  |      0.397 | 0.073 |       2.837 |    0.512 |   0.61  |
| SK     |      20 | ABS_AGR_IR  |      3.573 | 0.07  |       3.296 |    0.58  |   0.374 |
| TR     |      20 | ABS_AGR_IR  |   9225.1   | 0.7   |       0.339 |    0.379 |   0.236 |
| UA     |      19 | ABS_AGR_IR  |      1.114 | 0.011 |       4.273 |    0.267 |   2.338 |
| US     |      16 | USGS_IRR_GW |  95360.5   | 0.703 |       0.324 |    0.856 |   0.11  |
| XK     |      12 | ABS_AGR_IR  |     26.216 | 0.444 |       0.388 |    0.274 |   0.632 |

Layer: 175 countries, 7981 cells a year; emulated total 607593 hm3 in 2024 (1851 cells calibrated on a national total). Largest in 2024 (hm3):

| cc   |   W_hm3 |
|:-----|--------:|
| IN   |  216077 |
| US   |  101472 |
| CN   |   62662 |
| IR   |   39568 |
| PK   |   34990 |
| MX   |   21922 |
| SA   |   17403 |
| TR   |   10411 |
| BD   |    9214 |
| SY   |    6517 |
| YE   |    5480 |
| AF   |    5211 |

Reading: the ranking and the dry years come from the irrigated-area map and the deficit; the level holds only where k is calibrated on a national total. Elsewhere it is a ranking with a level uncertain by several times. Many official series are flat or estimated (cv < 5%), which is why the year test keeps only those that move.

Published literature for scale: global groundwater irrigation about 545 km3/yr around 2000 (Siebert et al. 2010); India 208 km3 (CGWB 2022, used here), USA 80-100 km3 (USGS, used here).
