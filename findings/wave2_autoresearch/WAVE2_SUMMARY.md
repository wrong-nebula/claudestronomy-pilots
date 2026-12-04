# Claudestronomy Wave-2 7-Track GPU Discovery & Autoresearch — Live Summary

- **Updated (UTC):** `2026-12-04T08:26:15.798767+00:00`
- **GPU:** `Tesla T4` | **PyTorch:** `2.14.1+cu130` | **CUDA:** `True`
- **Status:** `COMPLETE` | **Elapsed:** `228.1 / 300 min` | **Stop Reason:** `oof_plateau_85_trials`

## 1. Track 3B-Full — ExoFOP Period-Alias / Duotransit GPU BLS + Known-Planet Masking

- **Screened:** `111` / `154` | **Harmonic/Beat Rejects:** `27` | **Solved Aliases (`PASS_CANDIDATE`, `FPP <= 0.35`):** **`11`** | **W1 Neural Loaded:** `True`

| TIC | TOI | ExoFOP P (d) | Solved P (d) | Ratio | Depth (ppm) | SNR | FPP v2 | FPP W1 | P(tgt) | Comment |
| ---: | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| 422914082 | TOI-4317.01 | 358.28 | **25.5916** | 14.00x | 1904 | 16.2 | 0.0313 | 0.0451 | 0.812 | L1 candidate; previous duotransit with maximum period of ~1431 d; now  |
| 317132251 | TOI-7717.01 | 25.21 | **25.2087** | 1.00x | 4766 | 36.1 | 0.0316 | 0.0520 | 1.000 | period and ephemeris propogate to match single transit CTOI from TSTPC |
| 303204165 | TOI-4647.01 | 8.83 | **8.8346** | 1.00x | 576 | 12.4 | 0.0319 | 0.0462 | 1.000 | potential multi near 5:4 resonance; possible TTVs |
| 308301091 | TOI-6076.01 | 720.57 | **27.7144** | 26.00x | 1520 | 11.3 | 0.0620 | 0.0488 | 0.997 | potential SV; two transits; actual period likely shorter than max peri |
| 453668803 | TOI-6564.01 | 3.99 | **3.9855** | 1.00x | 8802 | 278.5 | 0.0647 | 0.0431 | 1.000 | crowded field; possible TTVs |
| 323295479 | TOI-1861.01 | 742.51 | **67.5011** | 11.00x | 8279 | 66.9 | 0.0683 | 0.1403 | 1.000 | also CTOI from Nora Eisner; previous single now duotransit; period lik |
| 328502522 | TOI-6457.01 | 41.42 | **41.4186** | 1.00x | 5566 | 38.8 | 0.0740 | 0.0457 | 0.000 | alerted as duotransit but now have period of 41.4 days based on consec |
| 456260074 | TOI-6249.01 | 1092.00 | **49.6365** | 22.00x | 1621 | 21.0 | 0.0775 | 0.0883 | 0.944 | Duotransit. Many period aliases. Potential multi. |
| 334632624 | TOI-4361.01 | 741.42 | **26.4794** | 28.00x | 493 | 11.5 | 0.0791 | 0.1817 | 0.975 | possible L1 planet; two transits; actual period is likely shorter than |
| 53843023 | TOI-6671.01 | 100.00 | **20.8695** | 4.79x | 1047 | 7.4 | 0.0800 | 0.0697 | 1.000 | single transit; CTOI from Planet Hunters |
| 167905035 | TOI-4191.01 | 742.86 | **22.5108** | 33.00x | 413 | 9.9 | 0.0997 | 0.0516 | 1.000 | actual period is likely shorter |

## 2. Track 4-Sky — Live High-Varindex White Dwarf Planetary-Debris Sweep

- **Catalog Pool (`Varindex >= 2.0`):** `428` | **Screened:** `28` | **SIMBAD/Periodic Vetoes:** `0` | **Surviving Debris Candidates:** **`4`**

| Target | Gmag | Varindex | BLS Z | Saw Z | Asym Z | Fade | LogBF | Best P (d) | SIMBAD |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| `WDJ174554.62-131753.8` | 14.58 | n/a | 10.3 | 8.3 | 34.6 | 5.8% | 0.0 | 0.999 | `none` |
| `WDJ034722.19+435858.4` | 14.01 | n/a | 8.9 | 8.6 | 13.3 | 1.9% | 0.0 | 0.334 | `none` |
| `WDJ113227.41+151730.1` | 14.12 | n/a | 8.5 | 5.0 | 5.7 | 1.3% | 0.0 | 0.334 | `none` |
| `WDJ094846.56+242124.1` | 14.25 | n/a | 5.6 | 5.6 | 8.3 | 1.9% | -3.4 | 3.461 | `none` |

## 3. Track 2B — Differentiable Nonlinear 3D TPF Transit De-Blender (PyTorch GPU)

- **Frozen ExoFOP TPF Holdout:** `N=31` | **Configs Evaluated:** `24` | **Winner:** `nl3d_gau_stu3_bg0`

| Mode | Mean CP P(tgt) | Mean NEB P(tgt) | Crowded CP Rec | TOI-125/700 Rec | ROC-AUC | Brier | NEB FPR |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `static_gaussian_prf` | 0.6758 | 0.2693 | 57.1% | 100.0% | 0.7188 | 0.2442 | 50.0% |
| `static_empirical_psf` | 0.6689 | 0.2674 | 64.3% | 100.0% | 0.7438 | 0.2475 | 50.0% |
| `nl3d_gau_stu3_bg0` | 0.6621 | 0.0000 | 64.3% | 100.0% | 0.6729 | 0.4143 | 0.0% |
| `nl3d_gau_stu10_bg0` | 0.6875 | 0.0000 | 64.3% | 100.0% | 0.5875 | 0.4197 | 0.0% |
| `nl3d_emp_stu3_bg2` | 0.9766 | 0.4903 | 100.0% | 100.0% | 0.7875 | 0.2891 | 50.0% |
| `nl3d_emp_stu3_bg0` | 0.7351 | 0.5000 | 71.4% | 100.0% | 0.6521 | 0.3206 | 50.0% |
| `nl3d_gau_stu5_bg1` | 0.8668 | 0.5000 | 85.7% | 100.0% | 0.6833 | 0.3314 | 50.0% |
| `nl3d_gau_hub2_bg0` | 0.6875 | 0.5000 | 64.3% | 100.0% | 0.6500 | 0.3551 | 50.0% |
| `nl3d_emp_stu5_bg1` | 0.7284 | 0.5000 | 71.4% | 100.0% | 0.6792 | 0.3693 | 50.0% |
| `nl3d_emp_stu5_bg2` | 0.7926 | 0.4987 | 78.6% | 100.0% | 0.6458 | 0.3974 | 50.0% |

## 4. Track 4B — Asymmetric Comet-Tail Sawtooth Matched-Filter + TESS Fusion

- **Frozen WD Holdout:** `7` positive WDs, `1` CV/pulsators, `10` standard WDs | **Configs Swept:** `240`
- **Best Config:** `saw=99.0|bls=5.5|tess=2.2|fade=0.04`
- **Recall:** **`71.4%`** (`5/7`, Wave-1 was `71.4%` / `5/7`) | **Precision:** `100.0%` | **F1:** `0.8333` | **Std-WD FPR:** `0.0%` | **CV/Contam FPR:** `0.0%`

## 5. Track 5 — GPU Habitable-Zone Single-Transit / Monotransit Hunter

- **Bright K/M Dwarfs Screened:** `104` / `150` | **Raw Matched-Filter Hits:** `84` | **Vetted Monotransit Candidates:** **`34`**

| TIC | Tmag | Teff (K) | Epoch (BTJD) | Dur (hr) | Depth (ppm) | SNR | RUWE | P(tgt) | Status |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| 121490076 | 9.00 | 4760 | 3888.724 | 15.0 | 1718 | 32.9 | 1.11 | 1.000 | `EXOCOMET_SHARKFIN` |
| 279741379 | 6.99 | 4629 | 1433.171 | 15.0 | 3728 | 25.0 | 0.90 | 1.000 | `MONOTRANSIT` |
| 350023518 | 8.16 | 5002 | 2559.411 | 15.0 | 1013 | 23.4 | 1.15 | 1.000 | `MONOTRANSIT` |
| 456260074 | 9.04 | 4813 | 3293.113 | 15.0 | 725 | 21.7 | 1.17 | 1.000 | `EXOCOMET_SHARKFIN` |
| 301289516 | 9.07 | 4199 | 3813.921 | 4.5 | 579 | 21.5 | 0.86 | 1.000 | `EXOCOMET_SHARKFIN` |
| 377191482 | 8.81 | 5054 | 2839.081 | 15.0 | 1003 | 19.2 | 0.95 | 1.000 | `EXOCOMET_SHARKFIN` |
| 180695581 | 9.04 | 4613 | 2657.996 | 15.0 | 1336 | 17.9 | 0.96 | 1.000 | `MONOTRANSIT` |
| 77175217 | 7.77 | 4709 | 2192.878 | 15.0 | 727 | 17.3 | 1.07 | 1.000 | `MONOTRANSIT` |
| 327017634 | 8.39 | 3773 | 4128.701 | 15.0 | 1499 | 16.6 | 1.25 | 1.000 | `MONOTRANSIT` |
| 293954617 | 8.39 | 5064 | 2831.395 | 15.0 | 647 | 15.4 | 0.97 | 1.000 | `MONOTRANSIT` |
| 248853232 | 8.86 | 4746 | 3822.613 | 15.0 | 807 | 14.9 | 0.99 | 1.000 | `MONOTRANSIT` |
| 9989136 | 8.54 | 4645 | 1858.630 | 7.5 | 1767 | 14.7 | 0.93 | 0.530 | `EXOCOMET_SHARKFIN` |
| 23961340 | 8.86 | 4942 | 3511.402 | 15.0 | 1265 | 13.7 | 0.91 | 1.000 | `MONOTRANSIT` |
| 428673146 | 7.03 | 4944 | 2299.704 | 7.5 | 659 | 13.5 | 0.98 | 1.000 | `MONOTRANSIT` |
| 193023697 | 8.60 | 5039 | 2300.209 | 15.0 | 455 | 13.3 | 0.98 | 1.000 | `EXOCOMET_SHARKFIN` |
| 397362481 | 6.72 | 4634 | 3040.800 | 2.5 | 653 | 12.7 | 0.92 | 0.684 | `MONOTRANSIT` |
| 4646810 | 8.87 | 4884 | 4339.265 | 15.0 | 864 | 12.6 | 1.15 | 1.000 | `EXOCOMET_SHARKFIN` |
| 22903436 | 8.15 | 4526 | 2671.873 | 11.0 | 356 | 12.4 | 0.95 | 1.000 | `MONOTRANSIT` |
| 447283466 | 7.91 | 4634 | 1552.877 | 11.0 | 844 | 12.1 | 0.88 | 1.000 | `MONOTRANSIT` |
| 298647682 | 8.66 | 4763 | 1894.034 | 15.0 | 1008 | 11.5 | 0.94 | 1.000 | `MONOTRANSIT` |

## 6. Track 6 — GPU Batched O-C TTV Anomaly Autoresearch

- **Bright Multi-Sector TOIs Screened:** `106` / `200` | **Significant TTV Anomalies (`N>=6, dBIC>=12, RMS>=8m`):** **`49`**

| TIC | TOI | Period (d) | N_tr | Baseline (d) | TTV RMS (min) | Delta-BIC | Best Model | Disp |
| ---: | :--- | ---: | ---: | ---: | ---: | ---: | :--- | :--- |
| 464646604 | TOI-4399.01 | 7.7121 | 13 | 2144 | **48.4** | **4658.3** | `sinusoidal` | `CP` |
| 167303382 | TOI-802.01 | 3.6939 | 73 | 1060 | **26.1** | **4328.0** | `sinusoidal` | `PC` |
| 178155732 | TOI-396.01 | 5.9739 | 24 | 2879 | **43.9** | **3189.5** | `sinusoidal` | `CP` |
| 198187049 | TOI-2069.01 | 5.9214 | 66 | 1243 | **37.5** | **2224.8** | `sinusoidal` | `PC` |
| 192943720 | TOI-6712.01 | 1.8988 | 62 | 2552 | **29.7** | **1214.9** | `sinusoidal` | `PC` |
| 158241252 | TOI-4443.01 | 1.8499 | 42 | 1491 | **25.9** | **814.5** | `sinusoidal` | `CP` |
| 279741379 | TOI-186.02 | 7.7897 | 41 | 2641 | **28.0** | **605.6** | `sinusoidal` | `CP` |
| 80224448 | TOI-6965.01 | 5.9690 | 14 | 776 | **45.0** | **588.8** | `sinusoidal` | `PC` |
| 2507547 | TOI-6458.01 | 9.7827 | 15 | 1820 | **32.1** | **461.9** | `sinusoidal` | `PC` |
| 166053959 | TOI-5383.01 | 2.8115 | 32 | 1678 | **49.8** | **440.2** | `sinusoidal` | `PC` |
| 427320001 | TOI-2112.01 | 14.0108 | 9 | 897 | **60.2** | **383.4** | `sinusoidal` | `PC` |
| 166086403 | TOI-5387.01 | 2.8038 | 26 | 1677 | **47.6** | **381.9** | `sinusoidal` | `PC` |
| 66620917 | TOI-4391.01 | 5.2909 | 13 | 1106 | **18.5** | **305.4** | `sinusoidal` | `PC` |
| 438260486 | TOI-5084.01 | 5.8319 | 19 | 811 | **23.6** | **289.3** | `sinusoidal` | `PC` |
| 130181866 | TOI-1726.01 | 7.1079 | 18 | 1436 | **10.8** | **221.8** | `sinusoidal` | `CP` |
| 141186075 | TOI-4307.01 | 32.6981 | 13 | 1014 | **27.9** | **198.7** | `sinusoidal` | `CP` |
| 188646744 | TOI-5807.01 | 14.2419 | 8 | 783 | **22.3** | **198.2** | `sinusoidal` | `CP` |
| 100921768 | TOI-930.01 | 4.9004 | 11 | 2142 | **58.7** | **174.4** | `sinusoidal` | `PC` |
| 428673146 | TOI-6713.01 | 2.1538 | 41 | 2550 | **16.4** | **167.7** | `sinusoidal` | `PC` |
| 388505345 | TOI-6246.01 | 6.7785 | 33 | 935 | **9.9** | **163.3** | `sinusoidal` | `PC` |
| 271478281 | TOI-2194.01 | 15.3420 | 7 | 1841 | **9.0** | **154.5** | `sinusoidal` | `CP` |
| 188768068 | TOI-1462.01 | 2.1779 | 172 | 1842 | **18.2** | **150.8** | `sinusoidal` | `CP` |
| 167415965 | TOI-214.01 | 18.5540 | 25 | 1020 | **15.4** | **143.9** | `sinusoidal` | `PC` |
| 441420236 | TOI-2221.01 | 8.4535 | 8 | 2570 | **48.7** | **140.7** | `sinusoidal` | `CP` |
| 22221375 | TOI-652.01 | 3.9846 | 36 | 2550 | **10.5** | **135.5** | `sinusoidal` | `CP` |

## 7. Track 1B — Scaled Multimodal + Gaia-Neighbor Set Transformer Autoresearch

- **Real Training Bank:** `368` (+ `55` hard-neg aliases) | **Frozen Blind Holdout:** `32`
- **Trials Completed:** `320` | **Plateau Streak:** `82/85` | **Analytic Brier / AUC:** `0.2037` / `0.9102`
- **Best Single (`#237`):** `inception1d/concat/focal` | **Blind Hybrid Brier:** **`0.0990`** | **Blind Neural Brier:** `0.0903` | **AUC:** **`0.8906`** | **ECE:** `0.1643` | **CP TPR:** `87.5%` | **PG FPR:** `7.1%`
- **Top-5 Diverse Ensemble (OOF-Selected, Blind Holdout):** **Brier:** **`0.1082`** | **ROC-AUC:** **`0.8828`** | **ECE:** `0.1389`

