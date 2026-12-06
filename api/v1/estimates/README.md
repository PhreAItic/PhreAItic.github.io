# Estimates where nothing is measured: methods and tests

Each section is the research report behind one file of this folder, as committed in the project's research log.

<a id="outlook-grid"></a>
# Ungauged stage W3: the outlook between stations (2026-12-06)

Each skilful station forecast hidden; its percentile rebuilt from the skilful neighbours' percentiles (inverse distance, same
layer, within 50 km). Agreement = same tercile (dry / normal / wet); opposite = one dry, the other wet. Baseline: always normal.

## Groundwater, 1 month ahead

|   stations |   agree |   baseline_normal_agree |   opposite |   median_abs_diff |
|-----------:|--------:|------------------------:|-----------:|------------------:|
|       7380 |   0.656 |                   0.305 |      0.028 |            10.929 |

| km       |   stations |   agree |   opposite |   median_abs_diff |
|:---------|-----------:|--------:|-----------:|------------------:|
| < 5 km   |       5452 |   0.66  |      0.025 |            10.21  |
| 5-10 km  |        765 |   0.697 |      0.035 |            11.614 |
| 10-25 km |        782 |   0.624 |      0.031 |            13.184 |
| 25-50 km |        381 |   0.583 |      0.045 |            16.149 |

## Groundwater, 3 months ahead

|   stations |   agree |   baseline_normal_agree |   opposite |   median_abs_diff |
|-----------:|--------:|------------------------:|-----------:|------------------:|
|      20695 |   0.653 |                   0.412 |      0.017 |             9.901 |

| km       |   stations |   agree |   opposite |   median_abs_diff |
|:---------|-----------:|--------:|-----------:|------------------:|
| < 5 km   |      17236 |   0.66  |      0.015 |             9.411 |
| 5-10 km  |       1584 |   0.657 |      0.028 |            11.763 |
| 10-25 km |       1377 |   0.603 |      0.031 |            13.986 |
| 25-50 km |        498 |   0.534 |      0.046 |            14     |

## Rivers and lakes, 1 month ahead

|   stations |   agree |   baseline_normal_agree |   opposite |   median_abs_diff |
|-----------:|--------:|------------------------:|-----------:|------------------:|
|      19921 |   0.621 |                   0.513 |      0.025 |            10.109 |

| km       |   stations |   agree |   opposite |   median_abs_diff |
|:---------|-----------:|--------:|-----------:|------------------:|
| < 5 km   |       8572 |   0.598 |      0.034 |            10.888 |
| 5-10 km  |       4633 |   0.638 |      0.018 |             9.566 |
| 10-25 km |       5341 |   0.646 |      0.016 |             9.48  |
| 25-50 km |       1375 |   0.604 |      0.029 |            11.033 |

## Rivers and lakes, 3 months ahead

|   stations |   agree |   baseline_normal_agree |   opposite |   median_abs_diff |
|-----------:|--------:|------------------------:|-----------:|------------------:|
|      22792 |   0.671 |                   0.664 |      0.017 |             8.736 |

| km       |   stations |   agree |   opposite |   median_abs_diff |
|:---------|-----------:|--------:|-----------:|------------------:|
| < 5 km   |       9524 |   0.657 |      0.023 |             9.382 |
| 5-10 km  |       5142 |   0.688 |      0.014 |             8.325 |
| 10-25 km |       6259 |   0.689 |      0.012 |             7.984 |
| 25-50 km |       1867 |   0.635 |      0.018 |             9     |

## Water temperature, 1 month ahead

|   stations |   agree |   baseline_normal_agree |   opposite |   median_abs_diff |
|-----------:|--------:|------------------------:|-----------:|------------------:|
|       2365 |   0.727 |                    0.68 |       0.01 |             7.239 |

| km       |   stations |   agree |   opposite |   median_abs_diff |
|:---------|-----------:|--------:|-----------:|------------------:|
| < 5 km   |        740 |   0.734 |      0.001 |             7.311 |
| 5-10 km  |        546 |   0.766 |      0.007 |             6.098 |
| 10-25 km |        704 |   0.714 |      0.018 |             7.482 |
| 25-50 km |        375 |   0.68  |      0.016 |             8.242 |

## Water temperature, 3 months ahead

|   stations |   agree |   baseline_normal_agree |   opposite |   median_abs_diff |
|-----------:|--------:|------------------------:|-----------:|------------------:|
|       2552 |   0.732 |                   0.732 |      0.011 |             6.775 |

| km       |   stations |   agree |   opposite |   median_abs_diff |
|:---------|-----------:|--------:|-----------:|------------------:|
| < 5 km   |        781 |   0.761 |      0.01  |             6.519 |
| 5-10 km  |        544 |   0.744 |      0     |             5.771 |
| 10-25 km |        794 |   0.749 |      0.02  |             7     |
| 25-50 km |        433 |   0.633 |      0.009 |             8     |

## Snow, 1 month ahead

|   stations |   agree |   baseline_normal_agree |   opposite |   median_abs_diff |
|-----------:|--------:|------------------------:|-----------:|------------------:|
|       3466 |   0.754 |                   0.485 |      0.002 |             5.913 |

| km       |   stations |   agree |   opposite |   median_abs_diff |
|:---------|-----------:|--------:|-----------:|------------------:|
| < 5 km   |        460 |   0.77  |      0     |             6.213 |
| 5-10 km  |        785 |   0.75  |      0.001 |             5.789 |
| 10-25 km |       1525 |   0.746 |      0.002 |             6.078 |
| 25-50 km |        696 |   0.769 |      0.006 |             5.715 |

## Snow, 3 months ahead

|   stations |   agree |   baseline_normal_agree |   opposite |   median_abs_diff |
|-----------:|--------:|------------------------:|-----------:|------------------:|
|       4422 |   0.893 |                    0.88 |          0 |                 1 |

| km       |   stations |   agree |   opposite |   median_abs_diff |
|:---------|-----------:|--------:|-----------:|------------------:|
| < 5 km   |       1875 |   0.968 |          0 |             0.383 |
| 5-10 km  |        657 |   0.808 |          0 |             1.415 |
| 10-25 km |       1240 |   0.835 |          0 |             1.504 |
| 25-50 km |        650 |   0.872 |          0 |             1.3   |

Grid: 0.1-degree (groundwater) / 0.25-degree (rivers) cells within 10 km (groundwater) / 25 km (rivers) of a skilful station: api/v1/outlook/.

## Verdict (2026-12-06, temperature and snow added)

- Snow at 1 month carries between stations (75 % vs 49 % always-normal); at 3 months nothing (89 % vs 88 %).
- Water temperature: 73 % vs 68 % at 1 month, nothing at 3 months.
- Published: groundwater and rivers (1 and 3 months), temperature and snow (1 month).


<a id="groundwater-depth-world"></a>
# Ungauged groundwater, stage G3: depth to groundwater with no well, every country with absolute well levels (2026-12-06)

28,269 wells in 29 countries (networks whose levels track the Copernicus DEM, r >= 0.9); depth = DEM - level;
each well hidden in turn.

| method                           |   wells |   median_abs_err_m |   within_1m |   within_3m |
|:---------------------------------|--------:|-------------------:|------------:|------------:|
| country median depth             |   28269 |              2.326 |       0.26  |       0.587 |
| D2 8-well inverse distance       |   28269 |              1.846 |       0.334 |       0.627 |
| D3 median within 25 km           |   28269 |              1.866 |       0.322 |       0.631 |
| D4 learned: neighbours + terrain |   28269 |              0.715 |       0.586 |       0.801 |

## By country (>= 30 wells)

| cc   |   wells |   depth_median |   base_err |   D2_err |   D4_err |   D4_within_1m |
|:-----|--------:|---------------:|-----------:|---------:|---------:|---------------:|
| NL   |   15960 |           2.76 |       1.45 |     1.11 |     0.4  |           0.8  |
| DE   |    6613 |           8    |       5.4  |     3.92 |     1.63 |           0.37 |
| CZ   |     810 |           2.64 |       1.34 |     1.56 |     1.02 |           0.49 |
| AU   |     646 |           9.65 |       6.22 |     6.63 |     3.47 |           0.19 |
| NZ   |     624 |           5.51 |       3.61 |     3.36 |     2.81 |           0.19 |
| KR   |     559 |           5.53 |       2.87 |     4.22 |     2.99 |           0.21 |
| FR   |     517 |          11.7  |       8.57 |     7.53 |     3.82 |           0.19 |
| BE   |     439 |           8.64 |       7.83 |     6.78 |     3.57 |           0.16 |
| GB   |     298 |          10.21 |       7.28 |     5.78 |     3.34 |           0.16 |
| SE   |     285 |           7.51 |       4.15 |     4.92 |     2.81 |           0.2  |
| CA   |     256 |           5.92 |       4.13 |     5.07 |     3.93 |           0.16 |
| PT   |     184 |          18.5  |      12.89 |     7.77 |     4.99 |           0.15 |
| ZA   |     182 |           8.96 |       6.79 |     7.14 |     5.07 |           0.13 |
| IE   |     150 |           6.19 |       4.43 |     5.35 |     4.84 |           0.12 |
| ES   |     144 |          50.44 |      36.09 |    31.4  |    27.21 |           0.05 |
| LV   |     132 |           4.8  |       3.47 |     3.39 |     1.56 |           0.33 |
| EE   |     119 |           7.48 |       4.63 |     5.83 |     2.94 |           0.23 |
| DK   |     101 |           5.28 |       3.97 |     3.09 |     3.16 |           0.23 |
| SI   |      79 |           5.43 |       3.57 |     3.61 |     2.05 |           0.35 |
| PL   |      63 |           3.27 |       1.63 |     1.66 |     0.95 |           0.52 |
| HR   |      42 |           3.88 |       2.18 |     1.49 |     1.18 |           0.36 |
| FI   |      35 |           7    |       4.08 |     4.26 |     2.77 |           0.14 |

## By distance to the nearest other well

| km      |   wells |   D2_err |   D4_err |
|:--------|--------:|---------:|---------:|
| < 1 km  |   17318 |     1.24 |     0.46 |
| 1-2 km  |    4039 |     2.73 |     1.1  |
| 2-5 km  |    3938 |     3.95 |     1.71 |
| 5-20 km |    2538 |     5.75 |     3.11 |
| > 20 km |     436 |     6.29 |     4.34 |

## Networks tested for absolute levels

| network   |   r_level_vs_dem |   median_depth |   wells | absolute   |
|:----------|-----------------:|---------------:|--------:|:-----------|
| AKG       |            0.004 |           10.6 |      44 | False      |
| BBG       |            0.944 |            8.2 |    1870 | True       |
| BC        |            0.236 |           74.4 |      68 | False      |
| BCG       |           -0.067 |          135.7 |     187 | False      |
| BER       |            0.471 |           10.9 |     870 | False      |
| BOM       |            0.015 |          115.7 |    1403 | False      |
| BOMX      |            0.069 |          151.6 |      39 | False      |
| BPG       |            0.159 |           13.1 |      52 | False      |
| BROGLD    |            0.901 |            2.6 |    6889 | True       |
| BROGLD2   |            0.951 |            2.7 |    3928 | True       |
| BROGLD3   |            0.948 |            2.8 |    4005 | True       |
| BS        |            0.871 |           14.5 |      69 | False      |
| CADWR     |            0.055 |           45.8 |     181 | False      |
| CADWR2    |           -0.625 |           28.9 |      15 | False      |
| CADWR2X   |            0.235 |           38.6 |      47 | False      |
| CADWRP    |           -0.268 |           74.5 |     192 | False      |
| CADWRPX   |            0.133 |           58.4 |      91 | False      |
| CADWRX    |            0.221 |           18.2 |      75 | False      |
| CHG       |           -0.407 |          703   |     406 | False      |
| CHJ       |            0.985 |           51.7 |     143 | True       |
| CZ        |            0.995 |            2.8 |     448 | True       |
| DE        |            0.995 |           12.3 |     102 | True       |
| DK        |            0.835 |           11.4 |     215 | False      |
| EAA       |            0.829 |           55.8 |      44 | False      |
| FRDG      |            0.967 |           21   |     126 | True       |
| FRG       |            0.975 |            9.4 |     406 | True       |
| GB        |            0.044 |           12.8 |    1106 | False      |
| GBGL      |            0.931 |           11.3 |     260 | True       |
| GBX       |            0.878 |           13.3 |     425 | False      |
| GFG       |            0.48  |            5.4 |      16 | False      |
| GGMN_AT   |            0.02  |            5.3 |      96 | False      |
| GGMN_AUM  |            0.958 |            9.6 |     648 | True       |
| GGMN_BE   |            0.962 |            9.5 |     419 | True       |
| GGMN_BEM  |            0.761 |            9.5 |     251 | False      |
| GGMN_BR   |            0.157 |          472.7 |      26 | False      |
| GGMN_CRM  |            0.688 |            9.9 |      68 | False      |
| GGMN_CU   |            0.486 |            9.7 |     259 | False      |
| GGMN_CZ   |            1     |            2.4 |     369 | True       |
| GGMN_DE   |            0.989 |            4.3 |     161 | True       |
| GGMN_DEM  |            0.959 |            9.9 |     698 | True       |
| GGMN_DK   |            0.978 |            5.2 |     102 | True       |
| GGMN_DKM  |            0.816 |           14.5 |      20 | False      |
| GGMN_EE   |            0.929 |            7.5 |     123 | True       |
| GGMN_FI   |            0.993 |            6.2 |      37 | True       |
| GGMN_GBM  |            0.881 |            9   |     102 | False      |
| GGMN_HR   |            0.988 |            3.9 |      43 | True       |
| GGMN_IE   |            0.972 |            6.2 |      72 | True       |
| GGMN_JM   |            0.104 |           20.5 |     148 | False      |
| GGMN_KR   |            0.996 |            5.3 |     246 | True       |
| GGMN_KRM  |            0.988 |            5.5 |     323 | True       |
| GGMN_LV   |            0.974 |            4.8 |     132 | True       |
| GGMN_NL1  |            0.725 |            2   |    1155 | False      |
| GGMN_NL2  |            0.895 |            2.7 |    1161 | False      |
| GGMN_NL3  |            0.88  |            2.7 |    1157 | False      |
| GGMN_NL4  |            0.957 |            4   |    1159 | True       |
| GGMN_NLM  |            0.925 |            3.3 |     330 | True       |
| GGMN_NZ   |            0.94  |            3.3 |     114 | True       |
| GGMN_NZM  |            0.988 |            5.6 |     445 | True       |
| GGMN_PT   |            0.906 |           21.4 |     122 | True       |
| GGMN_PTM  |            0.995 |            9.7 |      66 | True       |
| GGMN_SE   |            0.992 |            7.7 |      28 | True       |
| GGMN_SI   |            0.994 |            5.6 |      80 | True       |
| GGMN_SK   |            1     |            3.1 |      21 | True       |
| GGMN_ZA   |            0.999 |            8.9 |     183 | True       |
| HH        |            0.669 |            7.2 |      39 | False      |
| IDWR      |           -0.191 |         1056   |      58 | False      |
| IDWRX     |            0.049 |         1368.8 |     138 | False      |
| IEE       |            0.97  |            6.2 |      78 | True       |
| INKA      |           -0.31  |          639.7 |     744 | False      |
| INTG      |            0.07  |          369.8 |     993 | False      |
| JPKU      |            0.778 |           15.9 |      33 | False      |
| MNGW      |            0.04  |            6.9 |     803 | False      |
| MTMW      |           -0.222 |          988.6 |      22 | False      |
| NGWMN     |           -0.274 |          199.2 |    1559 | False      |
| NGWMNM    |           -0.206 |          358   |      42 | False      |
| NGWMNX    |           -0.176 |          223.6 |      61 | False      |
| NIGW      |            0.989 |            4.3 |     161 | True       |
| NO        |            0.208 |          150.8 |      60 | False      |
| NRW       |            0.991 |            6.8 |     646 | True       |
| NRWM      |            0.942 |            9.4 |    2549 | True       |
| NRWX      |            0.986 |            4.4 |     159 | True       |
| NTG       |           -0.877 |           25.3 |      21 | False      |
| NZ        |           -0.481 |           38.1 |     188 | False      |
| NZGX      |            0.958 |            7.8 |      80 | True       |
| PR        |           -0.497 |           23   |      31 | False      |
| QCG       |            0.998 |            5.9 |     257 | True       |
| QLD       |           -0.428 |          113   |     297 | False      |
| SAG       |           -0.283 |           24.2 |     188 | False      |
| SCT       |            0.993 |            4.3 |      17 | True       |
| SCT2      |            0.983 |            7.7 |      21 | True       |
| SE        |            0.919 |            7.7 |     261 | True       |
| SH        |            0.799 |            9.5 |     752 | False      |
| TOSG      |           -0.706 |           31.4 |     107 | False      |
| TWDB      |           -0.102 |          461.2 |     274 | False      |
| US        |            0.464 |          107.5 |     134 | False      |
| USG       |           -0.319 |          201.8 |     878 | False      |
| USGX      |           -0.577 |          139.8 |      42 | False      |
| USGY      |            0.308 |           60.9 |     793 | False      |
| USIVG     |           -0.672 |          168.3 |      70 | False      |
| USX       |            0.597 |          183.1 |     297 | False      |
| VENG      |            0.888 |            6.7 |      35 | False      |
| VIC       |            0.087 |          172   |      62 | False      |

## Verdict (2026-12-06)

- New estimate: depth to groundwater at a point with no well, in the 29 countries whose wells report absolute levels. Learned from
  the nearest wells and the point's position in the terrain (Copernicus DEM GLO-90): median error 0.72 m (59 % within 1 m), against
  1.85 m for the 8 nearest wells alone and 2.33 m for the country's median depth. Netherlands 0.40 m, Germany 1.63 m (neighbours
  3.92 m), France 3.82 m (7.53 m). Tested with folds by 5 km block (a first run with folds by well read 0.68 m: tubes of one
  borehole leaked through lat/lon).
- Networks whose levels are depths or local datums (US, India, Australia's states, New Zealand councils...) are left out here; the
  US has its own test (G2, depth below land surface: 5.0 m with terrain vs 6.4 m neighbours).
- Terrain is the lever: the water table follows the ground, subdued, so a point's height above its local low (rivers, valleys) says
  most of what its neighbours cannot.

# Ungauged groundwater, stage G2: depth to groundwater at a US point with no well (2026-12-06)

3,866 US wells (USGS, NGWMN, state networks) converted to depth below land surface, weekly 2006-2025; each hidden in turn.
Median depth 9.5 m; median weekly-to-seasonal swing (sd) 0.70 m.

| method                                                                           |   wells |   median_abs_err_m |   within_3m |   within_10m |
|:---------------------------------------------------------------------------------|--------:|-------------------:|------------:|-------------:|
| national median depth                                                            |    3866 |              7.399 |       0.179 |        0.66  |
| D1 nearest well                                                                  |    3866 |              6.856 |       0.318 |        0.597 |
| D2 8-well inverse distance                                                       |    3866 |              6.579 |       0.312 |        0.629 |
| D3 median within 25 km                                                           |    3866 |              6.395 |       0.316 |        0.642 |
| D4 learned: neighbours + terrain (Copernicus DEM)                                |    3866 |              5.029 |       0.367 |        0.679 |
| D5 = D4 + fine terrain (GLO-30: height above the low within 500 m / 1 km, slope) |    3866 |              4.836 |       0.365 |        0.69  |

## By distance to the nearest other well

| km       |   wells |   D2_median_err |   D3_median_err |   D4_median_err |   D5_median_err |   depth_median |
|:---------|--------:|----------------:|----------------:|----------------:|----------------:|---------------:|
| < 1 km   |     283 |            2.38 |            3.52 |            3.52 |            3.06 |           7.12 |
| 1-5 km   |     905 |            6.52 |            5.84 |            4.92 |            5.15 |          11.81 |
| 5-20 km  |    1849 |            6.75 |            6.36 |            5.13 |            4.76 |           9.37 |
| 20-50 km |     643 |            7.04 |            7.12 |            5.24 |            5.18 |           9.05 |
| > 50 km  |     186 |           12    |           12    |            8.32 |            9.07 |          10.49 |

## Verdict (2026-12-06)

- Best: D5 = D4 + fine terrain (GLO-30: height above the low within 500 m / 1 km, slope) (folds by 5 km block; folds by well read 4.2 m: wells metres apart leaked through lat/lon). US wells are sparse (median 9.4 km to the next) and aquifers stacked, so the depth at a point is
  known to a few metres near wells and to tens of metres far from them; the weekly movement (W1/W2) is the sellable part away
  from wells. Pair a depth estimate with its distance class.


<a id="ungauged-rivers-world"></a>
# Ungauged rivers, stage R3: the French method on other countries (2026-12-06)

Gauges with a published catchment area placed on GloFAS v4 cells; each hidden and rebuilt from the others. M5 is the French
production method (nested gauge x 5-gauge specific flow). KGE / NSE: 1 = perfect.

## FR

1,261 gauges (1,042 with another gauge on the same river). Low-flow weeks (M6): 71% of a gauge's driest 10 % of weeks are flagged by the estimate; the share of dry weeks per year follows the gauge's with median r 0.82.

| method                                  |   gauges |   kge_median |   kge>0.5 |   nse_median |   nse_log_median |   abs_bias_median |   abs_q90_err_median |
|:----------------------------------------|---------:|-------------:|----------:|-------------:|-----------------:|------------------:|---------------------:|
| M1 nearest gauge x area                 |     1261 |        0.683 |     0.698 |        0.76  |            0.682 |             0.195 |                0.492 |
| M2 nested gauge x area                  |     1261 |        0.701 |     0.72  |        0.781 |            0.724 |             0.178 |                0.436 |
| M3 5-gauge specific flow                |     1261 |        0.74  |     0.766 |        0.825 |            0.787 |             0.162 |                0.364 |
| M5 nested x 5-gauge blend               |     1261 |        0.742 |     0.799 |        0.847 |            0.801 |             0.154 |                0.36  |
| M6 close nested (<200 km, x3) x 5-gauge |     1261 |        0.751 |     0.799 |        0.844 |            0.802 |             0.151 |                0.347 |

By distance to the nearest other gauge:

| km       |   gauges |   kge_M3 |   kge_M6 |   nse_M6 |   low_week_hit |   dry_year_r |
|:---------|---------:|---------:|---------:|---------:|---------------:|-------------:|
| < 10 km  |      740 |    0.751 |    0.771 |    0.859 |          0.723 |        0.833 |
| 10-20 km |      458 |    0.722 |    0.736 |    0.832 |          0.706 |        0.805 |
| 20-40 km |       59 |    0.626 |    0.631 |    0.711 |          0.644 |        0.737 |
| > 40 km  |        2 |   -2.285 |   -2.285 |  -13.553 |          0.608 |        0.644 |

With / without a close nested gauge:

| close_nested   |   gauges |   kge_M3 |   kge_M6 |   nse_M6 |
|:---------------|---------:|---------:|---------:|---------:|
| False          |      669 |    0.704 |    0.704 |    0.79  |
| True           |      592 |    0.777 |    0.808 |    0.894 |

Placed on the GloFAS network or not (unplaced gauges: 5-gauge estimate only):

| placed   |   gauges |   kge_M6 |   nse_M6 |
|:---------|---------:|---------:|---------:|
| False    |        2 |    0.776 |    0.826 |
| True     |     1259 |    0.751 |    0.844 |

## GB

600 gauges (467 with another gauge on the same river). Low-flow weeks (M6): 66% of a gauge's driest 10 % of weeks are flagged by the estimate; the share of dry weeks per year follows the gauge's with median r 0.74.

| method                                  |   gauges |   kge_median |   kge>0.5 |   nse_median |   nse_log_median |   abs_bias_median |   abs_q90_err_median |
|:----------------------------------------|---------:|-------------:|----------:|-------------:|-----------------:|------------------:|---------------------:|
| M1 nearest gauge x area                 |      600 |        0.559 |     0.553 |        0.633 |            0.532 |             0.252 |                0.508 |
| M2 nested gauge x area                  |      600 |        0.583 |     0.567 |        0.657 |            0.6   |             0.241 |                0.472 |
| M3 5-gauge specific flow                |      600 |        0.633 |     0.635 |        0.729 |            0.683 |             0.21  |                0.44  |
| M5 nested x 5-gauge blend               |      600 |        0.623 |     0.632 |        0.744 |            0.689 |             0.212 |                0.415 |
| M6 close nested (<200 km, x3) x 5-gauge |      600 |        0.627 |     0.625 |        0.738 |            0.692 |             0.204 |                0.433 |

By distance to the nearest other gauge:

| km       |   gauges |   kge_M3 |   kge_M6 |   nse_M6 |   low_week_hit |   dry_year_r |
|:---------|---------:|---------:|---------:|---------:|---------------:|-------------:|
| < 10 km  |      481 |    0.633 |    0.621 |    0.735 |          0.659 |        0.741 |
| 10-20 km |      115 |    0.646 |    0.653 |    0.75  |          0.656 |        0.756 |
| 20-40 km |        4 |    0.226 |    0.226 |   -0.51  |          0.609 |        0.65  |

With / without a close nested gauge:

| close_nested   |   gauges |   kge_M3 |   kge_M6 |   nse_M6 |
|:---------------|---------:|---------:|---------:|---------:|
| False          |      335 |    0.536 |    0.536 |    0.618 |
| True           |      265 |    0.688 |    0.701 |    0.812 |

Placed on the GloFAS network or not (unplaced gauges: 5-gauge estimate only):

| placed   |   gauges |   kge_M6 |   nse_M6 |
|:---------|---------:|---------:|---------:|
| False    |       21 |   -0.106 |   -1.174 |
| True     |      579 |    0.638 |    0.749 |

## US

5,836 gauges (5,121 with another gauge on the same river). Low-flow weeks (M6): 64% of a gauge's driest 10 % of weeks are flagged by the estimate; the share of dry weeks per year follows the gauge's with median r 0.78.

| method                                  |   gauges |   kge_median |   kge>0.5 |   nse_median |   nse_log_median |   abs_bias_median |   abs_q90_err_median |
|:----------------------------------------|---------:|-------------:|----------:|-------------:|-----------------:|------------------:|---------------------:|
| M1 nearest gauge x area                 |     5836 |        0.597 |     0.583 |        0.585 |            0.492 |             0.17  |                0.572 |
| M2 nested gauge x area                  |     5836 |        0.624 |     0.603 |        0.639 |            0.572 |             0.148 |                0.493 |
| M3 5-gauge specific flow                |     5836 |        0.707 |     0.711 |        0.747 |            0.678 |             0.134 |                0.481 |
| M5 nested x 5-gauge blend               |     5836 |        0.682 |     0.674 |        0.742 |            0.676 |             0.137 |                0.477 |
| M6 close nested (<200 km, x3) x 5-gauge |     5836 |        0.726 |     0.724 |        0.774 |            0.696 |             0.125 |                0.448 |

By distance to the nearest other gauge:

| km       |   gauges |   kge_M3 |   kge_M6 |   nse_M6 |   low_week_hit |   dry_year_r |
|:---------|---------:|---------:|---------:|---------:|---------------:|-------------:|
| < 10 km  |     2586 |    0.739 |    0.755 |    0.808 |          0.649 |        0.79  |
| 10-20 km |     1808 |    0.731 |    0.745 |    0.785 |          0.659 |        0.798 |
| 20-40 km |     1160 |    0.655 |    0.682 |    0.711 |          0.611 |        0.765 |
| > 40 km  |      278 |    0.424 |    0.471 |    0.406 |          0.519 |        0.653 |

With / without a close nested gauge:

| close_nested   |   gauges |   kge_M3 |   kge_M6 |   nse_M6 |
|:---------------|---------:|---------:|---------:|---------:|
| False          |     2988 |    0.649 |    0.649 |    0.66  |
| True           |     2848 |    0.776 |    0.811 |    0.878 |

Placed on the GloFAS network or not (unplaced gauges: 5-gauge estimate only):

| placed   |   gauges |   kge_M6 |   nse_M6 |
|:---------|---------:|---------:|---------:|
| False    |      299 |    0.555 |    0.548 |
| True     |     5537 |    0.737 |    0.783 |

## CA

1,484 gauges (1,180 with another gauge on the same river). Low-flow weeks (M6): 57% of a gauge's driest 10 % of weeks are flagged by the estimate; the share of dry weeks per year follows the gauge's with median r 0.64.

| method                                  |   gauges |   kge_median |   kge>0.5 |   nse_median |   nse_log_median |   abs_bias_median |   abs_q90_err_median |
|:----------------------------------------|---------:|-------------:|----------:|-------------:|-----------------:|------------------:|---------------------:|
| M1 nearest gauge x area                 |     1484 |        0.551 |     0.544 |        0.537 |            0.474 |             0.208 |                0.562 |
| M2 nested gauge x area                  |     1484 |        0.478 |     0.485 |        0.485 |            0.447 |             0.205 |                0.564 |
| M3 5-gauge specific flow                |     1484 |        0.602 |     0.603 |        0.643 |            0.596 |             0.193 |                0.501 |
| M5 nested x 5-gauge blend               |     1484 |        0.566 |     0.564 |        0.618 |            0.603 |             0.191 |                0.514 |
| M6 close nested (<200 km, x3) x 5-gauge |     1484 |        0.611 |     0.623 |        0.662 |            0.616 |             0.186 |                0.476 |

By distance to the nearest other gauge:

| km       |   gauges |   kge_M3 |   kge_M6 |   nse_M6 |   low_week_hit |   dry_year_r |
|:---------|---------:|---------:|---------:|---------:|---------------:|-------------:|
| < 10 km  |      433 |    0.685 |    0.684 |    0.726 |          0.616 |        0.707 |
| 10-20 km |      384 |    0.629 |    0.625 |    0.697 |          0.588 |        0.655 |
| 20-40 km |      385 |    0.578 |    0.605 |    0.665 |          0.567 |        0.666 |
| > 40 km  |      282 |    0.515 |    0.52  |    0.489 |          0.519 |        0.541 |

With / without a close nested gauge:

| close_nested   |   gauges |   kge_M3 |   kge_M6 |   nse_M6 |
|:---------------|---------:|---------:|---------:|---------:|
| False          |     1080 |    0.564 |    0.564 |    0.593 |
| True           |      404 |    0.707 |    0.745 |    0.809 |

Placed on the GloFAS network or not (unplaced gauges: 5-gauge estimate only):

| placed   |   gauges |   kge_M6 |   nse_M6 |
|:---------|---------:|---------:|---------:|
| False    |       55 |    0.509 |    0.416 |
| True     |     1429 |    0.618 |    0.666 |

## Verdict (2026-12-06)

- The French method carries to the US (5,537 gauges) and Great Britain (579): median NSE 0.75-0.78 at a point with no gauge.
- Improvement found on the way: a gauge on the same river counts only within 200 km along the river and x3 in catchment area
  (M6). US KGE 0.713 -> 0.735, NSE 0.754 -> 0.783 (the old rule took gauges 1,000+ km down the Mississippi as nested); Great
  Britain ties (NSE 0.75); France KGE 0.742 -> 0.751, NSE 0.848 -> 0.844. M6 is the method for the US and Great Britain;
  France keeps M7 (geology-matched donors added, KGE 0.756, NSE 0.856).
- With a close gauge on the same river: US KGE 0.81 (NSE 0.88), Great Britain 0.70 (0.81), France 0.81 (0.89), Canada 0.75 (0.81).
- Canada (1,429 gauges, sparser): M6 best again, KGE 0.62, NSE 0.67 (M3 0.61 / 0.65).

- Gauges GloFAS cannot place (catchment area ratio outside 0.67-1.5) are kept with the 5-gauge estimate alone (2026-12-06): US +299
  gauges (KGE 0.56), Canada +55 (0.51), France +2 (0.78), Great Britain +21 (KGE -0.11: their published areas do not match the river
  cell, read them as unreliable).

<a id="dynamics-world"></a>
# Ungauged stage W1: a station's weekly behaviour rebuilt from its neighbours, every country held (2026-12-05)

Each station hidden; its standardized weekly series rebuilt from the 5 nearest stations within 50 km (same layer, no co-located
sensor): D1 any network, D2 the same network first (a network measures one kind of thing: flow, river level, lake level). Countries from
Natural Earth 1:50m. NSE / r of the standardized series; low weeks = below the station's own 10th percentile.

## Rivers and lakes (flow or level)

| donors                                  |   stations |   countries |   nse_median |   nse>0.5 |   r_median |   low_weeks_hit |   low_weeks_false_alarm |
|:----------------------------------------|-----------:|------------:|-------------:|----------:|-----------:|----------------:|------------------------:|
| D1 nearest 5, any network               |      45603 |          47 |        0.622 |     0.591 |      0.804 |           0.482 |                   0.469 |
| D2 same network first                   |      45603 |          47 |        0.677 |     0.631 |      0.835 |           0.512 |                   0.44  |
| D3 D2 + same river, alike area (GloFAS) |      45603 |          47 |        0.675 |     0.624 |      0.835 |           0.512 |                   0.44  |

By distance to the nearest station:

| km       |   stations |   nse_D1 |   nse_D2 |   nse_D3 |
|:---------|-----------:|---------:|---------:|---------:|
| < 5 km   |      19407 |    0.51  |    0.581 |    0.577 |
| 5-10 km  |      10419 |    0.683 |    0.733 |    0.718 |
| 10-25 km |      12575 |    0.7   |    0.745 |    0.749 |
| 25-50 km |       3202 |    0.595 |    0.626 |    0.633 |

Countries with >= 20 stations:

| cc   |   stations |   nse_D1 |   nse_D2 |   nse_D3 |   low_hit_D2 |
|:-----|-----------:|---------:|---------:|---------:|-------------:|
| US   |      23059 |    0.657 |    0.719 |    0.718 |        0.548 |
| AU   |       5551 |    0.544 |    0.634 |    0.618 |        0.46  |
| GB   |       3060 |    0.656 |    0.651 |    0.646 |        0.442 |
| BR   |       2585 |   -0.019 |    0.032 |    0.009 |        0.36  |
| CA   |       1970 |    0.728 |    0.747 |    0.743 |        0.536 |
| TH   |       1113 |    0.389 |    0.483 |    0.457 |        0.393 |
| FI   |        855 |    0.71  |    0.729 |    0.751 |        0.569 |
| NZ   |        714 |    0.646 |    0.684 |    0.668 |        0.595 |
| BE   |        689 |    0.694 |    0.705 |    0.697 |        0.513 |
| CZ   |        577 |    0.793 |    0.794 |    0.787 |        0.631 |
| IN   |        549 |    0.293 |    0.353 |    0.338 |        0.352 |
| JP   |        523 |    0.074 |    0.076 |    0.057 |        0.221 |
| DK   |        502 |    0.766 |    0.816 |    0.815 |        0.606 |
| NO   |        479 |    0.776 |    0.776 |    0.776 |        0.607 |
| DE   |        469 |    0.818 |    0.825 |    0.806 |        0.583 |
| ES   |        441 |    0.281 |    0.322 |    0.266 |        0.349 |
| IT   |        375 |    0.476 |    0.427 |    0.408 |        0.372 |
| FR   |        334 |    0.749 |    0.746 |    0.742 |        0.583 |
| SE   |        307 |    0.673 |    0.646 |    0.637 |        0.536 |
| IE   |        287 |    0.884 |    0.878 |    0.871 |        0.675 |
| CH   |        247 |    0.66  |    0.736 |    0.735 |        0.571 |
| CO   |        205 |   -0.172 |   -0.215 |   -0.233 |        0.25  |
| AR   |        177 |    0.538 |    0.544 |    0.531 |        0.674 |
| SI   |        158 |    0.823 |    0.823 |    0.822 |        0.633 |
| NL   |        124 |    0.74  |    0.801 |    0.798 |        0.632 |
| EE   |         56 |    0.875 |    0.875 |    0.874 |        0.673 |
| ??   |         50 |    0.08  |    0.099 |    0.099 |        0.374 |
| PR   |         47 |    0.786 |    0.795 |    0.79  |        0.605 |

## Groundwater levels

| donors                    |   stations |   countries |   nse_median |   nse>0.5 |   r_median |   low_weeks_hit |   low_weeks_false_alarm |
|:--------------------------|-----------:|------------:|-------------:|----------:|-----------:|----------------:|------------------------:|
| D1 nearest 5, any network |      46776 |          44 |        0.692 |     0.66  |      0.845 |           0.609 |                   0.381 |
| D2 same network first     |      46776 |          44 |        0.695 |     0.667 |      0.846 |           0.61  |                   0.381 |

By distance to the nearest station:

| km       |   stations |   nse_D1 |   nse_D2 |
|:---------|-----------:|---------:|---------:|
| < 5 km   |      37826 |    0.754 |    0.753 |
| 5-10 km  |       4953 |    0.434 |    0.45  |
| 10-25 km |       3198 |    0.355 |    0.419 |
| 25-50 km |        799 |    0.107 |    0.227 |

Countries with >= 20 stations:

| cc   |   stations |   nse_D1 |   nse_D2 |   low_hit_D2 |
|:-----|-----------:|---------:|---------:|-------------:|
| NL   |      19373 |    0.822 |    0.824 |        0.711 |
| DE   |       8326 |    0.763 |    0.765 |        0.633 |
| US   |       5645 |    0.401 |    0.48  |        0.475 |
| AU   |       2644 |    0.493 |    0.523 |        0.535 |
| GB   |       1887 |    0.443 |    0.433 |        0.526 |
| IN   |       1738 |    0.436 |    0.435 |        0.429 |
| NZ   |        923 |    0.484 |    0.455 |        0.474 |
| CZ   |        813 |    0.666 |    0.661 |        0.571 |
| BE   |        711 |    0.562 |    0.562 |        0.488 |
| ES   |        582 |    0.552 |    0.566 |        0.512 |
| KR   |        563 |    0.143 |    0.207 |        0.277 |
| FR   |        541 |    0.547 |    0.547 |        0.494 |
| CA   |        490 |    0.168 |    0.39  |        0.416 |
| DK   |        334 |    0.366 |    0.366 |        0.439 |
| SE   |        295 |    0.639 |    0.65  |        0.591 |
| CU   |        258 |    0.509 |    0.509 |        0.5   |
| ZA   |        183 |    0.401 |    0.401 |        0.353 |
| PT   |        175 |    0.501 |    0.524 |        0.512 |
| IE   |        152 |    0.624 |    0.622 |        0.568 |
| JM   |        147 |    0.406 |    0.406 |        0.444 |
| IT   |        142 |    0.632 |    0.632 |        0.543 |
| LV   |        136 |    0.305 |    0.314 |        0.41  |
| EE   |        119 |    0.302 |    0.302 |        0.406 |
| AT   |         96 |    0.549 |    0.549 |        0.515 |
| CH   |         82 |    0.741 |    0.751 |        0.562 |
| SI   |         79 |    0.709 |    0.709 |        0.58  |
| CR   |         71 |    0.429 |    0.429 |        0.475 |
| PL   |         63 |    0.782 |    0.752 |        0.595 |
| HR   |         42 |    0.695 |    0.695 |        0.577 |
| NO   |         37 |    0.499 |    0.499 |        0.488 |
| PR   |         31 |    0.488 |    0.488 |        0.519 |

## Verdict (2026-12-05)

- The French and Dutch neighbour methods carry to every country held: a station's weekly behaviour is rebuilt at median NSE
  0.68 (rivers and lakes) and 0.70 (groundwater) from stations up to 50 km away, 47 and 44 countries.
- Kept: donors from the same network first (rivers 0.62 -> 0.68; groundwater unchanged): a network measures one kind of thing.
- Dropped: weighting river donors on the same GloFAS river and of alike upstream area (D3, 0.675): without a recorded catchment
  area, snapping a station to the 5 km grid picks the wrong river too often. France (areas known) keeps its own method (M7).
- Rivers are weakest next to another station (< 5 km, NSE 0.58): there the neighbours are often a different kind of water
  (a lake, a tidal or regulated reach, a canal). Groundwater is the opposite: strong within 5 km (0.75), weak beyond 10 km.
- Weak countries are those whose stations are reservoirs and regulated rivers (Brazil, Colombia, Japan, Spain) or sparse
  deep aquifers (groundwater in Korea 0.21, Canada 0.39, the US 0.48): there the estimate needs the local model, not neighbours.


<a id="ungauged-rivers"></a>
# Ungauged rivers, stage R1: French gauges rebuilt from the others and the GloFAS drainage network (2026-12-05)

1310 Hub'Eau gauges placed on GloFAS v4 cells (upstream-area ratio 0.67-1.5) with >= 5 years of weekly flow 2000-2024;
1102 have another gauge on the same river (nested). Each gauge hidden in turn.

| method                    | gauges              |    n |   kge_median |   kge>0.5 |   nse_median |   nse>0.5 |   nse_log_median |   abs_bias_median |   abs_q90_err_median |
|:--------------------------|:--------------------|-----:|-------------:|----------:|-------------:|----------:|-----------------:|------------------:|---------------------:|
| M1 nearest gauge          | all                 | 1297 |        0.68  |     0.695 |        0.754 |     0.722 |            0.659 |             0.199 |                0.508 |
| M1 nearest gauge          | with a nested gauge | 1090 |        0.689 |     0.707 |        0.765 |     0.743 |            0.667 |             0.193 |                0.503 |
| M1 nearest gauge          | no nested gauge     |  207 |        0.596 |     0.633 |        0.676 |     0.614 |            0.6   |             0.228 |                0.526 |
| M2 nested on same river   | all                 | 1294 |        0.707 |     0.712 |        0.782 |     0.73  |            0.714 |             0.179 |                0.435 |
| M2 nested on same river   | with a nested gauge | 1087 |        0.724 |     0.727 |        0.798 |     0.752 |            0.726 |             0.172 |                0.421 |
| M2 nested on same river   | no nested gauge     |  207 |        0.596 |     0.633 |        0.676 |     0.614 |            0.6   |             0.228 |                0.526 |
| M3 5-gauge specific flow  | all                 | 1306 |        0.736 |     0.762 |        0.823 |     0.793 |            0.777 |             0.165 |                0.369 |
| M3 5-gauge specific flow  | with a nested gauge | 1098 |        0.746 |     0.773 |        0.828 |     0.81  |            0.783 |             0.16  |                0.358 |
| M3 5-gauge specific flow  | no nested gauge     |  208 |        0.691 |     0.702 |        0.767 |     0.707 |            0.736 |             0.196 |                0.432 |
| M5 nested x 5-gauge blend | all                 | 1295 |        0.751 |     0.788 |        0.846 |     0.82  |            0.799 |             0.154 |                0.365 |
| M5 nested x 5-gauge blend | with a nested gauge | 1087 |        0.76  |     0.804 |        0.853 |     0.842 |            0.807 |             0.144 |                0.357 |
| M5 nested x 5-gauge blend | no nested gauge     |  208 |        0.691 |     0.702 |        0.767 |     0.707 |            0.736 |             0.196 |                0.432 |
| M4 learned from 5 donors  | all                 | 1306 |        0.68  |     0.724 |        0.791 |     0.798 |            0.754 |             0.19  |                0.429 |
| M4 learned from 5 donors  | with a nested gauge | 1098 |        0.69  |     0.747 |        0.799 |     0.817 |            0.768 |             0.185 |                0.416 |
| M4 learned from 5 donors  | no nested gauge     |  208 |        0.596 |     0.606 |        0.687 |     0.697 |            0.68  |             0.214 |                0.498 |

KGE and NSE: 1 = perfect; NSE 0 = no better than the gauge's own long-term mean (which an ungauged point does not have).
abs_q90_err: error of the low flow exceeded 90 % of weeks.

## M5 by distance to the nearest other gauge

| km       |   n |   kge_median |   nse_median |   abs_bias_median |
|:---------|----:|-------------:|-------------:|------------------:|
| < 10 km  | 768 |        0.761 |        0.857 |             0.147 |
| 10-20 km | 463 |        0.736 |        0.837 |             0.156 |
| 20-40 km |  57 |        0.567 |        0.694 |             0.21  |
| > 40 km  |   3 |        0.6   |        0.597 |             0.283 |

Verdict: an ungauged French river point within 20 km of a gauge can be given its weekly flow with median KGE 0.74-0.76 and NSE
0.84-0.86 (M5: the nested gauge on the same river, scaled by catchment area, blended with the 5 nearest gauges' specific flow).
Quality falls with distance: 20-40 km, KGE 0.57; beyond, too few cases. The drainage network adds real value (nested gauges:
NSE 0.78 vs 0.75 for the nearest gauge alone; blend 0.85). The learned model (M4) does not beat the simple blend. Weak point: low
flows (median error 36 %), which depend on geology the method does not see yet. Sparse networks (most of the world) will sit in the
20-40 km+ class or worse: there the next step is a rainfall-runoff or GloFAS-type simulation corrected by the nearest gauges.
Sources: Hub'Eau hydrometry (Etalab), GloFAS v4 static maps (JRC, CC BY 4.0, data/global/glofas, not committed).

# Ungauged rivers, stage R2: low flows corrected with catchment geology and soils (2026-12-05)

1295 French gauges, hidden one at a time (R1 M5), corrected by a model trained on the other folds (5 folds).

| method                             |   gauges |   kge_median |   nse_median |   nse_log_median |   abs_bias_median |   abs_q90_err_median |
|:-----------------------------------|---------:|-------------:|-------------:|-----------------:|------------------:|---------------------:|
| M5 (R1)                            |     1295 |        0.751 |        0.846 |            0.799 |             0.154 |                0.365 |
| M5 + geology correction (R2)       |     1295 |        0.737 |        0.836 |            0.783 |             0.165 |                0.379 |
| M6 analog donors (geology-matched) |     1295 |        0.741 |        0.835 |            0.783 |             0.157 |                0.383 |
| M7 M5 x M6 blend                   |     1295 |        0.756 |        0.856 |            0.808 |             0.149 |                0.361 |

## Item 10 recomputed: weeks below the minimum flow

| method                       | threshold   |   mae_weeks |   class_right |   dry_year_hit |   dry_year_false_alarm |
|:-----------------------------|:------------|------------:|--------------:|---------------:|-----------------------:|
| M5 (R1)                      | 10 %        |       2.917 |         0.702 |          0.545 |                  0.273 |
| M5 (R1)                      | 20 %        |       4.404 |         0.71  |          0.776 |                  0.159 |
| M5 + geology correction (R2) | 10 %        |       3.003 |         0.701 |          0.618 |                  0.314 |
| M5 + geology correction (R2) | 20 %        |       4.411 |         0.716 |          0.82  |                  0.184 |

Verdict: the GloFAS geology does not fix the low flows. Correcting the neighbour estimate from catchment parameters (R2) makes it
slightly worse (Q90 error 36.5 % -> 37.9 %); choosing donors that look alike (M6) alone is worse too; blending the geology-matched
donors with M5 (M7) gives a small, real gain (KGE 0.751 -> 0.756, NSE 0.846 -> 0.856, |bias| 15.4 % -> 14.9 %) but leaves the low
flow where it was (36 %). At 0.05 degree and calibrated per large catchment, the GloFAS groundwater parameters carry no local
baseflow signal the neighbours lack. The low-flow limit is saturated with these inputs; the remaining lever is a local geology
map (France: BRGM BD-LISA hydrogeological units) or recession analysis of the donors. M7 becomes the production method.
Sources added: GloFAS v4 calibrated parameters and static maps (JRC, CC BY 4.0), cropped in data/global/glofas/params_*.npz.

# Missing-data item 10: weeks below the legal minimum flow at river points without a gauge (2026-12-05)

French gauges hidden one at a time (stage R1, M5 series); weeks per year with a mean flow below 10 % / 20 % of the module,
estimated vs observed. Classes: 0 weeks, 1-4, 5+. Dry year = 5+ weeks below.

| threshold      |   gauge_years |   share_years_with_any_week |   mae_weeks |   class_right |   dry_year_hit_rate |   dry_year_false_alarm |   per_gauge_r_median |
|:---------------|--------------:|----------------------------:|------------:|--------------:|--------------------:|-----------------------:|---------------------:|
| 10 % of module |         27869 |                       0.402 |       2.918 |         0.702 |               0.545 |                  0.272 |                0.702 |
| 20 % of module |         27869 |                       0.678 |       4.404 |         0.71  |               0.776 |                  0.159 |                0.789 |

Verdict: usable as a screening product. At a French river point with no gauge, the number of weeks below the legal minimum flow
(10 % of the module) is in the right class (none / 1-4 / 5+) for 70 % of years, off by 2.9 weeks on average; dry years (5+ weeks)
are caught 55 % of the time with 27 % false alarms; at 20 % of the module (the alert band many decrees use), 78 % caught, 16 % false.
The year-to-year order is right (median r 0.70-0.79). The limit is R1's low-flow error (36 %): geology-dependent baseflow is the
lever, as for recharge (item 8).

<a id="ungauged-groundwater"></a>
# Ungauged groundwater, stage G1: Dutch wells rebuilt from the other wells (2026-12-05)

14835 BRO filters with >= 150 weekly levels 2015-2025, m NAP. Each hidden in turn; the other filters of its borehole are never used as donors. Median seasonal-plus-weather standard deviation of a well: 0.27 m.

| what                       |   median |   share_good | good means      |
|:---------------------------|---------:|-------------:|:----------------|
| mean level L1              |    0.26  |        0.686 | |error| < 0.5 m |
| mean level L2              |    0.244 |        0.706 | |error| < 0.5 m |
| mean level L3              |    0.25  |        0.699 | |error| < 0.5 m |
| mean level L4              |    0.373 |        0.599 | |error| < 0.5 m |
| mean level L5              |    0.265 |        0.701 | |error| < 0.5 m |
| weekly anomaly A1 (NSE)    |    0.715 |        0.66  | NSE > 0.5       |
| weekly anomaly A1 (r)      |    0.914 |        0.816 | r > 0.7         |
| weekly anomaly A2 (NSE)    |    0.795 |        0.745 | NSE > 0.5       |
| weekly anomaly A2 (r)      |    0.936 |        0.884 | r > 0.7         |
| weekly anomaly A3 (NSE)    |    0.795 |        0.745 | NSE > 0.5       |
| weekly anomaly A3 (r)      |    0.936 |        0.881 | r > 0.7         |
| full series L2+A2 (RMSE m) |    0.296 |        0.674 | RMSE < 0.5 m    |
| full series L3+A2 (RMSE m) |    0.303 |        0.668 | RMSE < 0.5 m    |
| full series L4+A2 (RMSE m) |    0.417 |        0.57  | RMSE < 0.5 m    |
| full series L5+A2 (RMSE m) |    0.316 |        0.667 | RMSE < 0.5 m    |

## By distance to the nearest other well

| km       |   wells |   level_err_L3 |   level_err_L4 |   anomaly_nse_A2 |   anomaly_r_A2 |   rmse_L3A2 |
|:---------|--------:|---------------:|---------------:|-----------------:|---------------:|------------:|
| < 0.5 km |   10037 |          0.195 |          0.316 |            0.81  |          0.94  |       0.248 |
| 0.5-1 km |    2738 |          0.332 |          0.475 |            0.789 |          0.935 |       0.387 |
| 1-2 km   |    1336 |          0.492 |          0.619 |            0.748 |          0.92  |       0.534 |
| 2-5 km   |     516 |          0.758 |          0.667 |            0.65  |          0.889 |       0.81  |
| > 5 km   |      38 |          0.887 |          0.705 |            0.515 |          0.812 |       0.898 |


Update 2026-12-05: depth below ground (AHN terrain at 100 m, PDOK, CC0) interpolated instead of the level (L4), and a 50/50 blend
(L5). Near wells the plain level interpolation stays best (median error 0.24 m vs 0.37 m for L4): wells close together sit on the
same drainage level, the 100 m terrain adds noise. Far from wells depth below ground wins: 2-5 km 0.67 m vs 0.76 m, beyond 5 km
0.71 m vs 0.89 m. Production rule: L2 when another well is within 2 km, L4 beyond.

<a id="water-temperature"></a>
# Missing-data item 9: weekly water temperature where there is no sensor (2026-12-06)

4620 temperature series (4587 with another station within 150 km), weekly 2010-2025, hidden one at a time.

| method                                                      |   stations |   rmse_median_C |   within_1.5C |   nse_median |   abs_bias_median |
|:------------------------------------------------------------|-----------:|----------------:|--------------:|-------------:|------------------:|
| nearest station                                             |       4580 |           1.685 |         0.444 |        0.876 |             0.649 |
| 5-station blend                                             |       4585 |           1.582 |         0.469 |        0.896 |             0.567 |
| learned (donors + heat + season)                            |       4587 |           1.617 |         0.446 |        0.895 |             0.618 |
| 5-station blend + monthly lapse rate x elevation difference |       4585 |           1.535 |         0.487 |        0.903 |             0.521 |

## By distance to the nearest other station

| km        |   stations |   rmse_T2 |   rmse_T3 |   rmse_T4 |   nse_T4 |
|:----------|-----------:|----------:|----------:|----------:|---------:|
| < 10 km   |       2525 |     1.353 |     1.435 |     1.339 |    0.911 |
| 10-25 km  |       1262 |     1.688 |     1.733 |     1.621 |    0.897 |
| 25-50 km  |        540 |     1.991 |     1.988 |     1.889 |    0.886 |
| 50-150 km |        260 |     2.108 |     2.143 |     1.941 |    0.889 |

Lapse rate fitted on the other folds (degrees C per km of elevation difference, January to December): -2.0, -2.5, -3.7, -4.6, -5.2, -5.4, -5.4, -5.5, -5.2, -4.6, -3.5, -2.4.
Donors at the same place (< 50 m: one site in two feeds) are never used (2026-12-06). Elevation: Copernicus DEM GLO-90.


Verdict (2026-12-06): the lapse-rate correction (T4) is the method: 1.535 C against 1.582 C for the plain blend, the gain growing with distance (1.94 vs 2.11 C beyond 50 km). The first run's 1.50 C (2026-12-05) used co-located duplicate sensors as donors.

<a id="snow-water"></a>
# Missing-data item 12: snow water equivalent where there is no station (SNOTEL, 2026-12-05)

943 SNOTEL stations, weekly SWE November-June 2001-2025, each hidden in turn.

| method                       |   stations |   nse_median |   nse>0.5 |   apr1_abs_err_median |   peak_abs_err_median |
|:-----------------------------|-----------:|-------------:|----------:|----------------------:|----------------------:|
| nearest station              |        907 |        0.275 |     0.401 |                 0.523 |                 0.405 |
| 5-station blend              |        911 |        0.45  |     0.476 |                 0.411 |                 0.341 |
| blend x elevation regression |        909 |        0.542 |     0.528 |                 0.375 |                 0.317 |
| learned (donors + elevation) |        911 |        0.607 |     0.622 |                 0.323 |                 0.272 |

## By distance to the nearest other station

| km        |   stations |   nse_S4 |   apr1_err_S4 |
|:----------|-----------:|---------:|--------------:|
| < 10 km   |        322 |    0.672 |         0.264 |
| 10-25 km  |        422 |    0.6   |         0.321 |
| 25-50 km  |        136 |    0.465 |         0.462 |
| 50-150 km |         31 |    0.257 |         0.572 |

Verdict: at a western-US point with no snow station, weekly snow water is rebuilt with median NSE 0.61 by a model that uses the
nearest stations and the elevation difference (the nearest station alone: 0.28; elevation regression on the 5-10 nearest: 0.54).
April-1 SWE, the figure water-supply forecasts start from, is within a median 32 % (nearest station 52 %); the year's peak within
27 %. It holds within 25 km of a station (NSE 0.60-0.67) and falls off beyond (0.26 at 50-150 km). Snow at a point varies with
slope, aspect and wind more than any network sees: sell basin or elevation-band totals, not single points.

<a id="snow-water-ca"></a>
# Missing-data item 12: snow water equivalent where there is no station (Canada, CanSWE, 2026-12-06)

939 CanSWE stations (pillows and snow courses, >= 60 readings), weekly November-June 2001-2025, each hidden in turn.

| method                       |   stations |   nse_median |   nse>0.5 |   apr1_abs_err_median |   peak_abs_err_median |
|:-----------------------------|-----------:|-------------:|----------:|----------------------:|----------------------:|
| nearest station              |        659 |        0.611 |     0.428 |                 0.272 |                 0.218 |
| 5-station blend              |        892 |        0.66  |     0.605 |                 0.247 |                 0.182 |
| blend x elevation regression |        861 |        0.58  |     0.513 |                 0.249 |                 0.208 |
| learned (donors + elevation) |        902 |        0.563 |     0.543 |                 0.256 |                 0.214 |

## By distance to the nearest other station

| km        |   stations |   nse_S4 |   apr1_err_S4 |
|:----------|-----------:|---------:|--------------:|
| < 10 km   |        316 |    0.565 |         0.254 |
| 10-25 km  |        296 |    0.646 |         0.322 |
| 25-50 km  |        201 |    0.479 |         0.208 |
| 50-150 km |         89 |    0.356 |         0.232 |

## Verdict (2026-12-05)

In Canada the plain 5-station blend (S2) is best: NSE 0.66, April-1 SWE within 25 %, peak within 18 % (the US: S4 0.61 / 32 %). Co-located sites (pillow and snow course) are never donors (2026-12-06; 0.69 with them).
Snow courses are read once or twice a month, too few points to train the learned model (S4 0.58); the elevation regression
hurts where donors sit in other valleys. S2 is the Canadian method.


<a id="snow-depth-world"></a>
# Missing-data item 12: snow depth where there is no station (every country, depth tier, 2026-12-06)

9026 snow depth (cm), the depth tier's stations in every country, weekly November-June 2001-2025, each hidden in turn.

| method                       |   stations |   nse_median |   nse>0.5 |   apr1_abs_err_median |   peak_abs_err_median |
|:-----------------------------|-----------:|-------------:|----------:|----------------------:|----------------------:|
| nearest station              |       8375 |        0.58  |     0.555 |                 0.529 |                 0.262 |
| 5-station blend              |       8399 |        0.667 |     0.62  |                 0.409 |                 0.234 |
| blend x elevation regression |       8393 |        0.689 |     0.681 |                 0.394 |                 0.246 |
| learned (donors + elevation) |       8399 |        0.696 |     0.718 |                 0.367 |                 0.266 |

## By distance to the nearest other station

| km        |   stations |   nse_S4 |   apr1_err_S4 |
|:----------|-----------:|---------:|--------------:|
| < 10 km   |       2838 |    0.733 |         0.348 |
| 10-25 km  |       3651 |    0.702 |         0.401 |
| 25-50 km  |       1393 |    0.622 |         0.318 |
| 50-150 km |        519 |    0.581 |         0.347 |

## By country (>= 20 stations)

| iso2   |   stations |   nse_S2 |   nse_S3 |   nse_S4 |   apr1_err_S2 |   apr1_err_S4 |
|:-------|-----------:|---------:|---------:|---------:|--------------:|--------------:|
| US     |       5051 |    0.648 |    0.645 |    0.655 |         0.441 |         0.391 |
| DE     |        777 |    0.794 |    0.844 |    0.839 |         0.907 |         0.646 |
| CA     |        441 |    0.481 |    0.459 |    0.526 |         0.39  |         0.471 |
| SE     |        397 |    0.874 |    0.868 |    0.857 |         0.144 |         0.196 |
| AT     |        267 |    0.521 |    0.738 |    0.714 |         0.986 |         0.477 |
| JP     |        250 |    0.653 |    0.683 |    0.67  |         0.582 |         0.596 |
| RU     |        245 |    0.78  |    0.73  |    0.725 |         0.236 |         0.306 |
| CH     |        212 |   -0.162 |    0.531 |    0.557 |         0.567 |         0.303 |
| FR     |        176 |   -0.158 |    0.424 |    0.47  |         0.49  |         0.483 |
| NO     |        170 |    0.521 |    0.614 |    0.623 |         0.461 |         0.472 |
| FI     |        140 |    0.885 |    0.899 |    0.879 |         0.158 |         0.179 |
| NL     |         74 |    0.882 |    0.873 |    0.864 |       nan     |       nan     |
| CZ     |         62 |    0.481 |    0.743 |    0.797 |         0.848 |         0.544 |
| BY     |         27 |    0.836 |    0.84  |    0.827 |       nan     |       nan     |
| IT     |         21 |   -0.004 |    0.245 |   -0.14  |         0.483 |         0.468 |

## Verdict (2026-12-06)

- Snow depth at a point with no station, every country of the depth tier: the learned model (donors + elevation) rebuilds the weekly
  depth at median NSE 0.70 over 8,399 hidden stations, April-1 depth within 37 % (nearest station 53 %).
- Elevation is what matters in mountains: Switzerland -0.16 (5-station blend) -> 0.56, France -0.16 -> 0.47, Austria 0.52 -> 0.71;
  flat snowy countries are easy with any method (Sweden 0.86, Germany 0.84, Finland 0.88).
- Co-located duplicates (one Austrian site under two ids) are never donors; the first run read Austria at 0.999 because of them.

<a id="small-reservoirs"></a>
# Missing-data item 11 (pilot): how full a small reservoir is, from Sentinel-2 water area (2026-12-05)

20 Spanish reservoirs of 1-60 hm3, monthly clear Sentinel-2 scenes 2020-2024, water = scene-classification class 6 in a
5 x 5 km window around the dam; truth = MITECO weekly storage. Percent full from area alone uses a power law fitted on the other reservoirs.

Median Spearman (area vs storage): 0.56; median error of percent full: 23.0 points (storage moved over a median 56 points in the period).

| reservoir          |   cap_hm3 |   scenes |   spearman_area_storage |   mae_pct_points |   storage_range_pct |
|:-------------------|----------:|---------:|------------------------:|-----------------:|--------------------:|
| Maidevera          |        20 |       51 |                   0.909 |           18.173 |              80     |
| Torre del Águila   |        49 |       56 |                   0.819 |           44.569 |              38.733 |
| Baserca            |        22 |       43 |                   0.807 |           12.447 |              72.727 |
| Laverné            |        38 |       59 |                   0.801 |           19.773 |              78.947 |
| Algeciras          |        45 |       58 |                   0.792 |           29.831 |              53.333 |
| Cohilla, La        |        12 |       35 |                   0.787 |           14.581 |              83.333 |
| Castro, El         |         8 |       58 |                   0.777 |           25.488 |              50     |
| Ordunte            |        22 |       48 |                   0.732 |           29.628 |              59.091 |
| Campañana, La      |        14 |       48 |                   0.716 |           15.189 |              92.857 |
| Enciso             |        46 |       43 |                   0.606 |           23.707 |              95.652 |
| Crevillente        |        13 |       56 |                   0.519 |           12.005 |              61.538 |
| Horno Tejero       |        24 |       58 |                   0.488 |           35.026 |              25     |
| Casares de Arbas   |        37 |       54 |                   0.464 |           20.027 |              64.865 |
| Linares del Arroyo |        55 |       55 |                   0.394 |           14.686 |              52.593 |
| Quiebrajano        |        32 |       55 |                   0.366 |           11.35  |              44.223 |
| Barca, La          |        34 |       33 |                   0.222 |           25.186 |              55.882 |
| Eúgui              |        21 |       39 |                   0.115 |           22.241 |              33.333 |
| Certescáns         |        16 |       49 |                   0.076 |           34.312 |              56.25  |
| Santa Eulalia      |        10 |       50 |                  -0.065 |           31.717 |              50     |
| Castrejón          |        44 |       59 |                  -0.646 |           38.62  |              38.636 |

Verdict (pilot): the method works where the window sees only the reservoir. Half of the 20 reservoirs track their storage closely
from satellite water area (Spearman 0.72-0.91; percent full within 12-30 points from area alone), the others do not: the 5 x 5 km
box around the dam also catches the river below or other water (Castrejon sits on the Tagus: negative), mountain shadow and snow
confuse the 20 m water class (Certescans, Eugui, in the Pyrenees), and some dam points are off the lake. Next, still without keys:
each reservoir's own outline from the JRC Global Surface Water maximum-extent map (public download, CC BY 4.0-type EC reuse) as a
mask, 10 m NDWI instead of the 20 m class, and the dams' storage curves where published. No API key has been needed so far:
Sentinel-2 is read from the public bucket through the open Earth Search catalogue.

## Run with water masked by the reservoir's own GSW outline

Median Spearman 0.62; median error of percent full 19.5 points; reservoirs above 0.7: 10 of 20.

| reservoir          |   cap_hm3 |   scenes |   spearman_area_storage |   mae_pct_points |
|:-------------------|----------:|---------:|------------------------:|-----------------:|
| Torre del Águila   |        49 |       56 |                   0.97  |           39.19  |
| Maidevera          |        20 |       53 |                   0.917 |           16.469 |
| Algeciras          |        45 |       56 |                   0.908 |           24.973 |
| Baserca            |        22 |       48 |                   0.871 |           12.25  |
| Laverné            |        38 |       58 |                   0.869 |           17.427 |
| Ordunte            |        22 |       48 |                   0.813 |           26.172 |
| Campañana, La      |        14 |       47 |                   0.802 |           10.756 |
| Castro, El         |         8 |       58 |                   0.789 |           29.675 |
| Linares del Arroyo |        55 |       56 |                   0.742 |           13.886 |
| Cohilla, La        |        12 |       41 |                   0.706 |           13.893 |
| Enciso             |        46 |       43 |                   0.541 |           25.337 |
| Crevillente        |        13 |       54 |                   0.498 |           12.193 |
| Casares de Arbas   |        37 |       47 |                   0.471 |           18.614 |
| Horno Tejero       |        24 |       58 |                   0.417 |           32.639 |
| Quiebrajano        |        32 |       54 |                   0.416 |           12.389 |
| Barca, La          |        34 |       33 |                   0.365 |           20.353 |
| Eúgui              |        21 |       40 |                   0.205 |           17.794 |
| Certescáns         |        16 |       50 |                   0.086 |           31.855 |
| Santa Eulalia      |        10 |       50 |                  -0.061 |           24.333 |
| Castrejón          |        44 |       59 |                  -0.324 |           34.619 |
Verdict (masked run): the reservoir's own outline lifts the median Spearman from 0.56 to 0.62 and cuts the percent-full error from
23 to 19.5 points; 10 of 20 reservoirs track storage at 0.70-0.97. What still fails is understood: Pyrenean reservoirs (Certescans,
Eugui: snow, shadow and steep shores in the 20 m scene classification) and run-of-river reservoirs whose surface barely moves while
storage does (Castrejon on the Tagus). Next without keys: 10 m NDWI with a snow test for mountain sites, and flagging run-of-river
reservoirs (small range of area) as out of scope. Sellable now for lowland and plateau reservoirs: monthly percent full within
about 10-25 points, from imagery alone.

<a id="network-losses"></a>
# Missing-data item 4: drinking-water network losses for French services that do not report them (2026-12-05)

SISPEA distribution services 2012-2025. yield = network yield P104.3 (%); ilp = linear loss index (m3/km/day) from the declared volumes.

Reporting per year:

|   year |   services |   yield_reported |   ilp_computable |
|-------:|-----------:|-----------------:|-----------------:|
|   2018 |      11621 |            0.584 |            0.548 |
|   2019 |      11126 |            0.596 |            0.556 |
|   2020 |      10582 |            0.626 |            0.582 |
|   2021 |      10384 |            0.637 |            0.592 |
|   2022 |      10152 |            0.638 |            0.606 |
|   2023 |       9942 |            0.735 |            0.692 |
|   2024 |       9342 |            0.834 |            0.814 |
|   2025 |       8878 |            0.573 |            0.549 |

| target   | task   | method             |   service_years |   MAE_points |   median_abs_err |   within5 |   median_abs_log |   within_x1.5 |
|:---------|:-------|:-------------------|----------------:|-------------:|-----------------:|----------:|-----------------:|--------------:|
| yield    | GAP    | nearest other year |           86927 |        6.915 |            4.5   |     0.54  |          nan     |       nan     |
| yield    | GAP    | model              |           86927 |        6.201 |            4.204 |     0.562 |          nan     |       nan     |
| yield    | COLD   | departement median |           88213 |        9.823 |            7.7   |     0.346 |          nan     |       nan     |
| yield    | COLD   | model              |           88213 |        9.486 |            7.355 |     0.359 |          nan     |       nan     |
| ilp      | GAP    | nearest other year |           81572 |      nan     |          nan     |   nan     |            0.287 |         0.617 |
| ilp      | GAP    | model              |           81572 |      nan     |          nan     |   nan     |            0.266 |         0.65  |
| ilp      | COLD   | departement median |           82929 |      nan     |          nan     |   nan     |            0.593 |         0.364 |
| ilp      | COLD   | model              |           82929 |      nan     |          nan     |   nan     |            0.465 |         0.448 |

Loss volume per departement and year, hidden services filled (ilp x network length):

| task   |   departement_years |   wape_baseline |   wape_model |
|:-------|--------------------:|----------------:|-------------:|
| GAP    |                1365 |           1.251 |        0.636 |
| COLD   |                1365 |           0.675 |        0.223 |

Verdict. Services that report other years: network efficiency filled with median error 4.2 points (MAE 6.2; nearest year 4.5 /
6.9), losses per km within x1.5 for 65 %. Services that never report: efficiency median error 7.4 points (departement median 7.7),
losses per km within x1.5 for 45 % (36 %). Totals of lost water per departement and year with the silent services filled: 22 %
WAPE (departement median per km: 68 %). The GAP departement total (64 %) is worse than COLD because the GAP set is restricted to
services with history and a few very long rural networks dominate; use COLD-type fills for totals. Sell: departement and
intercommunal totals of non-revenue water; per service, a range, not a value.

## Stage 4b: with the service's communes (count, population, pipe km per commune and per 1,000 inhabitants)

| target   | task   | method             |   service_years |   MAE_points |   median_abs_err |   within5 |   median_abs_log |   within_x1.5 |
|:---------|:-------|:-------------------|----------------:|-------------:|-----------------:|----------:|-----------------:|--------------:|
| yield    | GAP    | nearest other year |           86927 |        6.915 |            4.5   |     0.54  |          nan     |       nan     |
| yield    | GAP    | model              |           86927 |        6.205 |            4.219 |     0.562 |          nan     |       nan     |
| yield    | COLD   | departement median |           88213 |        9.823 |            7.7   |     0.346 |          nan     |       nan     |
| yield    | COLD   | model              |           88213 |        9.471 |            7.353 |     0.36  |          nan     |       nan     |
| ilp      | GAP    | nearest other year |           81572 |      nan     |          nan     |   nan     |            0.287 |         0.617 |
| ilp      | GAP    | model              |           81572 |      nan     |          nan     |   nan     |            0.267 |         0.65  |
| ilp      | COLD   | departement median |           82929 |      nan     |          nan     |   nan     |            0.593 |         0.364 |
| ilp      | COLD   | model              |           82929 |      nan     |          nan     |   nan     |            0.465 |         0.448 |

| task   |   departement_years |   wape_baseline |   wape_model |
|:-------|--------------------:|----------------:|-------------:|
| GAP    |                1365 |           1.251 |        0.193 |
| COLD   |                1365 |           0.675 |        0.176 |
Verdict 4b: the communes a service supplies (how many, how populous, pipe km per commune and per 1,000 inhabitants) leave the
per-service errors where they were but fix the totals: lost water per departement and year with the hidden services filled,
WAPE 64 % -> 19 % (services with history) and 22 % -> 18 % (silent services). The long rural networks whose losses were
over-extrapolated are now recognised. Adopted.

# Missing-data item 3: surface-water abstraction where it is not reported (2026-12-05)

## France: the register nowcast split by source (departement WAPE, 2015-2023 rolling origin)

| use   | source   |   departement_years |   volume_share |   wape_nowcast |   wape_copy_last_year |
|:------|:---------|--------------------:|---------------:|---------------:|----------------------:|
| AEP   | ground   |                 864 |              1 |          0.063 |                 0.073 |
| IND   | ground   |                 864 |              1 |          0.111 |                 0.121 |
| IRR   | ground   |                 770 |              1 |          0.168 |                 0.277 |

## USA: watershed nowcast of surface-water irrigation (USGS NWAA irrwdsw), WAPE, target years 2012-2020

|                   |   last known value |   mean of last 3 |   nowcast |
|:------------------|-------------------:|-----------------:|----------:|
| ('CONUS', 1)      |              0.054 |            0.045 |     0.038 |
| ('CONUS', 3)      |              0.057 |            0.054 |     0.047 |
| ('CONUS', 5)      |              0.059 |            0.059 |     0.049 |
| ('HUC8 basin', 1) |              0.156 |            0.148 |     0.121 |
| ('HUC8 basin', 3) |              0.194 |            0.167 |     0.152 |
| ('HUC8 basin', 5) |              0.186 |            0.164 |     0.147 |
| ('state', 1)      |              0.115 |            0.112 |     0.077 |
| ('state', 3)      |              0.147 |            0.126 |     0.109 |
| ('state', 5)      |              0.137 |            0.122 |     0.098 |

Verdict. USA: the watershed nowcast works for surface-water irrigation too: state WAPE 7.7 % one year ahead against 11.5 % for
the last known year (HUC8 12.1 % vs 15.6 %; five years ahead state 9.8 % vs 13.7 %). France: the stage-8 table above is
groundwater only: the register files loaded by fr_local_pumping.py were fetched for groundwater structures (the API's own milieu
filter does not work, so the fetcher keeps the SOUT set). Surface intakes (rivers, canals, lakes) are being fetched now
(fetch_bnpe_points.py --surface) and the same nowcast will be run on them.

# Missing-data item 5: monthly profile of drinking-water demand, Indiana public-supply meters (2026-12-05)

102 basin-years (HUC8, > 0.5 hm3/yr). Fitted c per held-out year (weather, calendar x weather): {2023: (np.float64(0.2), np.float64(0.0)), 2024: (np.float64(0.2), np.float64(0.0)), 2025: (np.float64(0.2), np.float64(0.0))}.

| profile                         |   basin_years |   misplaced_median |   misplaced_mean |   peak_share_abs_err |   r_july |
|:--------------------------------|--------------:|-------------------:|-----------------:|---------------------:|---------:|
| flat                            |           102 |             0.0425 |           0.0438 |               0.0129 |  -0      |
| calendar (other years)          |           102 |             0.0275 |           0.0305 |               0.0053 |  -0.2305 |
| weather (outdoor use ~ deficit) |           102 |             0.0327 |           0.0374 |               0.0086 |   0.1116 |
| calendar x weather anomaly      |           102 |             0.0275 |           0.0305 |               0.0053 |  -0.2305 |

Statewide metered profile: m01 0.080, m02 0.072, m03 0.076, m04 0.076, m05 0.085, m06 0.093, m07 0.095, m08 0.096, m09 0.092, m10 0.084, m11 0.074, m12 0.076

Verdict: the monthly split of drinking-water demand is the easy part. Indiana's public supply is almost flat (summer peak only
+15 % over winter months): a flat split misplaces 4.3 % of the year, a regional calendar from other years 2.8 %; the month's
weather adds nothing here (fitted weight 0 once the calendar is known). Yearly demand per commune / neighbourhood is already
emulated (France stage 6, Netherlands stage 7, US public supply 9i); the product is those totals x a regional calendar. Arid or
touristic places (Mediterranean coast, the US West) will peak harder and need their own calendar: not tested here.

<a id="monthly-timing"></a>
# Missing water, stage 9g: splitting annual pumping into months, tested on Indiana meters (2026-12-03)

Indiana SWWF monthly reported groundwater irrigation 2023-2025. misplaced = share of the year's volume put in the wrong
month (0 = perfect); peak_month_hit = predicted peak month is the metered one; r_jun/jul/aug = correlation of that month's
share across unit-years (does the profile follow early or late seasons). Calendars P3/P4 are fitted leaving the scored year out.

## HUC8 basins (77 basin-years above 0.2 hm3)

| profile                            |   units |   misplaced_median |   misplaced_volume_weighted |   peak_month_hit |   r_jun |   r_jul |   r_aug |
|:-----------------------------------|--------:|-------------------:|----------------------------:|-----------------:|--------:|--------:|--------:|
| P0 flat May-Sep                    |      77 |              0.269 |                       0.275 |            0     |   0     |  -0     |  -0     |
| P1 deficit this year               |      77 |              0.424 |                       0.437 |            0.403 |   0.616 |  -0.055 |   0.369 |
| P2 deficit climatology             |      77 |              0.28  |                       0.298 |            0.442 |   0.045 |  -0.264 |   0.229 |
| P5 crop need this year (FAO-56 Kc) |      77 |              0.193 |                       0.135 |            0.688 |   0.661 |   0.031 |   0.406 |
| P6 crop need climatology           |      77 |              0.166 |                       0.131 |            0.468 |   0.097 |  -0.231 |   0.236 |
| P3 regional calendar (other years) |      77 |              0.151 |                       0.099 |            0.623 |  -0.598 |  -0.274 |  -0.341 |
| P4 calendar x deficit anomaly      |      77 |              0.151 |                       0.099 |            0.623 |  -0.598 |  -0.274 |  -0.341 |

b (deficit exponent) per held-out year: {2023: 0.0, 2024: 0.0, 2025: 0.0}

## HUC12 (1038 HUC12-years above 0.05 hm3)

| profile                            |   units |   misplaced_median |   misplaced_volume_weighted |   peak_month_hit |   r_jun |   r_jul |   r_aug |
|:-----------------------------------|--------:|-------------------:|----------------------------:|-----------------:|--------:|--------:|--------:|
| P0 flat May-Sep                    |    1038 |              0.304 |                       0.299 |            0.003 | nan     | nan     | nan     |
| P1 deficit this year               |    1038 |              0.466 |                       0.464 |            0.262 |   0.359 |   0.009 |   0.21  |
| P2 deficit climatology             |    1038 |              0.342 |                       0.331 |            0.211 |  -0.101 |  -0.105 |  -0.004 |
| P5 crop need this year (FAO-56 Kc) |    1038 |              0.21  |                       0.188 |            0.522 |   0.395 |   0.097 |   0.247 |
| P6 crop need climatology           |    1038 |              0.198 |                       0.177 |            0.375 |  -0.075 |  -0.038 |  -0.03  |
| P3 regional calendar (other years) |    1038 |              0.186 |                       0.16  |            0.526 |  -0.381 |  -0.188 |  -0.232 |
| P4 calendar x deficit anomaly      |    1038 |              0.186 |                       0.16  |            0.526 |  -0.381 |  -0.188 |  -0.232 |

Statewide metered profile (share of the year): m01 0.002, m02 0.001, m03 0.002, m04 0.004, m05 0.027, m06 0.177, m07 0.296, m08 0.345, m09 0.132, m10 0.010, m11 0.002, m12 0.001

Verdict: a raw rain deficit puts too much in May and September (44% misplaced, worse than a flat split at 27%). Weighting PET by
a fixed FAO-56 maize crop coefficient (P5, nothing fitted on Indiana) brings it to 13.5% per basin, 19% per HUC12, close to a
calendar learned from Indiana's own meters (P3, 9.9% / 16%), and it is the only profile that follows early or late seasons
(June share r 0.66 per basin) and finds the peak month most often (69%). Production: P5 where no metered calendar exists; the
metered calendar where one does. Limits: one state, three years, maize/soy country; other crop calendars (winter wheat, rice,
orchards) need their own Kc curve.

<a id="cooling-water"></a>
# Missing-data item 6: water of sites that do not report it, tested on US power-plant cooling (2026-12-05)

EIA 2024 monthly cooling water, 630 plants with generation and reported water; each plant hidden (5 folds).

| water       | method              |   plants |   median_abs_log |   within_x1.5 |   within_x2 |   wape_by_cooling_type_total |   monthly_r_median |
|:------------|:--------------------|---------:|-----------------:|--------------:|------------:|-----------------------------:|-------------------:|
| withdrawal  | cooling-type factor |      630 |            0.307 |         0.571 |       0.757 |                        0.173 |              0.846 |
| withdrawal  | model               |      630 |            0.296 |         0.592 |       0.77  |                        0.128 |              0.874 |
| consumption | cooling-type factor |      506 |            0.268 |         0.621 |       0.787 |                        0.167 |              0.858 |
| consumption | model               |      506 |            0.298 |         0.615 |       0.781 |                        0.182 |              0.921 |

median_abs_log: typical factor error of a plant's annual volume (0.41 = x1.5, 0.69 = x2).

Verdict: a power plant that does not report its cooling water gets its annual withdrawal within a typical factor x1.35 (median
|log| 0.30; 77 % within x2) and its consumption within x1.31-1.35, from its cooling type, prime mover, fuel, generation and the
month's weather; month-to-month movement is right (r 0.87-0.92). The model hardly beats the cooling-type factor (the physics is in
the factor), so this is saturated with public plant data; totals per cooling type are within 13-18 %. Data centres follow the same
physics (evaporative cooling x heat load x weather) but no open per-site truth exists to test them: not claimable yet.
Sources: EIA thermoelectric cooling water data 2024 and EIA-860 2025 plant file (US government, public domain); 2015-2023 files sit
under archive paths that eia.gov's robots.txt disallows.

# Missing-data item 7: an industrial site's water use from its sector, size and place, France (2026-12-05)

2562 industrial groundwater structures (BNPE use IND, mean 2018-2023, > 1,000 m3/yr) linked to an ICPE industrial site within
300 m in the same commune. Each site hidden (5 folds).

| method                       |   sites |   median_abs_log |   within_x2 |   within_x3 |   spearman |   sector_total_wape |
|:-----------------------------|--------:|-----------------:|------------:|------------:|-----------:|--------------------:|
| sector median (NAF division) |    2562 |            1.167 |       0.315 |       0.479 |      0.239 |               0.726 |
| model                        |    2562 |            0.927 |       0.402 |       0.562 |      0.508 |               0.597 |

median_abs_log 0.69 = typical factor x2; 1.10 = x3.

Local stress offered with each site: departement drought-decree intensity (April-September decree-days x level, summed over
its decree zones, / 549; 0 = none; above 1 = several zones in crisis), 2019-2025: median 0.35, top 5: 79 3.95, 81 3.02, 64 2.80, 86 2.46, 83 1.68

Tested and dropped (2026-12-05): the median volume of known industrial sites within 10 km, and of the same sector within 30 km, as
extra inputs: worse (typical factor x2.61 vs x2.53). A site's water is its own process; neighbours share the place, not the use.

<a id="recharge"></a>
# Missing-data item 8: recharge emulated from rain and satellite ET against Mexico's official aquifer recharge (2026-12-05)

GPCC rain and SSEBop actual ET, 10 years (2013-2022), 0.5-degree cells summed per state; official R (DOF 2023) summed per state.

| emulated                                                         |   states |   spearman |   median_share_factor |   total_emulated_km3 |   total_official_km3 |   median_state_level_factor |
|:-----------------------------------------------------------------|---------:|-----------:|----------------------:|---------------------:|---------------------:|----------------------------:|
| sum of monthly max(P - ETa, 0)                                   |       32 |      0.625 |                 1.536 |              777.637 |              103.863 |                       7.673 |
| annual P - ETa (>= 0)                                            |       32 |      0.526 |                 1.796 |              276.988 |              103.863 |                       3.814 |
| surplus x one national share (left out)                          |       32 |      0.604 |                 1.698 |              105.482 |              103.863 |                       2.132 |
| surplus x share from deep-soil conductivity and slope (left out) |       32 |      0.545 |                 1.524 |              119.219 |              103.863 |                       2.106 |

## States

| state               |   rc_hm3 |   rc_const_hm3 |   rc_frac_hm3 |   R_official_hm3 |
|:--------------------|---------:|---------------:|--------------:|-----------------:|
| VERACRUZ            |    93559 |          10784 |         14749 |            16636 |
| CHIAPAS             |    96612 |          11136 |         17539 |            15993 |
| YUCATAN             |    18109 |           2087 |           547 |            14932 |
| TABASCO             |    29371 |           3385 |          3251 |             9257 |
| OAXACA              |    64165 |           9620 |         11097 |             5076 |
| CHIHUAHUA           |    45271 |           6787 |          4910 |             3910 |
| JALISCO             |    36989 |           5546 |          6179 |             3423 |
| SONORA              |    18270 |           2106 |          1363 |             3287 |
| SINALOA             |    18712 |           2157 |          2218 |             2944 |
| MICHOACAN           |    26139 |           3919 |          4570 |             2909 |
| GUANAJUATO          |     7241 |            835 |          1103 |             2237 |
| HIDALGO             |     1920 |            221 |           277 |             2117 |
| CAMPECHE            |    38328 |           5746 |          5959 |             2099 |
| SAN LUIS POTOSI     |    13571 |           1564 |          1649 |             2035 |
| COAHUILA            |    23091 |           3462 |          2438 |             1971 |
| GUERRERO            |    44853 |           6725 |          7919 |             1672 |
| ESTADO DE MEXICO    |     9199 |           1060 |          1653 |             1643 |
| PUEBLA              |    11962 |           1793 |          1674 |             1257 |
| NAYARIT             |    34383 |           5155 |          4810 |             1222 |
| NUEVO LEON          |    10290 |           1543 |          1215 |             1186 |
| ZACATECAS           |    12248 |           1836 |          1443 |             1065 |
| TAMAULIPAS          |    20512 |           3075 |          2513 |              999 |
| DURANGO             |    27889 |           4181 |          4192 |              967 |
| BAJA CALIFORNIA     |     6160 |            710 |           473 |              956 |
| MORELOS             |     2081 |            240 |           320 |              826 |
| QUERETARO           |     1868 |            215 |           299 |              654 |
| COLIMA              |     8220 |           1232 |          1202 |              520 |
| CIUDAD DE MEXICO    |     1427 |            165 |           226 |              513 |
| BAJA CALIFORNIA SUR |     9479 |           1421 |           770 |              454 |
| QUINTANA ROO        |    43448 |           6514 |         12368 |              406 |
| TLAXCALA            |      307 |             35 |            38 |              371 |
| AGUASCALIENTES      |     1965 |            227 |           256 |              326 |


Update (stage 8b, same day): multiplying the surplus by an infiltration share learned from the other states fixes the level: one
national share brings the state level from x7.7 to x2.1 (national total 105 vs 104 km3) with the ranking kept (Spearman 0.60);
a share depending on the deep-soil conductivity and slope of GloFAS v4 (GwPerc is a fill value over Mexico) evens the split
across states a little (share factor 1.70 -> 1.52) but not the level (x2.1) and ranks worse (0.55). Geology at 0.05 degree is too
coarse for karst and volcanic aquifers (Yucatan, the Neovolcanic axis). Recharge per state within about x2: a screening figure
where decrees are stale; per aquifer it needs the aquifer outlines (CONAGUA SIGA, unreachable from here).

<a id="public-supply"></a>
# Missing water, stage 9i: US public-supply groundwater pumping per HUC12, nowcast and meter checks (2026-12-03)

## A. Backtest (target years 2012-2020; WAPE)

|                   |   last known value |   mean of last 3 |   nowcast |
|:------------------|-------------------:|-----------------:|----------:|
| ('CONUS', 1)      |              0.011 |            0.011 |     0.013 |
| ('CONUS', 2)      |              0.013 |            0.013 |     0.016 |
| ('CONUS', 3)      |              0.015 |            0.014 |     0.021 |
| ('CONUS', 5)      |              0.012 |            0.01  |     0.039 |
| ('HUC8 basin', 1) |              0.032 |            0.033 |     0.032 |
| ('HUC8 basin', 2) |              0.038 |            0.039 |     0.04  |
| ('HUC8 basin', 3) |              0.044 |            0.044 |     0.049 |
| ('HUC8 basin', 5) |              0.055 |            0.056 |     0.07  |
| ('state', 1)      |              0.02  |            0.021 |     0.021 |
| ('state', 2)      |              0.024 |            0.024 |     0.025 |
| ('state', 3)      |              0.027 |            0.028 |     0.033 |
| ('state', 5)      |              0.033 |            0.034 |     0.051 |

80 % band factors (2016-2020 targets): HUC12|1 x1.08, state|1 x1.03, HUC12|2 x1.10, state|2 x1.03, HUC12|3 x1.11, state|3 x1.04, HUC12|5 x1.15, state|5 x1.05

## B. Meters

Production uses the last model year (2020) for 2021-2025, times the drought swing exp(0.00029 x deficit anomaly mm) taught by Minnesota meters.
Swing test (Minnesota public-supply wells 2002-2024, anomaly over the previous 5-year mean, slope fitted leaving the year out): slope_per_mm 0.000286, basin_years 1477, basin_mae_persistence 0.1229, basin_mae_swing 0.1218, state_r 0.6939, state_mae_persistence 0.05714, state_mae_swing 0.04606

| check                                                        | level                        |   units |   spearman |   wape |   within25 |   model_over_meter |   year_r |
|:-------------------------------------------------------------|:-----------------------------|--------:|-----------:|-------:|-----------:|-------------------:|---------:|
| Minnesota MPARS public-supply wells vs USGS model 2000-2020  | HUC12                        |   15233 |      0.58  |  0.62  |      0.331 |              1.031 |  nan     |
| Minnesota MPARS public-supply wells vs USGS model 2000-2020  | HUC8 basin                   |    1548 |      0.933 |  0.236 |      0.444 |              1.031 |  nan     |
| Minnesota MPARS public-supply wells vs USGS model 2000-2020  | all metered HUC12s, per year |      21 |     -0.265 |  0.068 |      1     |              1.031 |   -0.148 |
| Minnesota MPARS public-supply wells vs our nowcast 2021-2024 | HUC12                        |    2907 |      0.573 |  0.629 |      0.334 |              1.094 |  nan     |
| Minnesota MPARS public-supply wells vs our nowcast 2021-2024 | HUC8 basin                   |     296 |      0.934 |  0.254 |      0.443 |              1.094 |  nan     |
| Minnesota MPARS public-supply wells vs our nowcast 2021-2024 | all metered HUC12s, per year |       4 |      1     |  0.094 |      1     |              1.094 |    0.996 |
| Indiana SWWF public-supply wells vs our nowcast 2023-2025    | HUC12                        |    1488 |      0.471 |  0.806 |      0.207 |              0.814 |  nan     |
| Indiana SWWF public-supply wells vs our nowcast 2023-2025    | HUC8 basin                   |     108 |      0.901 |  0.296 |      0.37  |              0.814 |  nan     |
| Indiana SWWF public-supply wells vs our nowcast 2023-2025    | all metered HUC12s, per year |       3 |      0.5   |  0.186 |      1     |              0.814 |    0.172 |

Minnesota statewide change from 2020 (metered public-supply wells vs nowcast over the same HUC12s):

|   year |   metered_change_from_2020 |   nowcast_change_from_2020 |
|-------:|---------------------------:|---------------------------:|
|   2021 |                      1.09  |                      1.042 |
|   2022 |                      1.054 |                      1.014 |
|   2023 |                      1.11  |                      1.055 |
|   2024 |                      0.985 |                      0.977 |

Nevada NDWR municipal groundwater per hydrographic basin against the USGS model:

| check                      | level              |   units |   spearman |   wape |   within25 |   model_over_meter |
|:---------------------------|:-------------------|--------:|-----------:|-------:|-----------:|-------------------:|
| Nevada 2015, public supply | hydrographic basin |      77 |      0.242 |  2.657 |      0.158 |              3.131 |
| Nevada 2017, public supply | hydrographic basin |      77 |      0.308 |  3.212 |      0.123 |              3.731 |

## C. CONUS public-supply groundwater, km3

|   year |   value_m3 |
|-------:|-----------:|
|   2015 |      22.99 |
|   2016 |      23.05 |
|   2017 |      23.45 |
|   2018 |      23.68 |
|   2019 |      23.32 |
|   2020 |      23.83 |
|   2021 |      23.82 |
|   2022 |      24.19 |
|   2023 |      24    |
|   2024 |      23.98 |
|   2025 |      23.8  |


Verdict: public supply is sold as the last USGS model year carried forward with a drought swing taught by Minnesota meters
(+2.9% per 100 mm of April-September deficit anomaly). The gradient-boosted nowcast does not beat persistence here (state 1-year
WAPE 2.1% vs 2.0%), unlike irrigation. Level against meters: Minnesota x1.09, Indiana x0.81; basins rank 0.90-0.93. The swing cuts
the Minnesota statewide year error from 5.7% to 4.6% (slope fitted leaving the year out); the 2021-2024 Minnesota check is not
independent of the slope (same state), the Indiana one is (3 years, too few to judge the swing). Nevada municipal groundwater is
x3-4 below the USGS model per basin: NDWR's municipal inventory and the USGS public-supply split disagree there (Las Vegas
valley); not resolved, Nevada public supply is flagged.

