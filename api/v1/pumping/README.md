# Missing water, stage 5e: emulated groundwater-irrigation pumping, version 3 (2026-12-02)

Weight actually-irrigated groundwater area (moved through time) x sqrt(deficit) at 5 arc-minutes, calibrated per US state per year (USGS), per Indian state (CGWB 2022), per
European country per year (Eurostat); uncalibrated countries: the median k of all calibrated units, then a GRACE floor.
Stored at 0.25 degree, yearly, with a band (calibrated sub-national x1.5, national x2, uncalibrated x3).

Uncalibrated k = 0.917; GRACE floor raised: {'AF': 1.14, 'CA': 1.05, 'KZ': 2.16, 'TM': 1.13}

Global total: 598 km3 in 2024 (stage 5: 608; stage 5c: 626). Largest (hm3):

| cc   |   W_hm3 |
|:-----|--------:|
| IN   |  214826 |
| US   |  103795 |
| CN   |   79185 |
| PK   |   32630 |
| IR   |   31606 |
| MX   |   17486 |
| BD   |   14975 |
| TR   |   12469 |
| SA   |   10582 |
| BR   |    6078 |
| SY   |    4836 |
| ES   |    4603 |

## Independent check: France, measured BNPE groundwater irrigation per departement

77 departements with > 0.1 hm3/yr of declared groundwater irrigation, 2012-2023 (94% of the volume measured). Spread of the national total: Spearman +0.74; median factor 2.26; within x2 for 42%. Year to year, 52 departements > 2 hm3/yr: median r +0.86, positive for 100%.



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

