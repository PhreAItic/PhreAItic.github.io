# Missing water, stage 5e: emulated groundwater-irrigation pumping, version 3 (2026-12-02)

Weight actually-irrigated groundwater area (moved through time) x sqrt(deficit) at 5 arc-minutes, calibrated per US state per year (USGS), per Indian state (CGWB 2022), per
European country per year (Eurostat); uncalibrated countries: the median k of all calibrated units, then a GRACE floor.
Stored at 0.25 degree, yearly, with a band (calibrated sub-national x1.5, national x2, uncalibrated x3).

Uncalibrated k = 0.952; GRACE floor raised: {'AF': 1.1, 'CA': 1.02, 'KZ': 2.08, 'TM': 1.09}

Global total: 613 km3 in 2024 (stage 5: 608; stage 5c: 626). Largest (hm3):

| cc   |   W_hm3 |
|:-----|--------:|
| IN   |  214140 |
| US   |  103816 |
| CN   |   85485 |
| PK   |   32967 |
| IR   |   32474 |
| BD   |   19578 |
| MX   |   18196 |
| TR   |   12469 |
| SA   |   11028 |
| BR   |    6313 |
| SY   |    5010 |
| ES   |    4686 |

## Independent check: France, measured BNPE groundwater irrigation per departement

77 departements with > 0.1 hm3/yr of declared groundwater irrigation, 2012-2023 (94% of the volume measured). Spread of the national total: Spearman +0.74; median factor 2.26; within x2 for 42%. Year to year, 52 departements > 2 hm3/yr: median r +0.87, positive for 98%.



# Missing water, stage 5d: tests toward a better unseen-pumping layer (2026-12-02)

W = k x area x sqrt(deficit). Units with published groundwater-irrigation pumping: European countries (Eurostat), US states (USGS
2000-2020), Indian states (CGWB 2022); French departements (BNPE measured) for spread and years only.

## (A) Level where nothing is published (the unit's whole country left out)

| area                                | k for unseen                |   units |   median_factor |   within_x2 |   within_x3 |   median_factor (>=100 hm3/yr) |   within_x2 (>=100 hm3/yr) |   within_x3 (>=100 hm3/yr) |
|:------------------------------------|:----------------------------|--------:|----------------:|------------:|------------:|-------------------------------:|---------------------------:|---------------------------:|
| A0 equipped                         | median k of other countries |      83 |            2.43 |        0.37 |        0.61 |                           2.16 |                       0.4  |                       0.69 |
| A0 equipped                         | ridge on covariates         |      83 |            2.16 |        0.45 |        0.7  |                           2    |                       0.48 |                       0.73 |
| A1 actually irrigated               | median k of other countries |      83 |            2.22 |        0.45 |        0.72 |                           1.91 |                       0.52 |                       0.85 |
| A1 actually irrigated               | ridge on covariates         |      83 |            2.12 |        0.46 |        0.75 |                           1.83 |                       0.52 |                       0.79 |
| A2 equipped, through time           | median k of other countries |      83 |            2.28 |        0.41 |        0.69 |                           1.99 |                       0.5  |                       0.79 |
| A2 equipped, through time           | ridge on covariates         |      83 |            2.13 |        0.46 |        0.7  |                           2.23 |                       0.48 |                       0.71 |
| A3 actually irrigated, through time | median k of other countries |      83 |            1.95 |        0.55 |        0.77 |                           1.88 |                       0.67 |                       0.92 |
| A3 actually irrigated, through time | ridge on covariates         |      83 |            2.22 |        0.45 |        0.76 |                           2.04 |                       0.5  |                       0.79 |

## (B) Spread inside a country whose total is known

| area                                | country                         |   years |   spearman |   median_factor |
|:------------------------------------|:--------------------------------|--------:|-----------:|----------------:|
| A0 equipped                         | US                              |      16 |      0.977 |            1.49 |
| A0 equipped                         | IN                              |       1 |      0.987 |            1.97 |
| A0 equipped                         | FR departements (BNPE measured) |      12 |      0.73  |            2.47 |
| A1 actually irrigated               | US                              |      16 |      0.982 |            1.39 |
| A1 actually irrigated               | IN                              |       1 |      0.987 |            1.98 |
| A1 actually irrigated               | FR departements (BNPE measured) |      12 |      0.741 |            2.28 |
| A2 equipped, through time           | US                              |      16 |      0.978 |            1.42 |
| A2 equipped, through time           | IN                              |       1 |      0.982 |            1.98 |
| A2 equipped, through time           | FR departements (BNPE measured) |      12 |      0.708 |            2.5  |
| A3 actually irrigated, through time | US                              |      16 |      0.983 |            1.35 |
| A3 actually irrigated, through time | IN                              |       1 |      0.982 |            2.04 |
| A3 actually irrigated, through time | FR departements (BNPE measured) |      12 |      0.74  |            2.23 |

## (C) Year to year

| area                                | units              |   n |   median_r |   share_positive |
|:------------------------------------|:-------------------|----:|-----------:|-----------------:|
| A0 equipped                         | European countries |  14 |      0.419 |             0.79 |
| A0 equipped                         | US states          |  38 |      0.653 |             1    |
| A0 equipped                         | FR departements    |  52 |      0.794 |             0.96 |
| A1 actually irrigated               | European countries |  14 |      0.43  |             0.79 |
| A1 actually irrigated               | US states          |  38 |      0.647 |             1    |
| A1 actually irrigated               | FR departements    |  52 |      0.802 |             0.96 |
| A2 equipped, through time           | European countries |  14 |      0.355 |             0.71 |
| A2 equipped, through time           | US states          |  38 |      0.627 |             0.97 |
| A2 equipped, through time           | FR departements    |  52 |      0.793 |             0.96 |
| A3 actually irrigated, through time | European countries |  14 |      0.357 |             0.71 |
| A3 actually irrigated, through time | US states          |  38 |      0.6   |             0.97 |
| A3 actually irrigated, through time | FR departements    |  52 |      0.802 |             0.96 |



# Missing water, stage 5f: which dryness measure tracks pumping (area: actually irrigated, through time) (2026-12-02)

W = k x area x sqrt(deficit). Units with published groundwater-irrigation pumping: European countries (Eurostat), US states (USGS
2000-2020), Indian states (CGWB 2022); French departements (BNPE measured) for spread and years only.

## (A) Level where nothing is published (the unit's whole country left out)

| area                                                  | k for unseen                |   units |   median_factor |   within_x2 |   within_x3 |   median_factor (>=100 hm3/yr) |   within_x2 (>=100 hm3/yr) |   within_x3 (>=100 hm3/yr) |
|:------------------------------------------------------|:----------------------------|--------:|----------------:|------------:|------------:|-------------------------------:|---------------------------:|---------------------------:|
| D0 annual deficit                                     | median k of other countries |      83 |            1.95 |        0.55 |        0.77 |                           1.88 |                       0.67 |                       0.92 |
| D0 annual deficit                                     | ridge on covariates         |      83 |            2.22 |        0.45 |        0.76 |                           2.04 |                       0.5  |                       0.79 |
| D1 growing season                                     | median k of other countries |      80 |            2.02 |        0.47 |        0.74 |                           1.99 |                       0.51 |                       0.83 |
| D1 growing season                                     | ridge on covariates         |      80 |            1.7  |        0.64 |        0.85 |                           1.58 |                       0.72 |                       0.96 |
| D2 bucket 100 mm                                      | median k of other countries |      82 |            2.07 |        0.48 |        0.79 |                           1.83 |                       0.56 |                       0.94 |
| D2 bucket 100 mm                                      | ridge on covariates         |      82 |            2.19 |        0.48 |        0.73 |                           1.94 |                       0.52 |                       0.77 |
| D3 bucket 250 mm                                      | median k of other countries |      79 |            2.11 |        0.49 |        0.75 |                           1.67 |                       0.57 |                       0.84 |
| D3 bucket 250 mm                                      | ridge on covariates         |      79 |            1.88 |        0.56 |        0.76 |                           1.87 |                       0.57 |                       0.82 |
| D4 linear year response                               | median k of other countries |      83 |            1.9  |        0.59 |        0.76 |                           1.82 |                       0.71 |                       0.9  |
| D4 linear year response                               | ridge on covariates         |      83 |            2.27 |        0.46 |        0.76 |                           1.97 |                       0.5  |                       0.79 |
| D5 annual level, growing-season swing outside tropics | median k of other countries |      80 |            1.98 |        0.53 |        0.8  |                           1.94 |                       0.57 |                       0.94 |
| D5 annual level, growing-season swing outside tropics | ridge on covariates         |      80 |            1.84 |        0.61 |        0.82 |                           1.72 |                       0.7  |                       0.94 |

## (B) Spread inside a country whose total is known

| area                                                  | country                         |   years |   spearman |   median_factor |
|:------------------------------------------------------|:--------------------------------|--------:|-----------:|----------------:|
| D0 annual deficit                                     | US                              |      16 |      0.983 |            1.35 |
| D0 annual deficit                                     | IN                              |       1 |      0.982 |            2.04 |
| D0 annual deficit                                     | FR departements (BNPE measured) |      12 |      0.74  |            2.23 |
| D1 growing season                                     | US                              |      16 |      0.985 |            1.32 |
| D1 growing season                                     | IN                              |       1 |      0.982 |            1.74 |
| D1 growing season                                     | FR departements (BNPE measured) |      12 |      0.741 |            2.22 |
| D2 bucket 100 mm                                      | US                              |      16 |      0.977 |            1.45 |
| D2 bucket 100 mm                                      | IN                              |       1 |      0.982 |            2.03 |
| D2 bucket 100 mm                                      | FR departements (BNPE measured) |      12 |      0.731 |            2.32 |
| D3 bucket 250 mm                                      | US                              |      16 |      0.912 |            1.67 |
| D3 bucket 250 mm                                      | IN                              |       1 |      0.916 |            1.82 |
| D3 bucket 250 mm                                      | FR departements (BNPE measured) |      12 |      0.622 |            3.08 |
| D4 linear year response                               | US                              |      16 |      0.982 |            1.37 |
| D4 linear year response                               | IN                              |       1 |      0.982 |            2.2  |
| D4 linear year response                               | FR departements (BNPE measured) |      12 |      0.742 |            2.28 |
| D5 annual level, growing-season swing outside tropics | US                              |      16 |      0.984 |            1.33 |
| D5 annual level, growing-season swing outside tropics | IN                              |       1 |      0.982 |            1.88 |
| D5 annual level, growing-season swing outside tropics | FR departements (BNPE measured) |      12 |      0.741 |            2.23 |

## (C) Year to year

| area                                                  | units              |   n |   median_r |   share_positive |
|:------------------------------------------------------|:-------------------|----:|-----------:|-----------------:|
| D0 annual deficit                                     | European countries |  14 |      0.357 |             0.71 |
| D0 annual deficit                                     | US states          |  38 |      0.6   |             0.97 |
| D0 annual deficit                                     | FR departements    |  52 |      0.802 |             0.96 |
| D1 growing season                                     | European countries |  14 |      0.444 |             0.71 |
| D1 growing season                                     | US states          |  38 |      0.666 |             0.97 |
| D1 growing season                                     | FR departements    |  52 |      0.813 |             0.96 |
| D2 bucket 100 mm                                      | European countries |  14 |      0.372 |             0.71 |
| D2 bucket 100 mm                                      | US states          |  38 |      0.584 |             0.97 |
| D2 bucket 100 mm                                      | FR departements    |  52 |      0.801 |             0.94 |
| D3 bucket 250 mm                                      | European countries |  12 |      0.362 |             0.75 |
| D3 bucket 250 mm                                      | US states          |  38 |      0.493 |             0.95 |
| D3 bucket 250 mm                                      | FR departements    |  52 |      0.7   |             0.94 |
| D4 linear year response                               | European countries |  14 |      0.323 |             0.79 |
| D4 linear year response                               | US states          |  38 |      0.663 |             0.97 |
| D4 linear year response                               | FR departements    |  52 |      0.802 |             0.96 |
| D5 annual level, growing-season swing outside tropics | European countries |  14 |      0.446 |             0.71 |
| D5 annual level, growing-season swing outside tropics | US states          |  38 |      0.666 |             0.97 |
| D5 annual level, growing-season swing outside tropics | FR departements    |  52 |      0.813 |             0.96 |

