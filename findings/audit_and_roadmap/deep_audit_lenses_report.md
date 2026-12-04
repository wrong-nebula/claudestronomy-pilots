# Claudestronomy Deep-Audit-Lenses Report (Pre-Wave-2 Hardening & Discovery Audit)

**Framework Applied:** Full 41-item (40 unique lenses) `wrong-nebula/deep-audit-lenses` 4-phase verification-first audit workflow (Phase 1 Repo Survey & Honest Applicability Triage → Phase 2 Evidence-Backed Execution → Phase 3 Independent `HEAD` Verification & False-Positive Pruning → Phase 4 Structured Scorecard, Deduplicated Catalog, and One-by-One Verified Breakdown), extended with astrophysical selection-effect diagnostics, ranked Wave-2 pre-launch upgrades, and lens-inspired discovery methods.

**Scope Audited (`HEAD`):**
- **Pilot 1 (`exominer_vetting/`)**: `physics_transit.py`, `prf_localize.py`, `bayesian_fpp.py`, `gaia_binarity.py`, `vetting.py`, `discovery_gate.py`, `fetch.py`, `s3_fetch.py`, `gpu_vetting.py`, `benchmark.py`, `config.py`, `tests/`.
- **Pilot 2 (`fading_wd/`)**: `detect.py`, `flux_model.py`, `gpu_surrogates.py`, `fetch.py`, `astrometry.py`, `external_check.py`, `config.py`, `tests/`.
- **Wave-1 Autoresearch**: `run_overnight_autoresearch_colab.py`, `autoresearch/cache_benchmarks.py`, `autoresearch/metrics_utils.py`, `autoresearch/test_autoresearch.py`, Wave-1 live summary (`OVERNIGHT_SUMMARY_FINAL.md`), and local forensic dossiers (`forensic_discovery_dossiers.md`).

---

## 1. Executive Scorecard

### 1.1 Lens Triage & Defect Summary by Category

*(Unique canonical defects are counted once per category where that category surfaced them; the Deduplicated Catalog below merges all cross-lens overlaps into **16 canonical defects**: **5 Critical, 7 High, 4 Medium**.)*

| Category | Total Lenses | Applicable / Partial | N/A | Verified Sound | Critical | High | Medium |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Quoted list** | 12 | 10 | 2 | 1 | 4 | 3 | 2 |
| **Formal methods** | 5 | 5 | 0 | 0 | 4 | 6 | 1 |
| **Automata** | 5 | 3 | 2 | 0 | 1 | 1 | 2 |
| **Compilers** | 5 | 5 | 0 | 1 | 1 | 4 | 3 |
| **Language theory** | 5 | 5 | 0 | 0 | 3 | 3 | 2 |
| **Abstract interpretation** | 4 | 4 | 0 | 1 | 1 | 4 | 2 |
| **Concurrency** | 5 | 3 | 2 | 0 | 2 | 0 | 1 |
| **Total (41 items / 40 unique)** | **41** | **35** | **6** | **3** | **5 unique** | **7 unique** | **4 unique** |

*(6 lenses honestly marked `N/A`: `Hitstop`, `Optimistic UI`, `Parity games`, `Modal mu-calculus`, `Hazard pointers`, `Quorum intersection`. `Linearizability` is evaluated under both Quoted list #11 and Concurrency #37 and deduplicated into `AUD-05`.)*

### 1.2 Five Brutally Honest Systemic Takeaways

1. **Wave-1 headline metrics suffer from adaptive holdout peeking, severe small-sample noise, and calibration-vs-discrimination conflation.**
   - In **Track 1**, the Analytic Baseline already achieved **`ROC-AUC = 0.9102`** on the `N=32` blind ExoFOP holdout; Trial `#232` (`Brier = 0.0791`) and the Top-5 OOF Ensemble (`Brier = 0.0924`) both achieved **LOWER** ROC-AUC (`0.9062` and `0.9023`). Almost the entire `0.2037 → 0.0924` Brier drop comes from recalibrating double-counted, overconfident analytic log-odds in `bayesian_fpp.py`, NOT superior feature discrimination. Worse, Trial `#232` was picked by `min(hybrid_brier)` directly on the `N=32` holdout across 280 trials (and holdout Brier reset `plateau_streak`), AND `best_multimodal_vetter.pt` saved only Fold #5 (`last_model`) rather than the 5-fold ensemble that produced `0.0791`.
   - In **Track 4**, sweeping 180 threshold configs directly on `N=7` positive WDs, **`1` CV contaminant** (`0/1` = 95% CI `[0.0%, 97.5%]`), and `10` standard WDs with zero CV selected `fade=0.04, vi=0.0, bls=5.5` — an overfit config that silently bypassed Pilot 2's Lomb-Scargle periodic veto (`detect.py:1040`) and ran a `1,500`-period BLS grid that is **$>100\times$ too coarse** to fold short-period dippers like `WD 1145+017` coherently over 6 years.

2. **Multiple critical vetting gates fail OPEN silently under real-sky archive failures or low SNR.**
   - `discovery_gate.py` returns `NEW_UNLISTED_CANDIDATE` when NASA Exoplanet Archive TAP returns HTTP 403 (`ps_rows == []`) AND misses high-order harmonics (`TOI-2147 b 7x`) and cross-planet beats (`TOI-776 b+c`) because `_periods_compatible` only tests `{0.5, 1, 2, 1/3, 3}`.
   - Both `exominer_vetting/fetch.py` (NSS/SIMBAD) and `fading_wd/fetch.py` (ZTF/NEOWISE/Gaia) permanently write empty/negative results to disk/SQLite cache when a network request raises an exception — poisoning all future resumes.
   - `vetting.py` passes candidates with `NOT_RUN` Gaia/TPF checks, `physics_transit.py` clamps Winn stellar density back into the planet band whenever `d_chi2 < 16` (`4σ`, making the density check vacuous below `SNR ~ 20`), and `fading_wd`'s ZTF systematics veto is **100% dead code on live SNAD ZTF v3 data** because SNAD sets `seeing=airmass=magzp=NaN`.

3. **Track 2's 3D TPF de-blending failed for clean, fixable mathematical reasons — not because multi-frame TPF information is useless.**
   - `run_3d_tpf_deblending_single` used unweighted OLS (`A^T A`) instead of inverse-variance weighted GLS (`A^T W A`), omitted per-transit local OOT baseline subtraction and sky border subtraction, **double-counted** the exact same pixel-time frames via `-0.5*chi2_sp + snr_weight*snr_k`, truncated to 10 stars, and dropped the `UNLISTED_BACKGROUND` hypothesis.

4. **Long-period SPOC candidates (`Track 3A` & `Track 3B`) are severely under-vetted spatially and temporally.**
   - `fetch_tess_lightcurve_and_tpf(..., max_sectors=25)` downloads up to 25 sectors of light curves but **ONLY `tpf_search[0]` (a single sector's TPF!)**, throwing away multi-sector/multi-roll pixel localization, and ignores TESS **FFI (`TESS-SPOC` / `QLP` / `TESScut`)** sectors where `S40–S89` transits live.
   - Track 3B's `gpu_bls_period_alias_search` lacks local detrending (despite its comment!), locks `epoch_btjd`, counts `n_in >= 12` 10-min bins (satisfied by a single 2.5-hr transit!), and performs zero **missing-transit null-phase** or **$T_{14}(P, \rho_\star)$** consistency checks.

5. **Concurrency & provenance gaps in the multi-threaded fetchers risk silent corruption at Wave-2 scale.**
   - `exominer_vetting/fetch.py` shares an unsynchronized global `requests.Session` and unlocked `RateLimiter` across 4-worker `ThreadPoolExecutor` pools with non-atomic cache writes; `fading_wd/fetch.py` executes `PRAGMA journal_mode=WAL` on every new SQLite connection across 6 threads.

---

## 2. Deduplicated Bug & Soundness Catalog

---

### `AUD-01`: Track 1 Holdout Peeking / Winner's Curse (280 Trials on `N=32`), Single-Fold Checkpoint Mismatch & Missing Calibration Ablation
- **Severity:** `Critical`
- **Lenses Triggered:** `Game semantics`, `Rely-guarantee reasoning`, `Translation validation`, `Impact frame`, `Information scent`
- **Location:** `run_overnight_autoresearch_colab.py:1697, 1733-1736, 1759-1763, 1801-1811`
- **Root Cause:**
  1. Despite the comment `# zero holdout peeking for selection!`, lines `1733-1736` reset `plateau_streak = 0` whenever **holdout** `h_brier` improves, and lines `1759-1760` choose the headline `best_rec` (`Trial #232`, `Brier = 0.0791`) by minimizing `rec["hybrid_brier"]` directly over the `N=32` frozen holdout across 280 trials. On `N=32`, the standard error of Brier $\approx 0.09$ is $\pm 0.035\text{--}0.045$; taking $\min_{1..280}$ induces a classic winner's-curse downward bias ($\sim 0.015\text{--}0.025$), directly confirmed by the strictly OOF-selected Top-5 Ensemble scoring `0.0924` (higher than `0.0791`).
  2. Line `1697` evaluates the **5-fold ensemble average** `ho_logits = np.mean(ho_logits_folds, axis=0)`, whereas line `1762` saves ONLY `last_model.state_dict()` (Fold #5 alone, trained on 80% of data) into `best_multimodal_vetter.pt` — breaking exact reproducibility on inference.
  3. Analytic Baseline ROC-AUC is **`0.9102`**, strictly **higher** than both Trial `#232` (`0.9062`) and Top-5 Ensemble (`0.9023`). No ablation was run for **1-parameter Temperature-Scaled Analytic FPP** alone, leaving unproven whether the neural branches improve ranking over pure physics+Gaia at `N_train=220`.
- **Counterexample / Reproducer:** Load `best_multimodal_vetter.pt` and run on `exofop_holdout_v1`: single-fold Fold #5 weights will NOT reproduce `0.0791`. Fit a 1-parameter scalar temperature $T$ to `an_logit_tr` on the 220 training TCEs and evaluate on `N=32`: it preserves `ROC-AUC = 0.9102` while collapsing `Brier` from `0.2037` to `~0.10–0.12` with zero neural parameters.
- **Minimal Fix:**
  - Remove `h_brier` from `plateau_streak` (`1733-1735`) and select `best_rec` strictly by `train_oof_brier` (never touch `y_ho` inside the search loop; evaluate holdout **once** at the end of Wave 2 on an expanded `N >= 150` holdout).
  - Save all 5 fold state dicts (or refit full-data bagged ensemble with fixed hyperparameters) into `best_multimodal_vetter.pt`.
  - Add mandatory baselines: (a) Temperature-Scaled Analytic FPP, (b) Tabular-only GBDT/MLP (16 physics features), (c) Multimodal (LC+TPF+Tab) — with paired bootstrap 95% CIs on `ΔBrier` and `ΔAUC`.

---

### `AUD-02`: Discovery Gate Silent Fail-Open on NASA TAP 403 & Blindness to High-Order Harmonics / Cross-Planet Beats
- **Severity:** `Critical`
- **Lenses Triggered:** `Graceful degradation`, `Rely-guarantee reasoning`, `Coyote time`, `CEGAR`, `Information scent`, `FLP impossibility`
- **Location:** `exominer_vetting/exominer_vetting/discovery_gate.py:69-83, 194-226, 491-498`; `run_overnight_autoresearch_colab.py:514-518, 610`
- **Root Cause:**
  1. When NASA Exoplanet Archive TAP returns HTTP 403 (a known issue from Colab cloud IPs) or times out, `_fetch_pscomppars_rows` catches the exception (`lines 201-202, 225-226`) and returns `[]` with no `fetch_failed` status. `verify_discovery_status` (`lines 491-498`) falls through to `STATUS_NEW_CANDIDATE` (`NEW_UNLISTED_CANDIDATE`), and `run_overnight_autoresearch_colab.py:515-518` never inspects `dres["sources_loaded"]["nasa_pscomppars_rows"]`. Any confirmed planet absent from ExoFOP TOI/CTOI (e.g., K2/WASP/HAT/KELT/RV planets) is falsely crowned novel.
  2. `_periods_compatible` (`line 79`) checks ONLY `mult in (1.0, 0.5, 2.0, 1/3, 3.0)`. Thus `TOI-2147 b` detected at a **`7x` harmonic** and `TOI-776 b+c` detected at a **cross-planet beat alias** both return `False` and receive `status = NEW_UNLISTED_CANDIDATE`, even when `same_star_other_period` is non-empty!
- **Counterexample / Reproducer:** (a) Block `exoplanetarchive.ipac.caltech.edu` with HTTP 403 and run `verify_discovery_status` on any non-TOI confirmed planet -> returns `NEW_UNLISTED_CANDIDATE` with `nasa_pscomppars_rows: 0`. (b) Pass `TOI-2147 b` at $7 P_{\text{true}}$ -> `_periods_compatible` returns `False` -> classified `NEW_UNLISTED_CANDIDATE` while hiding the match inside `same_star_other_period`.
- **Minimal Fix:**
  - Fail-closed: if `live=True` and any required catalog (`pscomppars`, `toi`, `ctoi`) failed HTTP fetch (zero rows loaded without valid local fallback), return `STATUS_UNVERIFIED_CATALOG_OUTAGE` instead of `NEW_UNLISTED_CANDIDATE`. Ship/refresh a full local mirror of `pscomppars` (or fallback via NASA CSV download / VizieR `J/ApJS/...` / local snapshot synced before Colab run).
  - Expand `_periods_compatible` to check integer ratios $k \in \{1..20\}$ and $1/k$, AND check **transit-epoch overlap** against all known planets on the same TIC (`|fold_phase(t_0, P_known, t_{0,\text{known}})| < T_{14}` -> catches cross-planet beats like `TOI-776 b+c` immediately!). Introduce explicit status `KNOWN_STAR_OTHER_PERIOD_NEEDS_BEAT_CHECK` whenever `same_star_other_period` is non-empty.

---

### `AUD-03`: Permanent Negative Cache Poisoning on Transient Network / TAP Outages
- **Severity:** `Critical`
- **Lenses Triggered:** `Graceful degradation`, `Algebraic effects`, `Coinductive reasoning`
- **Location:** `exominer_vetting/exominer_vetting/fetch.py:813-833, 861-878`; `fading_wd/fading_wd/fetch.py:1399-1401, 1495-1497, 1584-1586, 1607-1609`
- **Root Cause:**
  1. In `fetch_gaia_nss_two_body` (`fetch.py:813-833`), if BOTH IRSA and ESA TAP raise exceptions (`lines 829-830`), the loop finishes with `out = {"match": False, ...}` and **unconditionally executes `cache_path.write_text(json.dumps(out))`** at line `832`!
  2. Identically, `fetch_simbad_crossmatch` (`fetch.py:861-878`) swallows exceptions (`874-875`) and **unconditionally writes `{"is_eb": False}`** to `simbad/tic_<id>.json` (`877`).
  3. Identically, `fading_wd/fetch.py` writes `status=0, raw_text=""` into SQLite `raw_archive_cache` on ZTF (`1401`), ZTF field-ref (`1497`), NEOWISE (`1586`), and Gaia neighbors (`1609`) failures! On every subsequent resumed run, `store.get_raw(cache_key)` hits the poisoned empty row and never retries.
- **Counterexample / Reproducer:** Simulate a 5-second IRSA/SIMBAD 503 during a run on a known Gaia NSS binary or SIMBAD `EB*`: `nss_<sid>.json` caches `{"match": false}` and `simbad/tic_<id>.json` caches `{"is_eb": false}`. Every future run permanently treats that eclipsing binary as a clean single star.
- **Minimal Fix:** Track `fetch_succeeded: bool`; ONLY write to disk/SQLite cache when the upstream endpoint returned HTTP 200 with a parseable payload (never cache `status == 0` or exhausted-retry failures). Add a cache-hygiene pre-flight scrubber to purge any existing `status_code == 0` rows in SQLite and empty/failed JSON caches before Wave 2.

---

### `AUD-04`: Track 4 In-Sample Holdout Overfitting (180 Configs on `N=18`), Lazy Lomb-Scargle Veto Bypass & $37\times$ Undersampled Debris BLS
- **Severity:** `Critical`
- **Lenses Triggered:** `Vacuously true`, `Rely-guarantee reasoning`, `Game semantics`, `Galois connections`, `Octagon domains`, `Stuttering simulation`, `CEGAR`
- **Location:** `run_overnight_autoresearch_colab.py:1044, 1063, 1089, 1110-1153`; `fading_wd/fading_wd/detect.py:1040-1053`; `autoresearch/cache_benchmarks.py:1170-1212`
- **Root Cause:** Four compounding defects make the Track 4 headline (`71.4% recall at 0.0% Std-WD & CV FPR`) statistically invalid for deployment:
  1. **Direct holdout optimization with vacuous denominator:** 180 grid configs are evaluated directly on `N=7` positives, **`1` CV contaminant** (because 2 of 3 CVs—`SS Cyg` and `G 29-38`—and 5 of 15 standard WDs were silently dropped in `cache_benchmarks.py:1175, 1202`!), and `10` standard WDs with zero cross-validation. `0/1` CV FPR has a 95% Clopper-Pearson CI of `[0.0%, 97.5%]`, and `0/10` Std-WD FPR has a 95% CI of `[0.0%, 30.8%]` *before* correcting for searching 180 configs! The winning config (`fade=0.04, asym=4.5, bls=5.5, vi=0.0`) turned Gaia Varindex off and slashed the optical fade floor from `20%` to `4%`.
  2. **Broken Rely-Guarantee on Periodic Veto (`detect.py:1040`):** `evaluate_target(b, cfg)` runs with default `cfg.min_fade_flux_frac = 0.20` and **skips Lomb-Scargle** (`det.ls_ran = False`, `det.veto_periodic = False`) whenever `optical_threshold_met` is False. Track 4 then lowers the threshold to `fade_th = 0.04` or triggers via `trig_bls` while relying on `det.veto_periodic` (`line 1121`)! Every periodic EB/CV/ZZ Ceti with `4%–19%` amplitude passes Track 4 with **zero periodic veto**.
  3. **$37\times$ Phase-Smearing Undersampled BLS Grid (`line 1044`):** `periods = np.geomspace(0.08, 15.0, 1500)` over a `~2,000 d` ZTF baseline has spacing $\Delta P \approx 0.00065\text{ d}$ at $P = 0.1875\text{ d}$ (`WD 1145+017`), whereas coherent 24-bin folding requires $\delta P \le P^2 / (24 T) \approx 7.3 \times 10^{-7}\text{ d}$ — **$>100\times$ finer** (`~37` full orbits of phase smear across 6 years!). Moreover, the grid never masks 1-sidereal-day aliases (`1.00, 0.50, 0.333 d`), and `cnt >= 4` (`line 1063`) does not enforce distinct nights (4 epochs on 1 cloudy night pass!).
- **Counterexample / Reproducer:** Inject a `12%`-amplitude sinusoidal WD+dM eclipsing binary (`P = 0.42 d`) into Track 4: `evaluate_target` sees `fade_frac = 0.12 < 0.20` → skips Lomb-Scargle → `det.veto_periodic = False` → Track 4 triggers on `fade_th = 0.04` / `bls_z` → **unvetoed false positive**! Run `gpu_asymmetric_debris_bls` on a synthetic `WD 1145+017` (`P = 0.187500 d`, `T = 2000 d`, 1-bin transit): the nearest grid point misses true phase coherence by $>10$ cycles.
- **Minimal Fix:**
  - Expand the real-sky WD benchmark to `>= 15` published dipping/fading WDs (Guidry+2021, Vanderbosch+2020/2021, Farihi+2022, Wang+2019, Manser+2019, Swan+2024), `>= 25` real CVs/AM CVns/ZZ Cetis/WD+dMs, and `>= 100` random field WDs (using `stratified_kfold_indices` / nested CV, never tuning on holdout!). Log why any target fails fetch instead of silently dropping it.
  - Always run `check_periodic_veto` whenever ANY lowered/BLS trigger fires (never rely on a stricter upstream gate's `ls_ran`).
  - Replace 6-year 1,500-point BLS with **Sliding-Window Coherent GPU Folding** (`W = 60–90 d` matching real debris-cloud orbital shear timescale, exact Nyquist step $\Delta f = 1/(24\,W)$, explicit sidereal-day alias masking, and `n_distinct_nights >= 3` inside the dipped phase bin).

---

### `AUD-05`: Non-Thread-Safe Global `requests.Session`, Unlocked `RateLimiter`, Non-Atomic Cache Writes & Concurrent SQLite WAL Contention
- **Severity:** `Critical`
- **Lenses Triggered:** `Linearizability` (Quoted list #11 & Concurrency #37), `Rely-guarantee reasoning`, `DPOR`
- **Location:** `exominer_vetting/exominer_vetting/fetch.py:68-107, 328, 832, 877, 1028, 1211, 1268`; `exominer_vetting/exominer_vetting/s3_fetch.py:296, 440`; `fading_wd/fading_wd/fetch.py:418-420`
- **Root Cause:**
  1. `exominer_vetting/fetch.py:83-85` uses one module-global `_SESSION = requests.Session()` (not thread-safe in `requests`) and an unlocked `_RATE_LIMITER` mutated concurrently by `ThreadPoolExecutor(max_workers=4)` in `run_overnight_autoresearch_colab.py:577, 1396` and `cache_benchmarks.py:834, 843`. Threads race on `_last_ts`, burst past rate limits, and risk `urllib3`/cookie-jar state corruption.
  2. Cache writers in `fetch.py` (`328, 832, 877, 1028, 1211, 1268`) and `s3_fetch.py` (`296, 440`) write directly to target paths (`write_text` / `np.savez_compressed`) without temp-file + `os.replace`, risking torn JSON/NPZ files under concurrent threads or Colab disconnect.
  3. `fading_wd/fetch.py:418-420` executes `PRAGMA journal_mode=WAL;` inside `_connect()` on EVERY query across 6 concurrent threads (`cache_benchmarks.py:1190`), which can raise `sqlite3.OperationalError: database is locked` during schema/WAL mode negotiation.
- **Counterexample / Reproducer:** Spawn 6 threads hitting `CheckpointStore.put_raw` simultaneously on a fresh SQLite DB on Google Drive FUSE mount, or 4 threads calling `_http_get_with_retry` simultaneously: rate-limiter timestamps collide (`t_i - t_{i-1} < 0.01s < 0.20s`), and Drive FUSE WAL contention silently triggers `except Exception: return None` in `cache_benchmarks.py:1175`.
- **Minimal Fix:**
  - Use `threading.local()` for per-thread `requests.Session` instances and guard `RateLimiter.wait()` with a `threading.Lock()` (advancing `_last_ts` inside the lock, sleeping outside if needed).
  - Route all JSON/NPZ disk caches through an atomic `tmp` + `os.replace()` helper (note `np.savez_compressed` appends `.npz` if suffix isn't `.npz`, so write to `<name>.tmp.npz` and `os.replace`).
  - Set `PRAGMA journal_mode=WAL; PRAGMA busy_timeout=30000;` ONCE in `_init_db()` (not in `_connect()`), and serialize SQLite writes through a `threading.Lock` (or write to local SSD `/tmp` and sync to Drive).

---

### `AUD-06`: Double-Counting & Unnormalized Discontinuous Penalties in `bayesian_fpp.py` (Root Cause of `0.2037` Analytic Brier)
- **Severity:** `High`
- **Lenses Triggered:** `Logical relations`, `Abstract interpretation (Octagon domains)`, `Myhill-Nerode equivalence`
- **Location:** `exominer_vetting/exominer_vetting/bayesian_fpp.py:151-178, 225-245, 285, 294-297, 302-304`
- **Root Cause:**
  1. **Gaia binarity double-counted:** `bin_boost` (up to `60x`, `+4.09` nats) boosts `STP`/`SEB` priors (`172-173`), and then the exact same Gaia signals (`nss_match`, `simbad_eb`, `ruwe`, `rv_ratio`, `ipd_mp`, `aen_sig`) subtract up to `-30` nats from `TP` and add `+10` nats to `EB`/`STP`/`SEB` (`225-245`). Meanwhile `BTP`/`BEB`/`NTP`/`NEB` (`294-297`) omit `ll_gaia_*`, inadvertently transferring probability mass from `TP` to background hypotheses whenever the *target* star has elevated RUWE/RV jitter.
  2. **PRF spatial odds double-counted & discontinuous:** Line `285` uses unnormalized `p_target_prf + p_unlisted_prf * 50.0` (which can exceed `1.0`), and lines `302-304` add a discontinuous step `+4.5` (`90x` odds jump!) to `NEB` when `p_max_neighbor > 0.50`.
  3. **Period-independent priors:** `f_eb_occ = 0.006` and `f_planet_occ` ignore period scaling ($P \in [0.5, 200]\text{ d}$).
  - Together, these push analytic FPP posteriors toward extreme `0` / `1`, ruining Brier (`0.2037`) despite strong ranking (`AUC = 0.9102`).
- **Counterexample / Reproducer:** A crowded CP with `p_max_neighbor = 0.51, p_target = 0.49` gets an extra `+4.5` nat penalty on `NEB` compared to `p_max_neighbor = 0.49`, swinging `FPP` by `> 0.70` across a `0.02` pixel-noise fluctuation.
- **Minimal Fix:** Remove the duplicate `bin_boost` multiplier on priors OR replace the ad-hoc `ll_gaia_*` sums with a single calibrated log-likelihood ratio per Gaia observable; remove the `p_max_neighbor > 0.50` `+4.5` step cliff and the `* 50.0` multiplier; introduce period-dependent planet/EB occurrence priors and fit a 1-parameter temperature scale on OOF training TCEs.

---

### `AUD-07`: Mathematical Root Cause of Track 2 3D TPF De-Blending NEB Leakage (`0.47` vs `0.27`)
- **Severity:** `High`
- **Lenses Triggered:** `Logical relations`, `Equality saturation`, `Translation validation`, `Galois connections`
- **Location:** `run_overnight_autoresearch_colab.py:838-916`
- **Root Cause:** Four exact bugs explain why all 46 3D TPF configs leaked NEB flux (`Mean NEB P(tgt) = 0.455–0.516` vs static PSF `0.267`):
  1. **Unweighted OLS normal equations (`874-876`):** `A.T @ A` weights bright target-core pixels (huge Poisson variance) identically to faint neighbor pixels instead of weighted GLS `(A.T @ W @ A + λI)^{-1} A.T @ W`.
  2. **No per-transit local OOT subtraction or border sky removal (`838-845, 879-880`):** Global `oot_img - diff_img` leaves slow TESS scattered-light ramps unremoved, which project onto the target PSF.
  3. **Double-counting the same frames (`910`):** `ll = -0.5 * chi2_sp + snr_weight * min(snr_k, 12.0)` adds a time-series SNR bonus from `F_ts[:, k]` onto the static spatial `-0.5 * chi2_sp` of the exact same data. When target and NEB overlap (`sep < 2 px`), regularized `pinv` bleeds NEB dip flux into `F_ts[:, target]`, awarding the target up to `+12 * snr_weight` nats.
  4. **Missing Laplace amplitude marginalization, wrong 2-star dilution denominator (`908`: `rel_f / (1 + rel_f)` instead of `total_rel_flux`), truncation at `stars[:10]` (`850`), and omitted `UNLISTED_BACKGROUND` hypothesis.**
- **Counterexample / Reproducer:** Any NEB at `1.2 px` (`25"`) from a bright target in a sector with scattered-light drift: global median diff-image + unweighted `pinv` produces `snr_target > 4` and shifts `P(target)` from `~0.15` (static PRF) to `~0.55` (3D OLS).
- **Minimal Fix:** Do NOT waste Wave-2 GPU time tuning broken single-sector 3D OLS. Replace Track 2 with **Multi-Sector Sky-Frame Joint Difference-Image PSF Tomography** (using per-transit local OOT, inverse-variance pixel weighting, Laplace marginalization, `UNLISTED_BACKGROUND`, and stacking across rotated TESS sectors via `wcs_cd` — see Section 5.1).

---

### `AUD-08`: Single-Sector TPF Bottleneck (`tpf_search[0]`) & Fail-Open `NOT_RUN` Vetting on Long-Period Candidates
- **Severity:** `High`
- **Lenses Triggered:** `Rely-guarantee reasoning`, `Graceful degradation`, `CEGAR`, `Stuttering simulation`
- **Location:** `exominer_vetting/exominer_vetting/fetch.py:1182-1286`; `exominer_vetting/exominer_vetting/vetting.py:631, 685, 851`; `run_overnight_autoresearch_colab.py:300, 471, 783`
- **Root Cause:**
  1. `fetch_tess_lightcurve_and_tpf(..., download_tpf=True, max_sectors=25)` downloads up to 25 sectors of light curves, **but line `1235` downloads ONLY `tpf_search[0]` (one single sector!)** and downsamples `stride = max(1, len(t_arr) // 5000)` (`line 1239`). For long-period candidates (`P = 21–183 d`), `tpf_search[0]` frequently contains **0 or 1 transit** (leaving `TIC 191446688` at `P(tgt)=0.535`, `TIC 306996324` at `0.475`, `TIC 138588540` at `0.740`).
  2. In `vetting.py:631, 685, 851`, if TPF has 0 in-transit frames (`prf["tested"] = False`) or Gaia fetch returns `None` (`gaia_eval["tested"] = False`), both checks record `NOT_RUN` and **never add to `fail_reasons`** — so `disposition = "PASS_CANDIDATE"` can be issued with **zero pixel localization and zero Gaia vetting**!
  3. All queries hardcode `author="SPOC", exptime=120` (`fetch.py:1182, 1233`), missing newer Cycle 4–7 (`S40–S89`) **FFI (`TESS-SPOC` / `QLP` / `TESScut`)** sectors where our best candidates (`TIC 191446688`, `TIC 292547242`) have additional transits.
- **Counterexample / Reproducer:** A candidate with `P = 48 d` observed in `S14, S20, S41, S54` whose transits fall in `S20, S41, S54` (not `S14`): `tpf_search[0]` fetches `S14`, `build_difference_image_and_variance` returns `None`, `prf["tested"] = False`, `bayesian_fpp.py:137` assigns default `p_target_prf = 0.985`, and the candidate passes without ever examining a single pixel during transit!
- **Minimal Fix:**
  - Filter TPF sectors to ONLY those sectors containing predicted transit windows $t_0 + k P$, fetch up to `max_tpf_sectors = 6` **transit-bearing** TPFs (preferring distinct camera roll angles!), and avoid striding across in-transit cadences (keep full 2-min cadence inside `|dt| <= 3 * T14`).
  - Enforce a hard gate in `vetting.py`: `PASS_CANDIDATE` requires `gaia_eval["tested"] is True` AND `prf["tested"] is True` (else emit `INCOMPLETE_NEEDS_DATA`, never `PASS_CANDIDATE`).
  - Add FFI light curve (`TESS-SPOC` / `QLP`) + `TESScut` fallback for all Track 3A/3B survivors.

---

### `AUD-09`: Winn Stellar-Density Test Rendered Vacuous at `SNR < 20` (`d_chi2 < 16`) + `a_min_win` Clamping Bug at Long Periods
- **Severity:** `High`
- **Lenses Triggered:** `Vacuously true`, `Widening operators`, `Octagon domains`, `CEGAR`
- **Location:** `exominer_vetting/exominer_vetting/physics_transit.py:1215-1217, 1259-1266, 1283-1325`
- **Root Cause:**
  1. **Vacuous Winn density gate at low/moderate SNR (`1283-1325`):** When `d_chi2 = 2*(ll_transit - ll_cat) < 16.0` (a `4σ` threshold), lines `1319-1324` **overwrite** `a_rs_fit` with `a_band` constrained within `±max(0.50, 2*log10_rho_cat_err)` dex of `rho_cat`. Because `vetting.py` rejects density mismatches only outside `±1.25 dex` (`config.py:89-90`), ANY candidate whose light curve lacks the SNR (`SNR < ~20`) to reject the catalog band at `> 4σ` against the `(a/R*, b)` degeneracy gets silently snapped back inside `±0.50–0.70 dex`, making `FAIL_STELLAR_DENSITY_MISMATCH` unreachable!
  2. **Mismatched `log_a_err` (`1259-1266`):** `log_a_err` is computed from the unconstrained `best_res.jac` *before* lines `1319-1324` overwrite `a_rs_fit` with `best_xb`.
  3. **Relational bound saturation (`1215`):** `a_min_win = np.clip(p / (pi * 1.45 * half_win), 1.35, 6.0)` caps `a_min_win` at `6.0`! For long-period candidates (`P = 91 d`, `half_win = 0.5 d`), the physical bound `T14 <= 1.45 * half_win` requires `a_min_win = 39.95`, not `6.0`. Capping at `6.0` allows unphysical `4.8-day` transits wider than the entire `1.0-day` GP window!
- **Counterexample / Reproducer:** A `SNR = 9.5` blended giant EB at `P = 22 d` with transit duration `2.2x` longer than the target dwarf (`log10_rho_ratio = -1.03`): unconstrained fit finds `d_chi2 = 11.2 < 16.0` → overwritten by `a_band` with `log10_rho_ratio = -0.50` → passes both `vetting.py` AND `bayesian_fpp.py` with clean density!
- **Minimal Fix:**
  - Do NOT overwrite `a_rs_fit` for the Winn density diagnostic: compute and pass **`density_rejection_sigma` (`sqrt(d_chi2)`) and the unconstrained duration-ratio `T14_obs / T14_circular(P, rho_cat)`** directly into `bayesian_fpp.py` and `vetting.py` (since `T14` is far better constrained than `a/R*` at `SNR = 8–15`!).
  - Remove the arbitrary `6.0` upper clamp on `a_min_win` (`np.clip(..., 1.35, 160.0)`), and recompute `log_a_err` from the adopted solution's Jacobian.

---

### `AUD-10`: Track 3B Alias GPU BLS Missing Local Detrending, Locked Epoch, Vacuous 3-Transit Check & Zero Missing-Transit Verification
- **Severity:** `High`
- **Lenses Triggered:** `Vacuously true`, `Logical relations`, `Octagon domains`, `CEGAR`, `Proof-carrying code`
- **Location:** `run_overnight_autoresearch_colab.py:665-698, 762-786`
- **Root Cause:**
  1. Line `665` claims `# Robust local median detrending (width ~ 1.5 days)`, yet lines `666-667` divide only by the **global scalar median** `np.median(bf)` — zero detrending! Any stellar rotation or sector offset corrupts `drop` and `sig`.
  2. Line `674` locks `epoch_btjd` with zero phase shift search, and line `677` fixes `half_dur = 0.45 * dur_days` independent of trial period $P$ (ignoring $T_{14} \propto P^{1/3}$).
  3. Line `691` checks `valid = n_in >= 12.0` (10-min bins = 2.0 hours total) with comment `# Require at least 3 distinct transits` — **FALSE**: a single 2.5-hour transit has 15 bins and passes!
  4. Neither Track 3B (`784-786`) nor Track 3A (`472-475`) checks for **missing transits** (predicted epochs $t_0 + k P$ landing in observed TESS data that are flat!) or **leave-one-transit-out (LOTO)** survival — crucial for `TOI-4191.01` (`33x` alias) and `TOI-4361.01` (`28x` alias) where 2 real duotransits + 1 noise dip can pass `n_transits >= 3` even if dozens of intermediate predicted transits are absent!
- **Counterexample / Reproducer:** A 2-transit duotransit (`ΔT = 742.86 d`, 2 real `SNR = 7.5` transits) tested at $P = \Delta T / 33 = 22.51\text{ d}$ where 1 intermediate epoch happens to sit on a `2σ` downward red-noise dip and 5 other observed epochs are completely flat: `n_in >= 12` passes, `n_transits_obs = 3` passes, and folded `SNR` is boosted by the 2 strong transits (`~10.6`), producing a false alias solution!
- **Minimal Fix:**
  - Implement true per-sector sliding-median detrending (`width = max(1.5 d, 4*dur_d)`), a local epoch shift grid, and exact **distinct-transit counting** + **per-observed-epoch consistency test** (compute individual depth & SNR at EVERY predicted epoch $k$ with in-transit coverage; reject any period $P$ where observed flat epochs rule out constant depth $\delta$ at $> 3\sigma$, or where LOTO drops SNR below `7.1`, or where $T_{14,\text{obs}}$ violates Keplerian circular/eccentric bounds at $P$).
  - Immediately run this exact per-epoch audit on `TOI-4191.01`, `TOI-4361.01`, `TIC 459928783`, `TIC 138588540`, `TIC 341630071`, `TIC 191446688`, `TIC 292547242`, and `TIC 306996324` before claiming discoveries!

---

### `AUD-11`: Pilot 2 Surrogate-vs-Detector Channel Mismatch & Vacuous ZTF Systematics Veto on Live SNAD Data
- **Severity:** `High`
- **Lenses Triggered:** `Translation validation`, `Vacuously true`, `Galois connections`, `Logical relations`
- **Location:** `fading_wd/fading_wd/gpu_surrogates.py:430-433`; `fading_wd/fading_wd/detect.py:671-685, 893-896`; `fading_wd/fading_wd/fetch.py:1457-1459`
- **Root Cause:**
  1. **Vacuous ZTF systematics veto on live data:** In `fading_wd/fetch.py:1457-1459`, the primary live SNAD ZTF v3 parser hardcodes `seeing=float("nan"), airmass=float("nan"), magzp=float("nan")`. Consequently, `check_ztf_systematics_veto` (`detect.py:671-673`) finds 0 finite entries and silently returns `(False, 0.0, "")` on **100% of live SNAD white dwarfs**, while `test_fading_wd.py:429` tests only synthetic bundles where those arrays are populated.
  2. **Surrogate null domain mismatch:** `detect.py:893-896` upgrades `res.s_opt = max(res.s_opt, sqrt(2 * censored_dropout_llr))` and Wave-1 Track 4 adds `asymmetric_debris_z` and `bls_z` triggers. However, `gpu_surrogates.py:430-433` computes the null distribution strictly over `max(s_box_b, s_sec_b)` — omitting censoring LLR, asymmetric debris Z, and debris BLS! Empirical p-values and BH-FDR q-values are therefore anticonservative whenever those channels fire.
- **Counterexample / Reproducer:** Any live SNAD WD target whose apparent dimming correlates with bad seeing (`|r| = 0.85`): `seeing` is `NaN`, so `veto_ztf_systematics` is `False`. Any target triggering via `censored_dropout_llr` or `asymmetric_debris_z` gets compared against a 2-channel null distribution, understating its true false-alarm probability.
- **Minimal Fix:**
  - For any live SNAD candidate passing optical thresholds, automatically fetch IRSA ZTF CGI (`ztf_lc_base`) or ZTF FPS metadata (`seeing`, `airmass`, `magzp`, `scisigpix`, `catflags`) to actually execute `check_ztf_systematics_veto` (and record `NOT_RUN` instead of `False` when metadata is absent).
  - Evaluate the **exact same composite max statistic** (including `asymmetric_debris_z` and sliding-window debris BLS) on GPU null surrogates so empirical p-values and BH-FDR are exact.

---

### `AUD-12`: Track 1 Training Label Contamination (`PC` Treated as Confirmed Planet), Empty-Bin Zero-Fill & Odd-Even Symmetry Violation
- **Severity:** `High`
- **Lenses Triggered:** `Logical relations`, `Reynolds abstraction theorem`, `Galois connections`
- **Location:** `run_overnight_autoresearch_colab.py:1184-1228, 1319, 1384, 1648-1653`
- **Root Cause:**
  1. **Noisy `PC` labels (`1319`):** `is_pos = disp in ("CP", "KP", "PC")` trains the multimodal vetter treating unconfirmed ExoMiner++/TESS `PC`s (~20–40% astrophysical false-positive rate!) as ground-truth confirmed planets (`y_fp = 0`). Meanwhile the holdout evaluates strictly against `CP` vs `FP` (`cache_benchmarks.py:766-775`).
  2. **Train/Holdout Sector-Count Shift (`1384` vs `1920`):** Training samples fetch `max_sectors=2` while holdout uses `max_sectors=3`, and `extract_multimodal_tensor_sample:1207-1211` constructs a naive global-median TPF diff image (different from `prf_localize.py`'s per-transit local OOT diff image!).
  3. **Empty-bin zero-fill & broken odd-even parametricity (`1184-1198, 1648-1649`):** `_bin64` leaves empty bins at `0.0` (conflating missing cadences with zero flux drop) and computes `ch_oe = _bin64(odd) - _bin64(even)`, creating false spikes whenever an odd bin has data and the matching even bin is empty (common for long-period planets with 3–5 transits!). Furthermore, shifting epoch $t_0 \mapsto t_0 + P$ flips the sign of `ch_oe`, yet data augmentation (`1648-1649`) never augments with `ch_oe → -ch_oe` (violating parametricity / symmetry invariance).
  4. **Integer pixel snapping of Gaia neighbor mask (`1224-1228`):** `int(round(nb["row"]))` destroys sub-pixel alignment with the continuous `diff_img`.
- **Counterexample / Reproducer:** Take any 3-transit candidate where odd transits cover bin 32 and even transits have a momentum-dump gap at bin 32: `ch_oe[32] = 1.0 - 0.0 = +1.0`, mimicking a 100% odd-even eclipsing binary!
- **Minimal Fix:**
  - Restrict Track 1 positive training labels strictly to **`CP` and `KP`** (scale from ExoFOP-TESS full CP/KP/FP table: `>1,500` clean labeled TICs available without touching `PC`!).
  - Feed `prf_localize.py`'s exact per-transit local-OOT `diff_img` and continuous PSF-rendered Gaia neighbor flux map into `tpf_3x9x9` (eliminating integer pixel snapping), add a binary valid-cadence mask channel (or interpolate/zero-out `ch_oe` where either odd or even bin is empty), and add `ch_oe → -ch_oe` random sign-flip augmentation!

---

### `AUD-13`: Multi-Sector Boundary Merging (`dt > 5.0 d`) & S3-vs-Lightkurve Sector Selection Divergence
- **Severity:** `Medium`
- **Lenses Triggered:** `Stuttering simulation`, `Translation validation`, `Octagon domains`
- **Location:** `exominer_vetting/exominer_vetting/physics_transit.py:1027`; `exominer_vetting/exominer_vetting/s3_fetch.py:168-175`; `exominer_vetting/exominer_vetting/fetch.py:1184, 1217`
- **Root Cause:**
  1. `physics_transit.py:1027` splits sectors on `np.diff(time) > 5.0` days because `fetch.py:1217` and `s3_fetch.py:446` discard per-cadence sector IDs upon concatenation (saving only `first_sector`). Consecutive TESS sectors (e.g., S14 → S15, continuous viewing zone) are typically separated by only `1.0–2.5` days, so `> 5.0 d` silently merges distinct sectors with different camera apertures, crowding, and zero points into one GP!
  2. `s3_fetch.py:168-175` filters by `sector_range` and takes **evenly spaced** sectors across the baseline, whereas `fetch.py:1184` (`lightkurve` fallback) ignores `sector_range` and takes the **first `max_sectors` chronologically**, breaking behavioral equivalence between cache/fetch backends.
- **Counterexample / Reproducer:** Any CVZ target observed in S14+S15+S16 (inter-sector gaps `~1.3 d`): `per_sector_gp=True` reports `n_sectors_gp = 1` and fits one global median/GP across 3 different cameras/apertures.
- **Minimal Fix:** Store a per-cadence `sector_ids` int16 array inside `LightCurveData` and `.npz` cache, split `per_sector_gp` on actual sector transitions (plus gaps `> 3.0 d`), and apply the exact same `sector_range` + evenly spaced selection logic in `fetch.py:1184`.

---

### `AUD-14`: Numerical & Translation-Validation Bugs (`torch_gp_covariance` `Q` Clamping, Overdamped SHO Cancellation, USP Duration Heuristic, Secular Slope Clamp)
- **Severity:** `Medium`
- **Lenses Triggered:** `Translation validation`, `Octagon domains`, `Normalization by evaluation`
- **Location:** `exominer_vetting/exominer_vetting/gpu_vetting.py:284`; `exominer_vetting/exominer_vetting/physics_transit.py:338-346`; `exominer_vetting/exominer_vetting/fetch.py:406-411`; `fading_wd/fading_wd/detect.py:923`
- **Root Cause:**
  1. `gpu_vetting.py:284`: When `q_factor` is a 1D batch tensor, `q_b = torch.clamp(q_t[:, None, None], min=0.5001)` silently erases the overdamped (`Q < 0.5`) and critical (`Q = 0.5`) regimes that are implemented in scalar `torch_gp_covariance` (`267-282`) and NumPy `sho_covariance`.
  2. `physics_transit.py:338-346`: Near $Q \to 0.5^-$, $\eta = \sqrt{1/(4Q^2) - 1} \to 0^+$ and $c = 1/(2\eta Q) \to \infty$, causing catastrophic subtraction cancellation between `0.5*(1+c)*exp(-(a-b))` and `0.5*(1-c)*exp(-(a+b))` (better written as $\exp(-a)[\cosh(b) + c\sinh(b)]$, which is smooth through $b \to 0$ via $\mathrm{sinhc}$!).
  3. `exominer_vetting/fetch.py:406-407`: `elif dur < 0.35: dur = dur * 24.0` misclassifies genuine ultra-short-period (USP) M-dwarf transits (`dur = 0.25–0.34 hr`, `15–20 min`) as days and inflates them to `6–8 hours`! Similarly `depth <= 0.5` (`line 410`) is ambiguous without checking column header units.
  4. `fading_wd/detect.py:923`: `res.secular_slope_mag_yr = flux_frac_to_equiv_mag(max(sec["slope_flux_yr"], 0.0))` feeds an unbounded fractional rate (`yr^-1`) into a `[0, 1]` fractional-drop converter (saturating at `10.0 mag/yr` whenever `slope_flux_yr >= 1.0`).
- **Counterexample / Reproducer:** Call `torch_gp_covariance(..., kernel="sho", q_factor=torch.tensor([0.3, 0.3]))` vs NumPy `sho_covariance(..., q_factor=0.3)`: covariance matrices diverge substantially. Feed an M-dwarf USP (`dur = 0.30 hr`) through `_parse_exominer_csv_rows`: `duration_hr` becomes `7.20 hr`.
- **Minimal Fix:** Use `exp(-a) * (cosh(b) + sinh(b) / (2*eta*q))` (with Taylor fallback for `|q - 0.5| < 1e-3`) in both NumPy and batched PyTorch `torch_gp_covariance`; inspect CSV header units (`[day]` vs `[hour]`, `[ppm]` vs `[frac]`) before scaling in `_parse_exominer_csv_rows`; compute `secular_slope_mag_yr = secular_total_drop_mag / (span_days / 365.25)`.

---

### `AUD-15`: Uncalibrated Raw `TTV RMS` (No Per-Transit Uncertainties / $\chi^2_{\text{lin}}$) & Resume-State Metadata Desync
- **Severity:** `Medium`
- **Lenses Triggered:** `Information scent`, `Progressive disclosure`, `Perceived latency`, `Coinductive reasoning`, `Sea-of-nodes IR`
- **Location:** `run_overnight_autoresearch_colab.py:320-341, 493-512, 1864, 1874-1877`
- **Root Cause:**
  1. Track 3A computes `oc_minutes` via an unweighted 61-point scalar grid search (`332-337`, also redundant slow Python loop) and reports `ttv_rms = np.std(oc_vals)` with **zero per-transit timing error $\sigma_{t_c}$**, **zero linear-ephemeris refit** (a tiny period error $\delta P$ over 2,900 days creates a linear $O-C$ ramp that inflates `std(O-C)` to `68.9 min` on `TIC 63898957`!), and **zero $\chi^2_{\text{lin}}$ significance test**. Noisy `SNR = 3–4` transits naturally produce `15–40 min` RMS purely from photon noise.
  2. On Colab resume (`1864, 1874-1877`), `t_global = time.time()` resets elapsed runtime (`OVERNIGHT_SUMMARY_FINAL.md:5` printed `Elapsed: 5.2 / 300 min`!) while `state` reloads the stale `stop_reason` (`long_plateau_85_trials`) alongside `status = "running"`.
- **Counterexample / Reproducer:** A strictly linear-ephemeris planet (`TTV = 0`) with $\delta P = 0.0005\text{ d}$ over `N = 200` orbits drifts by `144 min` linearly -> `np.std(O-C) = 42 min`, falsely looking like a strong TTV signal!
- **Minimal Fix:** Compute per-transit $\sigma_{t_c}$ via the local parabolic curvature of the GP-whitened log-likelihood (vectorized in one GPU/NumPy batch!), fit & subtract a weighted linear ephemeris $(T_0, P)$ to refine $P$, and report **reduced $\chi^2_{\text{TTV}}$ and $p_{\text{TTV}}$** alongside `TTV RMS`. Persist `accumulated_elapsed_min` in `STATE_JSON` and clear `stop_reason = "in_progress"` on resume; write `SUMMARY_MD` atomically via temp-file rename.

---

### `AUD-16`: Synthetic-Only Test Circularity, Missing Concurrency Tests & `0.8"` Gaia Self-Exclusion Masking Close Companions
- **Severity:** `Medium`
- **Lenses Triggered:** `Full abstraction`, `Vacuously true`, `DPOR`, `Coyote time`
- **Location:** `autoresearch/test_autoresearch.py`, `exominer_vetting/tests/test_v2_physics.py`, `fading_wd/tests/test_fading_wd.py`, `fading_wd/fading_wd/fetch.py:941`
- **Root Cause:**
  1. Offline unit tests (`test_v2_physics.py:276`, `test_autoresearch.py`, `test_fading_wd.py`) synthesize data using the exact simplified forward model assumed by the detectors (single-planet circular transits, clean ZTF seeing/airmass metadata, idealized anisotropic PSF), achieving synthetic `Brier < 0.10, AUC > 0.95` while failing to represent real-sky failure modes (SNAD `NaN` metadata, multi-planet beats, `7x` harmonics, `SNR ~ 9` density clamping, multi-threaded cache races).
  2. Zero tests exercise multi-threaded `ThreadPoolExecutor` interleavings on `fetch.py` or `CheckpointStore`.
  3. `fading_wd/fetch.py:941` excludes self from Gaia neighbors via `if sep < 0.8: continue` instead of matching `source_id == target.gaia_source_id` — inadvertently hiding genuine `0.4"–0.8"` resolved binary companions in Gaia DR3!
- **Counterexample / Reproducer:** A `0.6"` WD+M-dwarf resolved Gaia DR3 pair: `parse_gaia_neighbors_csv` drops the M-dwarf companion because `sep = 0.6 < 0.8`, disabling the WISE blend veto!
- **Minimal Fix:** Match self by `source_id` first (falling back to `sep < 0.3"` only when `source_id` is blank); add regression tests for every defect above (`AUD-01`–`AUD-15`), including a 6-thread concurrent cache/SQLite stress test, a SNAD-`NaN` systematics test, a `TOI-2147 7x` / `TOI-776` beat test, and a `d_chi2 < 16` low-SNR giant-EB test.

---

## 3. One-by-One Verified Breakdown (All 41 Catalog Items)

### Category 1: Quoted List (12 Items)
1. **Coyote time** — `Finding (AUD-02, AUD-16)`: `discovery_gate.py:79-83` uses a narrow harmonic window (`{0.5, 1, 2, 1/3, 3}` at `±3%`) that missed `TOI-2147 b (7x)` and `TOI-776` beats; `physics_transit.py:1216-1217` restricts `t0_off` to `±0.25*dur0_days` (risking missed ingress if catalog epoch drifted over a 6-year baseline without linear ephemeris refinement). `fading_wd/flux_model.py:196` (`±5 d` field-epoch match) is verified reasonable.
2. **Hitstop** — `N/A`: Headless batch/GPU scientific pipeline with no interactive real-time action feedback loop.
3. **Impact frame** — `Finding (AUD-01, AUD-15)`: Track 1 updates `best_rec` using the 5-fold ensemble score while saving only single-fold `last_model` to `best_multimodal_vetter.pt` (`1759-1763`); `SUMMARY_MD.write_text` (`267`) is non-atomic unlike `save_json`.
4. **Perceived latency** — `Finding (AUD-15)`: Resumed Colab runs reset `t_global` (`1864`), displaying bogus `Elapsed: 5.2 / 300 min` alongside stale `stop_reason` (`OVERNIGHT_SUMMARY_FINAL.md:5`), and `build_real_labeled_training_bank` only checkpoints/logs every 30 targets (`1406`).
5. **Optimistic UI** — `N/A`: No interactive client-side UI performing optimistic mutations.
6. **Graceful degradation** — `Finding (AUD-02, AUD-03, AUD-04, AUD-08)`: NASA TAP 403 fails open to `NEW_UNLISTED_CANDIDATE`; failed NSS/SIMBAD/ZTF/NEOWISE/Gaia fetches permanently poison disk/SQLite caches; `vetting.py` issues `PASS_CANDIDATE` when Gaia/TPF are `NOT_RUN`; `cache_benchmarks.py:1175` silently drops 2/3 CVs and 5/15 std WDs on fetch error.
7. **Progressive disclosure** — `Finding (AUD-02, AUD-15)`: Summary tables report `NEW_UNLISTED_CANDIDATE`, `0.0% CV FPR`, and `TTV RMS (min)` while burying `same_star_other_period`, `sources_loaded`, `N_CV=1`, and timing errors out of view.
8. **Information scent** — `Finding (AUD-01, AUD-02, AUD-04, AUD-15)`: Headline metrics hide that Analytic AUC (`0.9102`) beat Hybrid AUC (`0.9062`), `0.0% CV FPR` was `0/1`, and `TTV RMS` omitted linear-ephemeris drift and photon-noise error bars.
9. **Liveness** — `Finding (AUD-05, AUD-08)`: `run_overnight_autoresearch_colab.py:577-608` calls `ex.shutdown(wait=False, cancel_futures=True)` on batch timeout, leaking stalled MAST/IRSA worker threads across batches; bounded overall by `MAX_RUNTIME_HOURS`.
10. **Deadlock freedom** — `Clean / Verified Sound`: Verified lock acquisition order in `s3_fetch.py:32-36` (`_FITS_OPEN_LOCK`, `_S3_CLIENT_LOCK` never nested) and `fading_wd/fetch.py:1066-1071` (strictly `_IRSA_TAP_SEMAPHORE → _IRSA_TAP_LOCK`, no inversion). SQLite lock contention is a retry/linearizability issue (`AUD-05`), not a circular deadlock.
11. **Linearizability (Quoted list — API/real-time order)** — `Finding (AUD-05)`: Unlocked `_RATE_LIMITER`, shared mutable `_SESSION`, non-atomic cache writes, and per-connect SQLite `PRAGMA journal_mode=WAL` (cross-referenced with Concurrency #37).
12. **Vacuously true** — `Finding (AUD-04, AUD-09, AUD-10, AUD-11, AUD-16)`: Five verified vacuous gates: (1) `check_ztf_systematics_veto` always `False` on live SNAD `NaN` metadata; (2) Winn density check clamped back inside `±0.50 dex` whenever `d_chi2 < 16` (`SNR < 20`); (3) Track 4 `det.veto_periodic` always `False` for `4%–20%` periodic stars because `detect.py:1040` skipped LS; (4) `0.0% CV FPR` on `N=1`; (5) Track 3B `n_in >= 12` satisfied by a single 2.5-hr transit.

### Category 2: Formal Methods (5 Items)
13. **Coinductive reasoning** — `Finding (AUD-03, AUD-15)`: Resumable JSONL/Drive state machine breaks restart invariance via stale `stop_reason`, reset `elapsed_min`, and poisoned negative caches.
14. **Rely-guarantee reasoning** — `Finding (AUD-01, AUD-02, AUD-04, AUD-05, AUD-08)`: Broken caller-callee contracts across `detect.py` ↔ Track 4 (`veto_periodic`), `fetch_tess_lightcurve_and_tpf` ↔ Track 3A/3B (`max_sectors=25` vs 1-sector TPF), `discovery_gate` ↔ Track 3A (`pscomppars` 403), and Track 1 CV ↔ holdout (`plateau_streak` / `best_rec`).
15. **Logical relations** — `Finding (AUD-01, AUD-06, AUD-07, AUD-10, AUD-11, AUD-12)`: Implementation diverges from probabilistic/physical specs in `bayesian_fpp.py` (double-counting & step cliffs), Track 2 3D OLS (double-counted static+TS), `gpu_surrogates.py` (omitted channels), Track 3B (missing detrending), and Track 1 (`PC` label noise).
16. **Proof-carrying code** — `Finding (AUD-02, AUD-10)`: Config SHA-256 hashes are strong (`config.py:152`, `fading_wd/config.py:174`), but dossiers lack machine-checkable certificates for catalog-HTTP-200 completeness, per-epoch missing-transit consistency, zero-peeking split hashes, and BLS Nyquist coherence.
17. **Counterexample-guided abstraction refinement (CEGAR)** — `Finding (AUD-02, AUD-04, AUD-08, AUD-09, AUD-10)`: Concrete real-sky counterexamples (`TOI-2147 b 7x`, `TOI-776 b+c`, `WD 1145+017` 37-orbit smear, `TIC 191446688` S8/S35 vs S62/S89 FFI, `SNR=9` giant EB) directly dictate Wave-2 refinements.

### Category 3: Automata (5 Items)
18. **Büchi automata** — `Finding (AUD-01, AUD-05)`: Resumable sweep loops terminate under `MAX_RUNTIME_HOURS`, but holdout-driven `plateau_streak` resets and leaked timed-out `ThreadPoolExecutor` threads degrade clean convergence guarantees.
19. **Parity games** — `N/A`: No reactive ω-regular two-player controller synthesis problem.
20. **Modal mu-calculus** — `N/A`: No Kripke transition system with nested temporal fixpoint specifications.
21. **Myhill-Nerode equivalence** — `Finding (AUD-06)`: Redundant/overlapping rejection states in `vetting.py` (hard Gaia/shape gates duplicated inside `bayesian_fpp.py` log-odds) and `fading_wd/detect.py:1109-1117` (duplicate `VETOED` transitions) can be collapsed into orthogonal clean states.
22. **Stuttering simulation** — `Finding (AUD-04, AUD-13)`: Lazy LS skipping (`detect.py:1040`) breaks equivalence with full-veto spec under Track 4 thresholds; `s3_fetch.py` evenly-spaced sectors vs `fetch.py` first-`N` chronological sectors break path equivalence.

### Category 4: Compilers (5 Items)
23. **Sea-of-nodes IR** — `Finding (AUD-15)`: Redundant inner-loop `keplerian_transit_flux` calls in Track 3A TTV grid (`332-337`, 61 scalar calls per transit) and redundant LC/TPF reloads in Stage 1 → Stage 2 (`449` + `471`).
24. **Equality saturation** — `Finding (AUD-07, AUD-12)`: Unweighted `(A^T A)^{-1} A^T` in Track 2 should be replaced by inverse-variance weighted multi-roll sky-frame GLS; `_bin64` 64-iteration mask loop (`1187-1191`) rewrites cleanly to vectorized `np.searchsorted` / `scipy.stats.binned_statistic`.
25. **Translation validation** — `Finding (AUD-01, AUD-07, AUD-11, AUD-13, AUD-14)`: Verified mismatches between NumPy `sho_covariance` and batched `torch_gp_covariance` (`Q >= 0.5001`), `detect.py` vs `gpu_surrogates.py`, `s3_fetch.py` vs `fetch.py`, `prf_localize.py` vs `extract_multimodal_tensor_sample` TPF diff image, and 5-fold ensemble vs saved Fold #5 checkpoint.
26. **Partial redundancy elimination (PRE)** — `Finding (AUD-15)`: Track 1 copies `X_lc_tr`/`X_tpf_tr`/`X_tab_tr` from CPU to GPU inside every fold of every trial (`1,400` redundant transfers of 220 samples; pre-stage full tensors once on GPU!); `prf_localize.py` rebuilds `np.mgrid` on every `least_squares` iteration.
27. **Defunctionalization** — `Clean / Verified Sound`: Closures in `physics_transit.py:1339` (`_unit_phys_template`) and `fetch.py:935-939` (mirror thunks) are invoked synchronously with no escape or late-binding loop-capture hazard.

### Category 5: Language Theory (5 Items)
28. **Full abstraction** — `Finding (AUD-16)`: Offline synthetic benchmarks are not observationally equivalent to real-sky TESS/ZTF (hiding real Brier calibration gap `0.10 vs 0.2037`, SNAD `NaN` metadata, multi-planet beats, and SPOC-vs-FFI shift).
29. **Normalization by evaluation (NbE)** — `Finding (AUD-14)`: `exominer_vetting/fetch.py:406-411` unit-guessing heuristic (`dur < 0.35 -> * 24`) corrupts genuine M-dwarf USP transit durations (`15–20 min`) into `6–8 hr`.
30. **Algebraic effects** — `Finding (AUD-03, AUD-05)`: Unisolated side effects (permanent disk/SQLite writes on failed HTTP, in-place `CandidateRecord` mutation in `vetting.py:371-374`, global RNG seeding in `1619-1620`) lack transactional rollback on error.
31. **Reynolds abstraction theorem** — `Finding (AUD-12)`: Track 1 `ch_oe` violates epoch-shift parametricity ($t_0 \mapsto t_0 + P$ flips sign without sign-flip augmentation) and `tpf_3x9x9` integer neighbor rounding breaks sub-pixel shift equivariance.
32. **Game semantics** — `Finding (AUD-01, AUD-04)`: Both Track 1 (280 adaptive trials peeking at `h_brier`) and Track 4 (180 grid configs maximizing holdout recall on `N=18`) violate the one-shot blind-oracle protocol.

### Category 6: Abstract Interpretation (4 Items)
33. **Galois connections** — `Finding (AUD-04, AUD-07, AUD-11, AUD-12)`: Lossy/unsound abstractions in Track 4 BLS (`1,500` periods smearing 37 orbits), Track 1 `_bin64` (`0.0` conflating missing data with zero drop), and `fading_wd` surrogate domain (omitting censoring).
34. **Widening operators** — `Finding (AUD-09)`: `physics_transit.py:1316` widens catalog-density acceptance to `d_chi2 < 16.0` (`4σ`), which is too coarse to preserve blended-giant EB rejection below `SNR ~ 20`. IRLS weight clamping `[1e-3, 1.0]` (`758`) is verified sound.
35. **Octagon domains** — `Finding (AUD-04, AUD-06, AUD-09, AUD-10, AUD-14)`: Unproved/broken relational bounds: `a_min_win` capped at `6.0` (`T14 > 1.45*half_win` violated for `P > 20 d`); overdamped SHO cancellation near $Q \to 0.5^-$; Track 4 `cnt >= 4` without distinct-night bound; `secular_slope_mag_yr` rate fed into `[0, 1]` drop formula. *(Note: `floor(mjd)` for Palomar ZTF nights in `detect.py:1018` was independently verified sound because Palomar midnight is `UT ~07:48 = MJD.325`, never crossing `MJD.0`.)*
36. **Size-change termination** — `Clean / Verified Sound`: Zero unbounded recursion; all numerical optimizers (`least_squares`, `L-BFGS-B`, biweight, 2-step IRLS), FFT power-of-2 loops (`detect.py:190-192`, capped at `524288`), and autoresearch loops have strict termination bounds.

### Category 7: Concurrency (5 Items)
37. **Linearizability (Concurrency)** — `Finding (AUD-05)`: Concurrent mutation of `_SESSION`, `_RATE_LIMITER`, non-atomic cache files, and SQLite WAL negotiation across worker threads.
38. **Hazard pointers** — `N/A`: Managed CPython/NumPy/PyTorch memory (reference counting + GC); no lock-free manual memory reclamation.
39. **Dynamic partial-order reduction (DPOR)** — `Finding (AUD-16)`: Zero concurrent/interleaving pytest coverage for `ThreadPoolExecutor` fetchers or SQLite `CheckpointStore`.
40. **Quorum intersection** — `N/A`: Single-node execution against read-only external astronomy archives; no replicated consensus quorum protocol.
41. **FLP impossibility** — `Finding (AUD-02, AUD-03)`: External archive outages/timeouts are indistinguishable from empty catalog matches unless explicitly typed as `UNVERIFIED / RETRYABLE` rather than cached/classified as clean (`AUD-02`, `AUD-03`).

---

## 4. Statistical & Astrophysical Traps Audit

### 4.1 Small-Sample Uncertainty & Multiple-Testing Exposure

| Claimed Wave-1 Metric | Sample Size | Exact 95% Clopper-Pearson CI / SE | Hidden Trap |
| :--- | :--- | :--- | :--- |
| Track 1 CP TPR `100.0%` | `16 / 16` | `[79.4%, 100.0%]` | Up to 20% miss rate consistent with data |
| Track 1 Phot+Gaia FPR `7.1%` | `1 / 14` | `[0.2%, 33.9%]` | Wide CI; excludes `SB_RV_ONLY` floor |
| Track 1 Brier `0.0791` (`#232`) | `N = 32` (`280` trials) | `SE ≈ ±0.035` + winner's curse `-0.02` | Selected on holdout; **AUC `0.9062` < Analytic `0.9102`!** |
| Track 2 NEB FPR `50.0%` | `~4–6` NEBs (`N=31` TPF) | `[6.8%, 93.2%]` (for `2/4`) | Too few NEBs to separate 46 configs reliably |
| Track 4 Pos Recall `71.4%` | `5 / 7` (incl. 1 synthetic FPS) | `[29.0%, 96.3%]` | Only 6 real-sky positives |
| Track 4 CV/Contam FPR `0.0%` | **`0 / 1`** | **`[0.0%, 97.5%]`** | Statistically vacuous (`2/3` CVs dropped silently!) |
| Track 4 Std-WD FPR `0.0%` | `0 / 10` (`180` configs) | `[0.0%, 30.8%]` (pre-Bonferroni!) | Post-hoc selection over 180 configs; `fade=0.04` will blow up FPR on 300 real field WDs |

### 4.2 SPOC 2-Min vs TESS FFI Selection Effects
- Pilot 1 exclusively queries `author="SPOC", exptime=120`. SPOC 2-min targets are pre-filtered by the TESS Candidate Target List (CTL: bright, low-crowding dwarfs + GI targets).
- **Impact 1 (Domain Shift):** A multimodal vetter trained solely on 2-min SPOC (`Tmag < 13.2`) will miscalibrate on fainter/crowded FFI stars (`QLP` / `TESS-SPOC` FFI).
- **Impact 2 (Lost Transits on Our Own Discoveries):** `TIC 191446688` (2-min only in `S8, S35`) and `TIC 292547242` (only `S39` in 2-min) have additional **Cycle 4–7 (`S40–S89`) FFI sectors** that immediately confirm or refute period harmonics, grazing EB status (`Odd vs Even` `1.98σ` on `TIC 292547242`), and multi-roll pixel centroiding.

### 4.3 Period-Alias vs Transit-Duration Physics (`TOI-4191.01`, `TOI-4361.01`, `TIC 191446688`)
- For any trial alias $P_k = \Delta T / k$, the circular transit duration scales as $T_{14,\text{circ}}(P_k) \propto P_k^{1/3} \rho_\star^{-1/3}$ and **every** intermediate predicted epoch $t_0 + j P_k$ falling inside observed TESS sectors must exhibit a consistent transit dip.
- Current Track 3B (`gpu_bls_period_alias_search`) holds `half_dur` constant across all $P_k$, checks only `n_in >= 12` bins, and never scores observed flat epochs. A `33x` alias (`TOI-4191.01: 742.86 d → 22.51 d`) or `28x` alias (`TOI-4361.01: 741.42 d → 26.48 d`) is ONLY physically proven once: (1) every observed predicted epoch is individually plotted/scored (zero >3σ missing transits), (2) leave-one-transit-out keeps `SNR >= 7.1`, (3) `T14_obs / T14_circ(P_k, rho_cat)` is physically consistent ($e < 0.7$), and (4) multi-sector TPF/FFI difference images confirm on-target localization.

---

## 5. Ranked Wave-2 Engineering & Statistical Upgrades (Before Launch!)

### P0 — Launch Blockers (Must Fix Before Wave-2 Colab Run)
1. **Fix `AUD-02` (Fail-Closed Discovery Gate + Full Harmonic/Beat Check):** Bundle a fresh local `nasa_pscomppars.csv` snapshot (plus VizieR/ExoFOP fallback), fail closed to `UNVERIFIED_CATALOG_OUTAGE` on HTTP 403/empty table, expand `_periods_compatible` to $k \in \{1..20\}$ & $1/k$, AND add transit-epoch collision checking against all known planets on the same TIC (`TOI-776` beat trap).
2. **Fix `AUD-03` & `AUD-05` (Stop Cache Poisoning & Fix Thread Safety):** Never cache failed HTTP/TAP fetches (`status == 0`); scrub existing poisoned cache entries; switch `exominer_vetting/fetch.py` to thread-local `requests.Session` + locked `RateLimiter` + atomic `os.replace` writes; move `PRAGMA journal_mode=WAL` out of `CheckpointStore._connect()` into `_init_db()` with write locking.
3. **Fix `AUD-01` & `AUD-12` (Zero-Leakage Track 1 Protocol + Larger Clean Dataset):**
   - Expand labeled real-sky dataset from `220` to **`N >= 1,200` strict `CP/KP` vs `FP`** (drop noisy `PC`s!), with a **`N >= 160–200` frozen holdout** (stratified by `NEB/BEB/EB/SB_RV_ONLY/FP_OTHER`).
   - Strictly forbid holdout access during search (`plateau_streak` and `best_rec` driven ONLY by nested OOF Brier); save all 5 fold models; evaluate mandatory **Temperature-Scaled Analytic FPP** and **Tabular-Only GBDT/MLP** ablations with paired bootstrap CIs.
   - Fix `_bin64` empty-bin masking, add `ch_oe → -ch_oe` augmentation, and feed `prf_localize.py`'s local-OOT diff image + continuous PSF neighbor map into the 2D CNN.
4. **Fix `AUD-04` & `AUD-11` (Honest Track 4 Benchmark + Veto & Nyquist Repairs):**
   - Expand real-sky WD holdout to `>= 15` published dipping/fading WDs, `>= 25` CVs/pulsators/WD+dMs, and `>= 100` standard/field WDs; use stratified K-fold CV (never tune 180 configs directly on holdout!).
   - Run Lomb-Scargle unconditionally on any target passing the active Track 4 threshold; fetch IRSA ZTF metadata on triggered SNAD targets so `check_ztf_systematics_veto` actually runs; include censoring + asymmetric debris + sliding-window BLS inside `gpu_surrogates.py` null calibration.

### P1 — High-Leverage Scientific Upgrades for Wave 2
5. **Fix `AUD-08` & `AUD-10` (Multi-Sector Transit-Bearing TPFs + FFI Fallback + Exact Alias/Missing-Transit Gate):**
   - Select up to 6 **transit-bearing** TPFs across distinct camera roll angles (preserving 2-min cadence in-transit), add `TESS-SPOC` / `QLP` / `TESScut` FFI retrieval for `S40–S89`, and require `gaia_eval["tested"] and prf["tested"]` for `PASS_CANDIDATE`.
   - Upgrade Track 3B GPU BLS with per-sector sliding-median detrending, local epoch search, exact distinct-transit count, **missing-transit null-phase penalty**, LOTO check, and Winn $T_{14}(P, \rho_\star)$ duration gate — and immediately re-verify all 8 Wave-1 Track 3A/3B discoveries!
6. **Fix `AUD-06` & `AUD-09` (Clean Calibrated `bayesian_fpp.py` + Non-Vacuous Winn Density):**
   - Remove double-counted Gaia binarity and discontinuous `+4.5` PRF cliff; pass unconstrained `T14_obs / T14_circ` + `density_rejection_sigma` into FPP instead of overwriting `a_rs_fit` at `d_chi2 < 16`; remove the `6.0` upper cap on `a_min_win`.
7. **Fix `AUD-15` (Real $\chi^2_{\text{TTV}}$ Significance & Linear Ephemeris Refinement):** Vectorize per-transit TTV likelihoods with Fisher timing uncertainties $\sigma_{t_c}$, subtract linear $(T_0, P)$ drift, and report $\chi^2_{\text{red}}$ and $p_{\text{TTV}}$ instead of raw `TTV RMS`.

### P2 — Structural Hardening
8. **Fix `AUD-13`, `AUD-14`, `AUD-16`:** Persist per-cadence sector IDs for true per-sector GP splitting; align `s3_fetch.py` and `fetch.py` sector selection; fix batched `torch_gp_covariance` `Q < 0.5` and overdamped SHO cancellation; fix header-aware unit parsing for USP planets (`dur < 0.35 hr`); match Gaia self by `source_id` instead of `sep < 0.8"`; add multi-threaded and real-sky regression tests.

---

## 6. Brand-New, Non-Obvious Astrophysical Discovery Methods (Lens-Inspired)

Each method below exploits our **existing Colab T4 GPU + MAST/S3 + Gaia DR3 + ZTF + NEOWISE stack** with zero new infrastructure:

### Method 1: Multi-Roll Sky-Frame Joint TESS PSF Tomography *(from `Full Abstraction` + `Track 2 Failure Analysis`)*
- **Why it wins where Track 2 failed:** In a single TESS sector, camera-edge coma stretches the PSF along one fixed angle $\theta_s$, creating an unbreakable sub-pixel degeneracy for NEBs at `0.3–1.0 px` (`6"–21"`). Across Cycles 1–7 (`S1–S89`), TESS re-observes targets at **rotated spacecraft roll angles ($\Delta\text{PA} = 27^\circ\text{--}180^\circ$)** where the coma rotates relative to the sky while the eclipsing star stays fixed in (RA, Dec).
- **GPU Algorithm:** For every transit-bearing SPOC TPF or `TESScut` FFI cutout in sectors $s = 1 \dots S$, build the exact per-transit local-OOT difference image $\Delta I_s$ and inverse-variance map $W_s$, fit each sector's empirical anisotropic PSF, and evaluate the **joint summed log-evidence** $\ln \mathcal{L}_{\text{joint}}(\text{star } k) = \sum_{s=1}^S \ln \mathcal{L}_s(\alpha_k(t_s), \delta_k(t_s))$ across all rotated sectors using each sector's exact `wcs_cd` and proper-motion-propagated Gaia coordinates! This breaks close-neighbor NEB degeneracies cleanly with **zero 3D OLS flux leakage** and immediately resolves `TIC 191446688` (`P(tgt)=0.535`), `TIC 306996324` (`0.475`), and crowded Track 2 holdout NEBs.

### Method 2: CLEAN-BLS Multi-Planet Peeling + Exact "Missing-Transit" Combinatorial Alias Solver on Combined SPOC + FFI (`S1–S89`) *(from `CEGAR` + `Proof-Carrying Code`)*
- **Astrophysical Opportunity:** Hundreds of ExoFOP TOIs are stuck in `PC` limbo with "two transits / period likely shorter", AND hundreds of known single-TOI systems hide **unlisted outer long-period siblings** (`P = 15–150 d`) that SPOC missed because Cycle 4–7 observations were FFI-only or drowned by the inner planet's transits.
- **GPU Algorithm:** Stitch SPOC 2-min + `TESS-SPOC`/`QLP` FFI (`S1–S89`) for bright single-planet/duotransit TOIs, **mask all known planet transits** (eliminating `TOI-776 b+c` cross-planet beats by construction!), and run a PyTorch GPU exact-visibility alias solver over $P_k = \Delta T / k$ that scores **both** in-transit detections AND **penalizes every observed flat predicted transit epoch** plus the Winn duration prior $T_{14}(P_k, \rho_\star)$. This turns ambiguous duotransits into publication-grade solved periods and mines genuine outer multi-planet siblings cleanly.

### Method 3: Sliding-Window Coherent Debris-Shear GPU Folding + Chromatic Extinction Slope ($\Delta g / \Delta r$) for Disintegrating WD Planetesimals *(from `Galois Connections` + `Octagon Domains`)*
- **Astrophysical Opportunity:** Disintegrating planetesimals around white dwarfs (`WD 1145+017`, `WD 1054-226`, `ZTF J0328-1219`) have **drifting, shearing debris clouds** whose phases evolve over weeks–months. Standard 6-year periodic BLS destroys them (both via phase drift and our audited `37`-orbit grid undersampling!), while boxcar faders miss shallow periodic dippers.
- **GPU Algorithm:** On all northern Gaia DR3 WDs with elevated `Gaia Varindex > 1.8` (`~3,000–5,000` stars, instantly queryable via IRSA TAP!), run a **GPU Sliding-Window Coherent Asymmetric-Dipper Fold** (`W = 60 d` windows stepped by `30 d`, exact Nyquist frequency spacing $\Delta f = 1/(24\,W) \approx 7\times 10^{-4}\text{ d}^{-1}$, ~15,000 frequencies on T4 in `< 20 ms/star`, with 1-day sidereal alias masking and `n_distinct_nights >= 3`). Pair every dip with its **simultaneous ZTF chromatic extinction slope $R_{gr} = \Delta m_g / \Delta m_r$** (separating reddening silicate dust $1.15\text{--}1.45$ from gray EBs $\approx 1.0$ and blue-flaring CVs/polars $< 0.9$) and **time-lagged NEOWISE W1/W2 dust-echo cross-correlation** ($\Delta t \in [0, +365]\text{ d}$).

### Method 4: Asymmetric Shark-Fin Exocomet & Disintegrating Ultra-Short-Period Rocky Planet Sweep in TESS (`S1–S89`) *(from `Reynolds Abstraction Theorem` + Cross-Pilot Synthesis)*
- **Astrophysical Opportunity:** Every major TESS pipeline (SPOC TPS, QLP BLS, ExoMiner++) searches exclusively with **symmetric** box/Mandel-Agol templates — systematically missing **transiting exocomets** ($\beta$ Pic / `KIC 3542116`-like) and **evaporating rocky USP planets with dusty cometary tails** (`BD+05 4868 Ab`, `KIC 12557548 b`, `K2-22 b`) whose transits are sharply asymmetric ("shark-fin" steep ingress + slow exponential egress) and show epoch-to-epoch variable depth!
- **GPU Algorithm:** Port Pilot 2's **asymmetric steep-ingress / exponential-egress matched filter** (`flux_model.py:408`) directly onto PyTorch GPU for TESS 2-min SPOC + 200-sec FFI light curves of bright young A/F stars and K/M dwarfs (`Tmag < 11.5`), scoring `asymmetry_ratio = SNR_fwd / SNR_rev > 1.25` after GP red-noise whitening (vetoing flares via downward-only polarity and stellar flares' opposite sign!). Because our GP whitener + multi-roll PSF localization + Gaia DR3 vetting stack is already built, this unlocks an entirely untapped discovery niche that symmetric transit pipelines are structurally blind to.
