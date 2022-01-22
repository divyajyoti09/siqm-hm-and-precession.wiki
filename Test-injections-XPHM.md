[[_TOC_]]

## Table 1: m1=30, m2=20 (test runs for bug fix in XPHM)

* env used: /home/divyajyoti.nln/anaconda3/envs/kappa_bilby_4Jan2022
  * this env is a clone of the git branches:
  * <https://git.ligo.org/nv.krishnendu/lalsuite/-/tree/siqm_xp> for lal
  * <https://git.ligo.org/nv.krishnendu/bilby/-/commits/kappa_bilby_03May2021> for bilby
* Sampler: dynesty
* IFOs: H1, L1, V1
* Contact: divyajyoti.nln
* Recovery prior on kappa: \[-500,500\]
* All injections are zero-noise, test runs have nlive=500, nact=5
* These are sanity checks for the new bug fix in XPHM waveform 

| Run | injection waveform | injection settings | recovery waveform | config | Status | results | rundir | Comments |
|-----|--------------------|--------------------|-------------------|--------|--------|---------------|--------|----------|
| run_01 - BBH<br/>:heavy_check_mark:  | XPHM | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.2` | XPHM | HM - precessing injection, HM - precessing recovery | COMPLETE.<br/>Runtime: 19 hrs. | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run01/bh_xphm/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run01_02/test_bh_xphm/run01` | Network SNR~30, m_chirp, chi_eff, chi_p, dL, posteriors converged. Other posteriors jittery.          |
| run_01 - ks  | XPHM | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.2` | XPHM | HM - precessing injection, HM - precessing recovery | COMPLETE.<br/>Runtime: 27 hrs. | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run01/ks_xphm/home.html)<br/>[Comparison with bbh](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run01/comparison_bbh_ks/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run01_02/test_ks_xphm/run01` | Network SNR~30, m_chirp, chi_eff, chi_p, dL, posteriors converged. Other posteriors jittery. kappa_s not constrained at all.                                                               |
| run_02 - BBH<br/>:heavy_check_mark: | XPHM | `iota=0`, `chi_p=0.3`, `chi_eff=0.2` | XPHM | HM - precessing injection, HM - precessing recovery | COMPLETE. | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run02/bh_xphm/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run01_02/test_bh_xphm/run02` | Network SNR~34, m_chirp, chi_eff, chi_p, dL, posteriors converged. Other posteriors jittery.  |
| run_02 - ks<br/>:heavy_check_mark: | XPHM | `iota=0`, `chi_p=0.3`, `chi_eff=0.2` | XPHM | HM - precessing injection, HM - precessing recovery | COMPLETE. | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run02/ks_xphm/home.html)<br/>[Comparison with bbh](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run02/comparison_bbh_ks/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run01_02/test_ks_xphm/run02` | Network SNR~34, m_chirp, chi_eff, chi_p, dL, kappa_s posteriors converged. Other posteriors jittery.                                                                                      |
| run03 - bbh<br/>:heavy_check_mark: | XPHM | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` | XPHM | HM - precessing injection, HM - precessing recovery | Running | [Results-page](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run03/bh_xphm/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run03/bh_xphm/` | Network SNR~55, Posteriors well converged.                                                            |
| run03 - ks  | XPHM | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` | XPHM | HM - precessing injection, HM - precessing recovery | Running | [overview](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run03/ks_xphm/overview.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run03/ks_xphm/` | Network SNR~55 |