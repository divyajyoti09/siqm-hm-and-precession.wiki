

* Contact: divyajyoti.nln
* envs used: 
  * CIT: /home/divyajyoti.nln/anaconda3/envs/kappa_bilby_4Jan2022
    * nickname used in tables: `env:kappa_bilby_4Jan2022`
    * this env is a clone of the git branches:
    * <https://git.ligo.org/nv.krishnendu/lalsuite/-/tree/siqm_xp> for lal
    * <https://git.ligo.org/nv.krishnendu/bilby/-/tree/kappa_bilby_03May2021> for bilby
  * CIT: /home/divyajyoti.nln/anaconda3/envs/kappa_bilby_4July2022
    * nickname used in tables: `env:kappa_bilby_4July2022`
    * this env is a clone of the git branches:
    * <https://git.ligo.org/nv.krishnendu/lalsuite/-/tree/siqm_xp> for lal (this was updated in July)
    * <https://git.ligo.org/nv.krishnendu/bilby/-/tree/kappa_bilby_03May2021> for bilby
  * LHO: /home/divyajyoti.nln/.conda/envs/kappa_bilby_20July22
    * nickname used in tables: `env:kappa_bilby_20July22`
    * this env is a clone of the git branches:
    * <https://git.ligo.org/nv.krishnendu/lalsuite/-/tree/siqm_xp> for lal (this was updated in July)
    * <https://git.ligo.org/nv.krishnendu/bilby/-/tree/kappa_bilby_13June22_rebase> for bilby
* Sampler: dynesty
* These are sanity checks for the new bug fix in XPHM waveform 

[[_TOC_]]

# waveform sanity (XP/XPHM with Pv2) checks so far

| S. No. | Type | details | link to the results page| Final remarks |
|--------|------|---------|-------------------------|---------------|
| 1      | Waveform plots: aligned and precessing | | [link](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/waveform_plots/)| results look fine                                                                         |
| 2      | Aligned-spin inj and rec | Masses (30+20); | | XP needs to be done                 |
| 3      | Precessing-spin inj and rec | Masses (30+20); | [Comparison-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/comparison_ks_pv2_xp_nact_50/home.html) | Mismatches between Pv2 and XP, spin and `ks` posteriors are shifted for XP. <br> BBH matches well <br> tried different sampler settings(? we start investigating)                                                                                |
| 4      | Precessing-spin inj and rec (only positive kappa) | Masses (30+20); | [Comparison-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/comparison_ks_positive_prior_pv2_xp/home.html) | Largely consistent, `ks` posterior for XP is tighter than Pv2 posterior.                                                                           |
| 5      | Aligned-spin inj and rec; f_isco | Masses (10+5)| | |
| 6      | Precessing-spin inj and rec; f_isco |Masses (10+5)| [Comparison-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run10/comparison_ks_fmax_290_pv2_xp/home.html) | Largely consistent, time posteriors are slightly shifted from the injection values for both the runs but in opposite directions. |

# m1=10, m2=5

* IFOs: H1, L1, V1
* Recovery prior on kappa: \[-200, 200\] unless stated otherwise
* All injections are zero-noise
* Sampler settings: (unless stated otherwise)
   * `nlive=2000`, `nact=10` for Pv2 runs
   * `nlive=2000`, `nact=30` for XP runs

## Table 1: Precessing spin injection, precessing spin recovery

* `env:kappa_bilby_4Jan2022`
* Spin parameter sets used:
  * set 2: `spin1x=0.1`, `spin1y=0.1`, `spin1z=0.6`, `spin2x=0.337`, `spin2y=0.337`, `spin2z=0.35`.

| S. No. | Run | injection waveform | injection settings | recovery waveform | config | Status | results | rundir | Comments |
|--------|-----|--------------------|--------------------|-------------------|--------|--------|---------------|--------|----------|
| 1. | run09 - ks_fmax_290<br/>:x: | Pv2 | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | Pv2 | Precessing spin injection and recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run09/ks_pv2_fmax_290/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run09/ks_pv2_fmax_290/` | Network SNR~19, parameters not recovered.                                                                      |
| 2. | run10 - ks_fmax_290<br/>:x: | Pv2 | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | Pv2 | Precessing spin injection and recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run10/ks_pv2_fmax_290/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run10/ks_pv2_fmax_290/` | Network SNR~30, parameters not recovered, jittery posteriors.                                                                                  |
| 3. | run10 - ks_fmax_290 | XP | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | XP | Precessing spin injection and recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run10/ks_xp_fmax_290/home.html)<br/>[Comparison with Pv2](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run10/comparison_ks_fmax_290_pv2_xp/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run10/ks_xp_fmax_290/` | Network SNR~30, chi_eff not recovered, kappa recovery on border. |

# m1=30, m2=20

* IFOs: H1, L1, V1
* Recovery prior on kappa: \[-500,500\] unless stated otherwise
* All injections are zero-noise
* Sampler settings: `nlive=2000`, `nact=10` unless stated otherwise.

## Table 4: Precessing spin injection, precessing spin recovery, positive prior on `ks` (Running)

* Prior on `ks`: \[0, 500\]
* Spin parameter sets used:
  * set 2: `spin1x=0.1`, `spin1y=0.1`, `spin1z=0.6`, `spin2x=0.337`, `spin2y=0.337`, `spin2z=0.35`.

| S. No. | Run | injection waveform | injection settings | recovery waveform | config | Status | results | rundir | Comments |
|--------|-----|--------------------|--------------------|-------------------|--------|--------|---------------|--------|----------|
| 1. | run08 - ks_positive_prior<br/>`env:kappa_bilby_4Jan2022` | XP | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | XP | Precessing spin injection and recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/ks_xp_positive_prior/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/ks_xp_positive_prior/` | Network SNR~54, `nact=30`, `kappa=0` excluded on the border.                                                          |
| 2. | run08 - ks_positive_prior<br/>`env:kappa_bilby_4Jan2022` | Pv2 | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | Pv2 | Precessing spin injection and recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/ks_pv2_positive_prior/home.html)<br/>[Comparison with XP run](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/comparison_ks_positive_prior_pv2_xp/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/ks_pv2_positive_prior/` | Network SNR~54, `nact=30`, `kappa=0` excluded on the border.                                                   |
| 3. | run11 - ks_positive_prior<br/>`env:kappa_bilby_4July2022`<br/>Component in mass prior with sampling in `Mc`, `q` | Pv2 | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | Pv2 | Precessing spin injection and recovery | COMPLETED but not able to merge results, maybe due to version clashes | [overview.html](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4July2022/run11/ks_pv2_positive_prior//overview.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4July2022/run11/ks_pv2_positive_prior/` | Network SNR~54                                                                                |
| 4. | run11 - ks_positive_prior<br/>`env:kappa_bilby_4July2022`<br/>Component in mass prior with sampling in `Mc`, `q` | XP | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | XP | Precessing spin injection and recovery | RUNNING | [overview.html](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4July2022/run11/ks_xp_positive_prior//overview.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4July2022/run11/ks_xp_positive_prior/` | Network SNR~54                                                                                |
| 5. | run12 - ks_positive_prior<br/>`env:kappa_bilby_20July22`<br/>Component in mass prior with sampling in `Mc`, `q` | Pv2 | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | Pv2 | Precessing spin injection and recovery | RUNNING | [overview.html](https://ldas-jobs.ligo-wa.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/ks_pv2_positive_prior//overview.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4July2022/run12/ks_pv2_positive_prior/` | Network SNR~54                                                                                |
| 6. | run12 - ks_positive_prior<br/>`env:kappa_bilby_20July22`<br/>Component in mass prior with sampling in `Mc`, `q` | XP | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | XP | Precessing spin injection and recovery | RUNNING | [overview.html](https://ldas-jobs.ligo-wa.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/ks_xp_positive_prior//overview.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4July2022/run12/ks_xp_positive_prior/` | Network SNR~54                                                                                |

## Table 3: Precessing spin injection, precessing spin recovery (Running)

* `env:kappa_bilby_4Jan2022`
* Spin parameter sets used:
  * set 2: `spin1x=0.1`, `spin1y=0.1`, `spin1z=0.6`, `spin2x=0.337`, `spin2y=0.337`, `spin2z=0.35`.

| S. No. | Run | injection waveform | injection settings | recovery waveform | config | Status | results | rundir | Comments |
|--------|-----|--------------------|--------------------|-------------------|--------|--------|---------------|--------|----------|
| 1. | run08 - bbh<br/>:heavy_check_mark: | Pv2 | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | Pv2 | Precessing spin injection and recovery | COMPLETE<br/>runtime ~ 2 days | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/bh_pv2/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/bh_pv2/` | Network SNR~54                                                                                        |
| 2. | run08 - ks | Pv2 | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | Pv2 | Precessing spin injection and recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/ks_pv2/home.html)<br/>[Comparison with bbh](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/comparison_pv2_bbh_ks/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/ks_pv2/` | Network SNR~54, `mchirp`, `chi_eff`, `chi_p`, `ks` recovered. Some other parameters not recovered.                                                                                        |
| 3. | run08 - bbh<br/>:heavy_check_mark: | XP | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | XP | Precessing spin injection and recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/bh_xp/home.html)<br/>[Comparison with Pv2](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/comparison_bbh_pv2_xp/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/bh_xp/` | Network SNR~54                                                                                        |
| 4. | run08 - ks<br/>:interrobang: | XP | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | XP | Precessing spin injection and recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/ks_xp/home.html)<br/>[Comparison with bbh](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/comparison_xp_bbh_ks/home.html)<br/>[Comparison with Pv2 run](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/comparison_ks_pv2_xp/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/ks_xp/` | Network SNR~54, `mchirp`, `chi_eff` and kappa not recovered.                                                                                        |
| 5. | run08 - ks_nact_30 | XP | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | XP | Precessing spin injection and recovery | COMPLETE<br/>runtime ~ 9.5 days | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/ks_xp_nact_30/home.html)<br/>[Comparison with Pv2](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/comparison_ks_pv2_xp_nact_30/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/ks_xp_nact_30/` | Network SNR~54, `nact=30`, `ks` borderline recovery, other parameters recovered.                                                |
| 6. | run08 - ks_nact_50 | XP | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | XP | Precessing spin injection and recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/ks_xp_nact_50/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/ks_xp_nact_50/` | Network SNR~54, `nact=50`, `ks` borderline recovery, other parameters recovered.                                                                           |
| 7. | run08 - ks_fmax_85<br/>:x: | Pv2 | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | Pv2 | Precessing spin injection and recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/ks_pv2_fmax_85/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/ks_pv2_fmax_85/` | Network SNR~54, `maximum-frequency=85`, parameters not recovered.                                              |
| 8. | run08 - ks_fmax_85<br/>:x: | XP | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | XP | Precessing spin injection and recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/ks_xp_fmax_85/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/ks_xp_fmax_85/` | Network SNR~54, `maximum-frequency=85`, parameters not recovered.                                              |
| 9. | run12 - ks<br/>`env:kappa_bilby_20July22`<br/>Component in mass prior with sampling in `Mc`, `q` | Pv2 | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | Pv2 | Precessing spin injection and recovery | RUNNING | [overview.html](https://ldas-jobs.ligo-wa.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/ks_pv2//overview.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4July2022/run12/ks_pv2/` | Network SNR~54                                                                                |
| 10. | run12 - ks<br/>`env:kappa_bilby_20July22`<br/>Component in mass prior with sampling in `Mc`, `q` | XP | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | XP | Precessing spin injection and recovery | RUNNING | [overview.html](https://ldas-jobs.ligo-wa.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/ks_xp//overview.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4July2022/run12/ks_xp/` | Network SNR~54                                                                                        |

## Table 2: Aligned spin injection, aligned spin recovery

* `env:kappa_bilby_4Jan2022`
* Spin parameter sets used:
  * set 3: `spin1x=0`, `spin1y=0`, `spin1z=0.6`, `spin2x=0`, `spin2y=0`, `spin2z=0.35`.

| S. No. | Run | injection waveform | injection settings | recovery waveform | config | Status | results | rundir | Comments |
|--------|-----|--------------------|--------------------|-------------------|--------|--------|---------------|--------|----------|
| 1. | run07 - bbh_aligned_spin | Pv2 | `iota=30 deg`, `chi_p=0.0`, `chi_eff=0.5` (spins set 3) | Pv2 | Aligned spin injection, aligned spin recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run07/bh_pv2_aligned_spin/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run07/bh_pv2_aligned_spin/` | Network SNR~53. Bimodal mass parameters (except `mchirp`), `chi_eff` recovered.                                                                                     |
| 2. | run07 - ks_aligned_spin | Pv2 | `iota=30 deg`, `chi_p=0.0`, `chi_eff=0.5` (spins set 3) | Pv2 | Aligned spin injection, precessing recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run07/ks_pv2_aligned_spin/home.html)<br/>[Comparison with bbh](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run07/comparison_pv2_aligned_spin_bbh_ks/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run07/ks_pv2_aligned_spin/` | Network SNR~53, spins not recovered.  `chi_eff` borderline recovery. Masses and `ks` recovered.                                                                                       |

## Table 1: Aligned spin injection, precessing recovery

* `env:kappa_bilby_4Jan2022`
* Spin parameter sets used:
  * set 3: `spin1x=0`, `spin1y=0`, `spin1z=0.6`, `spin2x=0`, `spin2y=0`, `spin2z=0.35`.

| S. No. | Run | injection waveform | injection settings | recovery waveform | config | Status | results | rundir | Comments |
|--------|-----|--------------------|--------------------|-------------------|--------|--------|---------------|--------|----------|
| 1. | run07 - bbh<br/>:heavy_check_mark: | Pv2 | `iota=30 deg`, `chi_p=0.0`, `chi_eff=0.5` (spins set 3) | Pv2 | Aligned spin injection, precessing recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run07/bh_pv2/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run07/bh_pv2/` | Network SNR~53. Parameters except `chi_p` recovered.                                                                                     |
| 2. | run07 - ks  | Pv2 | `iota=30 deg`, `chi_p=0.0`, `chi_eff=0.5` (spins set 3) | Pv2 | Aligned spin injection, precessing recovery | COMPLETE<br/> runtime ~ 3.2 days| [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run07/ks_pv2/home.html)<br/>[Comparison with bbh](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run07/comparison_pv2_bbh_ks/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run07/ks_pv2/` | Network SNR~53, spins not recovered. `ks` recovered.                                                                                         |