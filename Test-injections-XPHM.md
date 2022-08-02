

* Contact: divyajyoti.nln
* envs used: 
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
| 1      | Waveform plots: precessing | | [link](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/waveform_plots/)| results look fine                                                                         |
| 2      | Aligned-spin inj and rec | Masses (30+20); | | XP needs to be done                 |
| 3      | Precessing-spin inj and rec | Masses (30+20); | [Comparison-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/comparison_ks_pv2_xp_nact_50/home.html) | Mismatches between Pv2 and XP, spin and `ks` posteriors are shifted for XP. <br> BBH matches well <br> tried different sampler settings(? we start investigating)                                                                                |
| 4      | Precessing-spin inj and rec (only positive kappa) | Masses (30+20); | [Comparison-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/comparison_ks_positive_prior_pv2_xp/home.html) | Largely consistent, `ks` posterior for XP is tighter than Pv2 posterior.                                                                           |
| 5      | Aligned-spin inj and rec; f_isco | Masses (10+5)| | |
| 6      | Precessing-spin inj and rec; f_isco |Masses (10+5)| [Comparison-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run10/comparison_ks_fmax_290_pv2_xp/home.html) | Largely consistent, time posteriors are slightly shifted from the injection values for both the runs but in opposite directions. |

# m1=30, m2=20

* IFOs: H1, L1, V1
* Recovery prior on kappa: \[-500,500\] unless stated otherwise
* All injections are zero-noise
* Sampler settings: `nlive=2000`, `nact=10` unless stated otherwise.

## Table 2: Precessing spin injection, precessing spin recovery, positive prior on `ks`

* `env:kappa_bilby_20July22`
* Prior on `ks`: \[0, 500\]
* Spin parameter sets used:
  * set 2: `spin1x=0.1`, `spin1y=0.1`, `spin1z=0.6`, `spin2x=0.337`, `spin2y=0.337`, `spin2z=0.35`.

| S. No. | Run | injection waveform | injection settings | recovery waveform | config | Status | results | rundir | Comments |
|--------|-----|--------------------|--------------------|-------------------|--------|--------|---------------|--------|----------|
| 1. | run12 - ks_positive_prior<br/>`env:kappa_bilby_20July22`<br/>Component in mass prior with sampling in `Mc`, `q` | Pv2 | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | Pv2 | Precessing spin injection and recovery | RUNNING | [overview.html](https://ldas-jobs.ligo-wa.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/ks_pv2_positive_prior//overview.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4July2022/run12/ks_pv2_positive_prior/` | Network SNR~54                                                                                |
| 2. | run12 - ks_positive_prior<br/>`env:kappa_bilby_20July22`<br/>Component in mass prior with sampling in `Mc`, `q` | XP | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | XP | Precessing spin injection and recovery | RUNNING | [overview.html](https://ldas-jobs.ligo-wa.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/ks_xp_positive_prior//overview.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4July2022/run12/ks_xp_positive_prior/` | Network SNR~54                                                                                |

## Table 1: Precessing spin injection, precessing spin recovery (Running)

* `env:kappa_bilby_20July22`
* Spin parameter sets used:
  * set 2: `spin1x=0.1`, `spin1y=0.1`, `spin1z=0.6`, `spin2x=0.337`, `spin2y=0.337`, `spin2z=0.35`.

| S. No. | Run | injection waveform | injection settings | recovery waveform | config | Status | results | rundir | Comments |
|--------|-----|--------------------|--------------------|-------------------|--------|--------|---------------|--------|----------|
| 1. | run12 - ks<br/>`env:kappa_bilby_20July22`<br/>Component in mass prior with sampling in `Mc`, `q` | Pv2 | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | Pv2 | Precessing spin injection and recovery | RUNNING | [overview.html](https://ldas-jobs.ligo-wa.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/ks_pv2//overview.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4July2022/run12/ks_pv2/` | Network SNR~54                                                                                |
| 2. | run12 - ks<br/>`env:kappa_bilby_20July22`<br/>Component in mass prior with sampling in `Mc`, `q` | XP | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | XP | Precessing spin injection and recovery | RUNNING | [overview.html](https://ldas-jobs.ligo-wa.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/ks_xp//overview.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4July2022/run12/ks_xp/` | Network SNR~54                                                                                        |