# Claudestronomy Overnight 4-Track Autoresearch — Live Summary

- **Updated (UTC):** `2026-12-03T16:10:54.427903+00:00`
- **GPU:** `Tesla T4` | **PyTorch:** `2.14.1+cu130` | **CUDA:** `True`
- **Status:** `running` | **Elapsed:** `5.2 / 300 min` | **Stop Reason:** `long_plateau_85_trials`

## Track 3A — Full-Sector (`S1-S85`) Deep Verification & TTVs

| TIC | Period (d) | Sectors / Baseline (d) | Transits | Depth (ppm) | SNR | FPP | NFPP | P(tgt) | TTV RMS (min) | Discovery Status |
| ---: | ---: | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| 459928783 | 11.0670 | 924 d | 8 | 1086 | 9.2 | 0.1630 | 0.0002 | 0.881 | 27.8 | `NEW_UNLISTED_CANDIDATE` |
| 138588540 | 47.8040 | 1684 d | 4 | 399 | 8.6 | 0.1998 | 0.0000 | 0.740 | 38.9 | `NEW_UNLISTED_CANDIDATE` |
| 167905035 | 22.5110 | 2555 d | 5 | 417 | 10.4 | 0.2827 | 0.0000 | 1.000 | 16.1 | `NEW_UNLISTED_CANDIDATE` |
| 63898957 | 10.2140 | 2905 d | 6 | 379 | 7.9 | 0.0341 | 0.0000 | 1.000 | 68.9 | `KNOWN_CONFIRMED_PLANET` |
| 192415680 | 91.1720 | 1845 d | 3 | 2228 | 26.3 | 0.0480 | 0.0000 | 1.000 | 9.7 | `KNOWN_CTOI` |

## Track 3A Extended — Deep Multi-Sector (`S1-S85`) ExoMiner++ UNK Discovery Sweep

- **Screened:** `340` / `340` | **Stage-1 LC Passes:** `5` | **Full-Sector Verified `PASS_CANDIDATE`:** **`4`** | **No-Discovery Streak:** `113` | **Stop Reason:** `pool_exhausted`

| TIC | Score | Period (d) | Baseline (d) | Transits | Depth (ppm) | SNR | FPP | P(tgt) | TTV RMS (min) | Discovery Status |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| 341630071 | 0.930 | 183.4350 | 949 | 3 | 6108 | 34.4 | 0.0619 | 1.000 | 3.1 | `NEW_UNLISTED_CANDIDATE` |
| 292547242 | 0.986 | 7.1360 | 28 | 4 | 9097 | 9.9 | 0.1323 | 1.000 | 5.6 | `NEW_UNLISTED_CANDIDATE` |
| 191446688 | 0.796 | 21.8760 | 762 | 3 | 792 | 8.8 | 0.2187 | 0.535 | 16.5 | `NEW_UNLISTED_CANDIDATE` |
| 306996324 | 0.909 | 21.2410 | 2554 | 8 | 589 | 9.8 | 0.3115 | 0.475 | 41.3 | `NEW_UNLISTED_CANDIDATE` |

## Track 3B — ExoFOP Period-Alias / Duotransit GPU BLS Sweep

- **Screened:** `28` | **Solved Aliases Passing v2 (`FPP <= 0.35`):** `2`

| TIC | TOI | ExoFOP P (d) | Solved P (d) | Ratio | Depth (ppm) | SNR | FPP | P(tgt) | ExoFOP Comment |
| ---: | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| 334632624 | TOI-4361.01 | 741.42 | **26.4794** | 28.00x | 493 | 11.5 | 0.0791 | 0.975 | possible L1 planet; two transits; actual period is likely shorter than 741.426 d |
| 167905035 | TOI-4191.01 | 742.86 | **22.5108** | 33.00x | 413 | 9.9 | 0.0997 | 1.000 | actual period is likely shorter |

## Track 2 — 3D Spatio-Temporal TPF De-Blending vs Static PRF

- **Real ExoFOP TPF Holdout:** `N=31` | **Configs Tested:** `46` | **Best Mode:** `static_gaussian_prf`

| Mode | Mean CP P(tgt) | Mean NEB P(tgt) | Crowded CP Rec | TOI-125/700 Rec | ROC-AUC | Brier | NEB FPR |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `static_gaussian_prf` | 0.6758 | 0.2693 | 57.1% | 100.0% | 0.7188 | 0.2442 | 50.0% |
| `static_empirical_psf` | 0.6689 | 0.2674 | 64.3% | 100.0% | 0.7438 | 0.2475 | 50.0% |
| `3d_spatiotemporal_gaussian` | 0.6991 | 0.5033 | 57.1% | 100.0% | 0.6708 | 0.3138 | 50.0% |
| `3d_spatiotemporal_empirical` | 0.6935 | 0.5162 | 64.3% | 100.0% | 0.6792 | 0.2924 | 50.0% |
| `3d_cfg_gau_l1e-02_s0.25_hub` | 0.7069 | 0.4719 | 64.3% | 100.0% | 0.7083 | 0.2694 | 50.0% |
| `3d_cfg_emp_l1e-06_s0.00_hub` | 0.6785 | 0.5093 | 64.3% | 100.0% | 0.6917 | 0.2700 | 50.0% |
| `3d_cfg_emp_l1e-04_s0.00_hub` | 0.6785 | 0.5093 | 64.3% | 100.0% | 0.6917 | 0.2700 | 50.0% |
| `3d_cfg_emp_l1e-02_s0.00_hub` | 0.6785 | 0.5093 | 64.3% | 100.0% | 0.6917 | 0.2700 | 50.0% |
| `3d_cfg_gau_l1e-06_s0.25_hub` | 0.6987 | 0.4552 | 64.3% | 100.0% | 0.7000 | 0.2723 | 50.0% |
| `3d_cfg_gau_l1e-04_s0.25_hub` | 0.6991 | 0.4553 | 64.3% | 100.0% | 0.7000 | 0.2724 | 50.0% |

## Track 4 — Fading/Dipping WD GPU Asymmetric-Debris BLS + Gaia Varindex

- **Real Holdout:** `7` published dipping/fading WDs, `1` CV/pulsator contaminants, `10` standard WDs
- **Configs Evaluated:** `180` | **Best Config:** `bls=5.5|asym=4.5|vi=0.0|fade=0.04`
- **Best Live Recall:** **`71.4%`** (was `42.9%`) | **Precision:** `100.0%` | **F1:** `0.8333` | **Std-WD FPR:** `0.0%` | **CV/Contam FPR:** `0.0%`

## Track 1 — Real-Data Multimodal Physics+Neural Hybrid Vetter Autoresearch

- **Real Labeled Zenodo+ExoFOP TCEs Cached:** `220` | **Frozen Blind ExoFOP Holdout:** `32`
- **Trials Completed:** `280` | **No-Improve Streak:** `85/85` | **Analytic Baseline Brier / AUC:** `0.2037` / `0.9102`
- **Best Single Trial (`#232`):** `attn1d/film/smooth_bce` | **Blind Hybrid Brier:** **`0.0791`** | **Blind Neural Brier:** `0.0832` | **Hybrid ROC-AUC:** **`0.9062`** | **Hybrid ECE:** `0.1526` | **CP TPR:** `100.0%` | **Phot+Gaia FPR:** `7.1%`
- **Top-5 Diverse Ensemble (Blind Holdout):** **Brier:** **`0.0924`** | **ROC-AUC:** **`0.9023`** | **ECE:** `0.1400`

