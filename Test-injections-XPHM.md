* Contact: divyajyoti.nln
* env used: /home/divyajyoti.nln/anaconda3/envs/kappa_bilby_4Jan2022
  * this env is a clone of the git branches:
  * <https://git.ligo.org/nv.krishnendu/lalsuite/-/tree/siqm_xp> for lal
  * <https://git.ligo.org/nv.krishnendu/bilby/-/commits/kappa_bilby_03May2021> for bilby
* Sampler: dynesty
* These are sanity checks for the new bug fix in XPHM waveform 

[[_TOC_]]

# m1=30, m2=20 (updated sampler settings)

* IFOs: H1, L1, V1
* Recovery prior on kappa: \[-500,500\]
* All injections are zero-noise
* Sampler settings: `nlive=2000`, `nact=10` unless stated otherwise.

## Table 3: Precessing spin injection, precessing spin recovery

* Spin parameter sets used:
  * set 2: `spin1x=0.1`, `spin1y=0.1`, `spin1z=0.6`, `spin2x=0.337`, `spin2y=0.337`, `spin2z=0.35`.

| S. No. | Run | injection waveform | injection settings | recovery waveform | config | Status | results | rundir | Comments |
|--------|-----|--------------------|--------------------|-------------------|--------|--------|---------------|--------|----------|
| 1. | run08 - bbh<br/>:heavy_check_mark: | Pv2 | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | Pv2 | Precessing spin injection and recovery | COMPLETE<br/>runtime ~ 2 days | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/bh_pv2/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/bh_pv2/` | Network SNR~54                                                                                        |
| 2. | run08 - ks | Pv2 | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | Pv2 | Precessing spin injection and recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/ks_pv2/home.html)<br/>[Comparison with bbh](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/comparison_pv2_bbh_ks/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/ks_pv2/` | Network SNR~54, `mchirp`, `chi_eff`, `chi_p`, `ks` recovered. Some other parameters not recovered.                                                                                        |
| 3. | run08 - bbh<br/>:heavy_check_mark: | XP | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | XP | Precessing spin injection and recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/bh_xp/home.html)<br/>[Comparison with Pv2](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/comparison_bbh_pv2_xp/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/bh_xp/` | Network SNR~54                                                                                        |
| 4. | run08 - ks<br/>:interrobang: | XP | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | XP | Precessing spin injection and recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/ks_xp/home.html)<br/>[Comparison with bbh](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/comparison_xp_bbh_ks/home.html)<br/>[Comparison with Pv2 run](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/comparison_ks_pv2_xp/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/ks_xp/` | Network SNR~54, `mchirp`, `chi_eff` and kappa not recovered.                                                                                        |
| 5. | run08 - ks_nact_30 | XP | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | XP | Precessing spin injection and recovery | RUNNING | [overview.html](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/ks_xp_nact_30/overview.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/ks_xp_nact_30/` | Network SNR~54, `nact=30`                                                                     |
| 6. | run08 - ks_nact_50 | XP | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | XP | Precessing spin injection and recovery | RUNNING | [overview.html](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/ks_xp_nact_50/overview.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/ks_xp_nact_50/` | Network SNR~54, `nact=50`                                                                           |

## Table 2: Aligned spin injection, aligned spin recovery

* Spin parameter sets used:
  * set 3: `spin1x=0`, `spin1y=0`, `spin1z=0.6`, `spin2x=0`, `spin2y=0`, `spin2z=0.35`.

| S. No. | Run | injection waveform | injection settings | recovery waveform | config | Status | results | rundir | Comments |
|--------|-----|--------------------|--------------------|-------------------|--------|--------|---------------|--------|----------|
| 1. | run07 - bbh_aligned_spin | Pv2 | `iota=30 deg`, `chi_p=0.0`, `chi_eff=0.5` (spins set 3) | Pv2 | Aligned spin injection, aligned spin recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run07/bh_pv2_aligned_spin/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run07/bh_pv2_aligned_spin/` | Network SNR~53. Bimodal mass parameters (except `mchirp`), `chi_eff` recovered.                                                                                     |
| 2. | run07 - ks_aligned_spin | Pv2 | `iota=30 deg`, `chi_p=0.0`, `chi_eff=0.5` (spins set 3) | Pv2 | Aligned spin injection, precessing recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run07/ks_pv2_aligned_spin/home.html)<br/>[Comparison with bbh](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run07/comparison_pv2_aligned_spin_bbh_ks/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run07/ks_pv2_aligned_spin/` | Network SNR~53, spins not recovered.  `chi_eff` borderline recovery. Masses and `ks` recovered.                                                                                       |

## Table 1: Aligned spin injection, precessing recovery

* Spin parameter sets used:
  * set 3: `spin1x=0`, `spin1y=0`, `spin1z=0.6`, `spin2x=0`, `spin2y=0`, `spin2z=0.35`.

| S. No. | Run | injection waveform | injection settings | recovery waveform | config | Status | results | rundir | Comments |
|--------|-----|--------------------|--------------------|-------------------|--------|--------|---------------|--------|----------|
| 1. | run07 - bbh<br/>:heavy_check_mark: | Pv2 | `iota=30 deg`, `chi_p=0.0`, `chi_eff=0.5` (spins set 3) | Pv2 | Aligned spin injection, precessing recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run07/bh_pv2/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run07/bh_pv2/` | Network SNR~53. Parameters except `chi_p` recovered.                                                                                     |
| 2. | run07 - ks  | Pv2 | `iota=30 deg`, `chi_p=0.0`, `chi_eff=0.5` (spins set 3) | Pv2 | Aligned spin injection, precessing recovery | COMPLETE<br/> runtime ~ 3.2 days| [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run07/ks_pv2/home.html)<br/>[Comparison with bbh](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run07/comparison_pv2_bbh_ks/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run07/ks_pv2/` | Network SNR~53, spins not recovered. `ks` recovered.                                                                                         |


# m1=30, m2=20 (`nlive=500`, `nact=5`)

* IFOs: H1, L1, V1
* Recovery prior on kappa: \[-500,500\]
* All injections are zero-noise
* Comparison pages between different waveforms:
  * run04: 
    * [BBH run comparison Pv2, XP, XPHM](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/comparison_bbh_pv2_xp_xphm/home.html)
    * [ks run comparison Pv2, XP, XPHM](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/comparison_ks_pv2_xp_xphm/home.html)
    * [BBH run comparison PhenomHM, XHM, XPHM](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/comparison_bbh_hm_xhm_xphm/home.html)
    * [ks run comparison PhenomHM, XHM, XPHM](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/comparison_ks_hm_xhm_xphm/home.html)
    * [BBH run comparison XP, XHM, XPHM](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/comparison_bbh_xp_xhm_xphm/home.html)
    * [ks run comparison XP, XHM, XPHM](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/comparison_ks_xp_xhm_xphm/home.html)

## Table 4: HM aligned spin injection, HM aligned spin recovery

* Spin parameter sets used:
  * set 3: `spin1x=0`, `spin1y=0`, `spin1z=0.6`, `spin2x=0`, `spin2y=0`, `spin2z=0.35`.

| S. No. | Run | injection waveform | injection settings | recovery waveform | config | Status | results | rundir | Comments |
|--------|-----|--------------------|--------------------|-------------------|--------|--------|---------------|--------|----------|
| 1. | run04 - bbh<br/>:heavy_check_mark: | PhenomHM | `iota=30 deg`, `chi_p=0.0`, `chi_eff=0.5` (spins set 3) | PhenomHM | HM aligned spin injection, HM aligned spin recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/bh_hm/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/bh_hm/` | Network SNR~54                                                                                        |
| 2. | run04 - ks<br/>:heavy_check_mark: | PhenomHM | `iota=30 deg`, `chi_p=0.0`, `chi_eff=0.5` (spins set 3) | PhenomHM | HM aligned spin injection, HM aligned spin recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/ks_hm/home.html)<br/>[Comparison with bbh](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/comparison_hm_bbh_ks/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/ks_hm/` | Network SNR~54                                                                                        |
| 3. | run04 - bbh<br/>:heavy_check_mark: | XHM | `iota=30 deg`, `chi_p=0.0`, `chi_eff=0.5` (spins set 3) | XHM | HM aligned spin injection, HM aligned spin recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/bh_xhm/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/bh_xhm/` | Network SNR~54                                                                                        |
| 4. | run04 - ks  | XHM | `iota=30 deg`, `chi_p=0.0`, `chi_eff=0.5` (spins set 3) | XHM | HM aligned spin injection, HM aligned spin recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/ks_xhm/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/ks_xhm/` | Network SNR~54, chi_eff, mchirp, kappa recovered near the edge.                                                                                        |


## Table 3: Aligned spin injection, precessing recovery

* Spin parameter sets used:
  * set 3: `spin1x=0`, `spin1y=0`, `spin1z=0.6`, `spin2x=0`, `spin2y=0`, `spin2z=0.35`.

| S. No. | Run | injection waveform | injection settings | recovery waveform | config | Status | results | rundir | Comments |
|--------|-----|--------------------|--------------------|-------------------|--------|--------|---------------|--------|----------|
| 1. | run04 - bbh | Pv2 | `iota=30 deg`, `chi_p=0.0`, `chi_eff=0.5` (spins set 3) | Pv2 | Aligned spin injection, precessing recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/bh_pv2/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/bh_pv2/` | Network SNR~53, mass parameters (except `mchirp`) not recovered, `chi_p` not recovered.                                                                                        |
| 2. | run04 - ks  | Pv2 | `iota=30 deg`, `chi_p=0.0`, `chi_eff=0.5` (spins set 3) | Pv2 | Aligned spin injection, precessing recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/ks_pv2/home.html)<br/>[Comparison with bbh](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/comparison_pv2_bbh_ks/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/ks_pv2/` | Network SNR~53, mass and spin parameters (except `mchirp`) not recovered. `ks` recovered.                                                                                         |
| 3. | run04 - bbh<br/>:heavy_check_mark: | XP | `iota=30 deg`, `chi_p=0.0`, `chi_eff=0.5` (spins set 3) | XP | Aligned spin injection, precessing recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/bh_xp/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/bh_xp/` | Network SNR~53                                                                                        |
| 4. | run04 - ks<br/>:interrobang: | XP | `iota=30 deg`, `chi_p=0.0`, `chi_eff=0.5` (spins set 3) | XP | Aligned spin injection, precessing recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/ks_xp/home.html)<br/>[Comparison with bbh](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/comparison_xp_bbh_ks/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/ks_xp/` | Network SNR~53, kappa posterior very tightly constrained, excluding 0 at 90%.                                                                                        |

## Table 2: HM aligned spin injection, HM precessing recovery

* Spin parameter sets used:
  * set 3: `spin1x=0`, `spin1y=0`, `spin1z=0.6`, `spin2x=0`, `spin2y=0`, `spin2z=0.35`.

| S. No. | Run | injection waveform | injection settings | recovery waveform | config | Status | results | rundir | Comments |
|--------|-----|--------------------|--------------------|-------------------|--------|--------|---------------|--------|----------|
| 1. | run04 - bbh<br/>:heavy_check_mark: | XPHM | `iota=30 deg`, `chi_p=0.0`, `chi_eff=0.5` (spins set 3) | XPHM | HM - aligned spin injection, HM - precessing recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/bh_xphm/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/bh_xphm/` | Network SNR~54, posteriors well converged.                                                                                        |
| 2. | run04 - ks<br/>:interrobang: | XPHM | `iota=30 deg`, `chi_p=0.0`, `chi_eff=0.5` (spins set 3) | XPHM | HM - aligned spin injection, HM - precessing recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/ks_xphm/home.html)<br/>[Comparison with bbh](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/comparison_xphm_bbh_ks/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run04/ks_xphm/` | Network SNR~54, mass and spin posteriors are shifted, kappa posterior is very tightly constrained, excluding 0 at 90%.    |

## Table 1: HM precessing injection, HM precessing recovery

* Spin parameter sets used:
  * set 1: `spin1x=0.1`, `spin1y=0.1`, `spin1z=1/6`, `spin2x=0.337`, `spin2y=0.337`, `spin2z=0.25`.
  * set 2: `spin1x=0.1`, `spin1y=0.1`, `spin1z=0.6`, `spin2x=0.337`, `spin2y=0.337`, `spin2z=0.35`.
  * set 4: `spin1x=0.08`, `spin1y=0.06`, `spin1z=0.7`, `spin2x=0.1`, `spin2y=0.1`, `spin2z=0.7`.

| S. No. | Run | injection waveform | injection settings | recovery waveform | config | Status | results | rundir | Comments |
|--------|-----|--------------------|--------------------|-------------------|--------|--------|---------------|--------|----------|
| 1. | run_01 - BBH<br/>:heavy_check_mark:  | XPHM | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.2` (spins set 1) | XPHM | HM - precessing injection, HM - precessing recovery | COMPLETE.<br/>Runtime: 19 hrs. | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run01/bh_xphm/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run01_02/test_bh_xphm/run01` | Network SNR~30, m_chirp, chi_eff, chi_p, dL, posteriors converged. Other posteriors jittery.          |
| 2. | run_01 - ks  | XPHM | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.2` (spins set 1) | XPHM | HM - precessing injection, HM - precessing recovery | COMPLETE.<br/>Runtime: 27 hrs. | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run01/ks_xphm/home.html)<br/>[Comparison with bbh](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run01/comparison_bbh_ks/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run01_02/test_ks_xphm/run01` | Network SNR~30, m_chirp, chi_eff, chi_p, dL, posteriors converged. Other posteriors jittery. kappa_s not constrained at all.                                                               |
| 3. | run_02 - BBH<br/>:heavy_check_mark: | XPHM | `iota=0`, `chi_p=0.3`, `chi_eff=0.2` (spins set 1) | XPHM | HM - precessing injection, HM - precessing recovery | COMPLETE. | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run02/bh_xphm/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run01_02/test_bh_xphm/run02` | Network SNR~34, m_chirp, chi_eff, chi_p, dL, posteriors converged. Other posteriors jittery.  |
| 4. | run_02 - ks<br/>:heavy_check_mark: | XPHM | `iota=0`, `chi_p=0.3`, `chi_eff=0.2` (spins set 1) | XPHM | HM - precessing injection, HM - precessing recovery | COMPLETE. | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run02/ks_xphm/home.html)<br/>[Comparison with bbh](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run02/comparison_bbh_ks/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run01_02/test_ks_xphm/run02` | Network SNR~34, m_chirp, chi_eff, chi_p, dL, kappa_s posteriors converged. Other posteriors jittery.                                                                                      |
| 5. | run03 - bbh<br/>:heavy_check_mark: | XPHM | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | XPHM | HM - precessing injection, HM - precessing recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run03/bh_xphm/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run03/bh_xphm/` | Network SNR~55, Posteriors well converged.                                                            |
| 6. | run03 - ks<br/>:interrobang: | XPHM | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | XPHM | HM - precessing injection, HM - precessing recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run03/ks_xphm/home.html)<br/>[Comparison with bbh](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run03/comparison_bbh_ks/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run03/ks_xphm/` | Network SNR~55, mass and spin posteriors are shifted, kappa posterior is very tightly constrained, excluding 0 at 90%.                                                                           |
| 7. | run05 - bbh<br/>:heavy_check_mark: | XPHM | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | XPHM | HM - precessing injection, HM - precessing recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run05/bh_xphm/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run05/bh_xphm/` | Network SNR~100, posteriors look good.                                                                                        |
| 8. | run05 - ks<br/>:interrobang: | XPHM | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | XPHM | HM - precessing injection, HM - precessing recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run05/ks_xphm/home.html)<br/>[Comparison with bbh](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run05/comparison_bbh_ks/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run05/ks_xphm/` | Network SNR~100, mass and spin posteriors shifted. kappa not recovering 0.                                                                                       |
| 9. | run06 - bbh<br/>:heavy_check_mark: | XPHM | `iota=30 deg`, `chi_p=0.1`, `chi_eff=0.7` (spins set 4) | XPHM | HM - precessing injection, HM - precessing recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run06/bh_xphm/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run06/bh_xphm/` | Network SNR~104, posteriors look good.                                                                                        |
| 10. | run06 - ks<br/>:heavy_check_mark: | XPHM | `iota=30 deg`, `chi_p=0.1`, `chi_eff=0.7` (spins set 4) | XPHM | HM - precessing injection, HM - precessing recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run06/ks_xphm/home.html)<br/>[Comparison with bbh](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run06/comparison_bbh_ks/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run06/ks_xphm/` | Network SNR~104, posteriors look satisfactory. 0 recovered in kappa posterior.                                                                                       |