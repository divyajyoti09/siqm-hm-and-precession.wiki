[[_TOC_]]

## Table 7: m1=60, m2=40 (test runs for bug fix in XP and XPHM, old)

* env used: /home/divyajyoti.nln/.conda/envs/kappa_bilby_10Jun2021_xp
* Sampler: dynesty
* IFOs: H1, L1, V1
* Contact: divyajyoti.nln
* Recovery prior on kappa: \[-500,500\]
* All injections are zero-noise, test runs have nlive=500, nact=5

| Run | injection waveform | recovery waveform | config | Status | results | rundir | Comments |
|-----|--------------------|-------------------|--------|--------|---------|--------|----------|
| Test run BBH - run_04 | XP | XP | [config](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_04/test_bh_xp/config/test_bh_xp_04_data0_0-0_analysis_H1L1V1_dynesty_merge_config.ini) non-precessing injection, precessing recovery | COMPLETED | [Summary-pages](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_04/test_bh_xp/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_04/test_bh_xp` | Network SNR~57, this is a sanity check for the new bug fix in XP waveform |
| Test run kappa_sym - run_04 | XP | XP | [config](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_04/test_ks_xp/config/test_ks_xp_04_data0_0-0_analysis_H1L1V1_dynesty_merge_config.ini) non-precessing injection, precessing recovery | COMPLETED | [Summary-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_04/test_ks_xp/home.html), [comparison-page-with-bbh](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_04/comparison_pages/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_04/test_ks_xp` | Network SNR<span dir="">\~</span>57, this is a sanity check for the new bug fix in XP waveform |
| Test run BBH - run_05 | XPHM | XPHM | HM, precessing injection and recovery | COMPLETE | [home.html](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_05/test_bh_xphm/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_05/test_bh_xphm` | Network SNR<span dir="">\~</span>57, this is a sanity check for the new bug fix in XPHM waveform |
| Test run kappa_sym - run_05 | XPHM | XPHM | HM, precessing injection and precessing recovery | COMPLETE | [home.html](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_05/test_ks_xphm/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_05/test_ks_xphm` | Network SNR<span dir="">\~</span>57, this is a sanity check for the new bug fix in XPHM waveform |

## Table 6: m1=60, m2=40

* Sampler: dynesty
* IFOs: H1, L1, V1
* Contact: divyajyoti.nln
* Recovery prior on kappa: \[-500,500\]
* All injections are zero-noise, nlive=1000, nact=10 

| Run | injection waveform | recovery waveform | config | Status | results | rundir | Comments | 
|-----|--------------------|-------------------|--------|--------|---------|--------|---------| 
| BBH - run_04 | XPHM | XPHM | [config](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_04/bh_xphm/config/bh_xphm_04_data0_0-0_analysis_H1L1V1_dynesty_merge_config.ini) non-precessing, HM injection, precessing recovery | COMPLETED | [Summary-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_04/bh_xphm/home.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_04/bh_xphm` | Network SNR~58          | 
| kappa_sym - run_04 | XPHM | XPHM | non-precessing, HM injection, precessing recovery | ABORTED | [overview.html](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_04/ks_sym_xphm/overview.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_04/ks_sym_xphm` | Network SNR~58 | 
| kappa_sym - run_04 | Pv2 | Pv2 | [config](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_04/ks_sym_pv2/config/ks_sym_pv2_04_data0_0-0_analysis_H1L1V1_dynesty_merge_config.ini) non-precessing injection, precessing recovery | COMPLETED | [Summary-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_04/ks_sym_pv2/home.html) | LHO: /home/divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_04/ks_sym_pv2 | Network SNR~58    | 
| BBH - run_05 | XPHM | XPHM | HM, precessing injection and recovery | ABORTED | [overview.html](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_05/bh_xphm/overview.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_05/bh_xphm` | Network SNR~58 | 
| kappa_sym - run_05 | XPHM | XPHM | HM, precessing injection and recovery | ABORTED | [overview.html](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_05/ks_sym_xphm/overview.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_05/ks_sym_xphm` | Status: Aborted, Network SNR~58 | 
| kappa_sym - run_05 | Pv2 | Pv2 | [config](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_05/ks_sym_pv2/config/ks_sym_pv2_05_data0_0-0_analysis_H1L1V1_dynesty_merge_config.ini) Precessing injection and recovery | COMPLETED | [Summary-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_05/ks_sym_pv2/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_05/ks_sym_pv2` | Network SNR~58 | 
| kappa_sym - run_05 | Pv3 | Pv3 | Precessing injection and recovery | COMPLETE | [home.html](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_05/ks_sym_pv3/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_05/ks_sym_pv3` | Network SNR~58 | 
| kappa_sym - run_05 | Pv3HM | Pv3HM | HM, precessing injection and recovery | ABORTED | [overview.html](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_05/ks_sym_pv3hm/home.html) | CIT: `/home/divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_05/ks_sym_pv3hm` | Network SNR~58 |

## Table 5: m1=60, m2=40 (Faulty priors)

* Sampler: dynesty
* IFOs: H1, L1, V1
* Contact: divyajyoti.nln
* Recovery prior on kappa: \[-500,500\]
* All injections are zero-noise, nlive=1000 

| Run | injection waveform | recovery waveform | No. of injections | config | results | rundir | Comments | 
|-----|--------------------|-------------------|-------------------|--------|---------|--------|----------| 
| BBH - run_01 | XPHM | XPHM | 1 | [config](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_01/bh_xphm/config/bh_xphm_01_data0_0-0_analysis_H1L1V1_dynesty_merge_config.ini) `nact=10`, 0 incl, non-precessing injection, precessing recovery | [Summary-pages](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_01/bh_xphm/home.html) | LHO: /home/divyajyoti.nln/SIQM_HM/run_bilby_m1_20_m2_10/bh_xphm | Network SNR~138                  | 
| BBH - run_01 | XPHM | XPHM | 1 | `nact=50`, 0 incl, non-precessing injection, precessing recovery | [overview.html](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_01/bh_xphm_nact_50/overview.html) | LHO: /home/divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_01/bh_xphm_nact_50 | Status: running, Network SNR~138 | 
| BBH - run_02 | XPHM | XPHM | 1 | [config](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_02/bh_xphm/config/bh_xphm_02_data0_0-0_analysis_H1L1V1_dynesty_merge_config.ini) `nact=10`, 30 incl, aligned-spin injection and recovery | [Summary-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_02/bh_xphm/home.html) | CIT: /home/divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_02/bh_xphm | Network SNR~138    | 
| BBH - run_03 bbh model | XPHM | XPHM | 1 | `nact=10`, 30 incl, non-precessing injection, precessing recovery | [overview.html](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_03/bh_xphm_lal_bbh/overview.html) | LHO: /home/divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_03/bh_xphm_lal_bbh | Status: running, Network SNR~138 | 
| BBH - run_03 siqm model | XPHM | XPHM | 1 | `nact=10`, 30 incl, non-precessing injection, precessing recovery | [overview.html](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_03/bh_xphm_lal_siqm/overview.html) | LHO: /home/divyajyoti.nln/SIQM_HM/run_bilby_m1_60_m2_40/run_03/bh_xphm_lal_siqm | Status: running, Network SNR~138 |

## Table 4: GW190412 real event run (Aborted due to low priority)

* Sampler: dynesty
* IFOs: L1, H1, V1
* Contact: divyajyoti.nln
* PE run directory CIT: /home/daniel.williams/events/O3/o3a/run_directories/S190412a/ProdF2
* [Base config file](https://git.ligo.org/pe/O3/S190412m/-/blob/master/C01_offline/ProdF2.ini) 

| Run | waveform | config | status | results | rundir | Comments | 
|-----|----------|--------|--------|---------|--------|----------| 
| BBH | PhenomHM | Not yet published on html | ABORTED | [overview.html](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_gw190412/run_01/bh_hm/overview.html) | LHO: /home/divyajyoti.nln/SIQM_HM/run_gw190412/run_01/bh_hm | | 
| kappa_sym | PhenomHM | Not yet published on html | ABORTED | [overview.html](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_gw190412/run_01/ks_sym_hm/overview.html) | LHO: /home/divyajyoti.nln/SIQM_HM/run_gw190412/run_01/ks_sym_hm | | 
| BBH | PhenomXP | Not yet published on html | ABORTED | [overview.html](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_gw190412/run_01/bh_xp/overview.html) | LHO: /home/divyajyoti.nln/SIQM_HM/run_gw190412/run_01/bh_xp | | 
| kappa_sym | PhenomXP | Not yet published on html | ABORTED | [overview.html](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_gw190412/run_01/ks_sym_xp/overview.html) | LHO: /home/divyajyoti.nln/SIQM_HM/run_gw190412/run_01/ks_sym_xp | | 
| BBH | PhenomXPHM | Not yet published on html | ABORTED | [overview.html](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_gw190412/run_01/bh_xphm/overview.html) | LHO: /home/divyajyoti.nln/SIQM_HM/run_gw190412/run_01/bh_xphm | Pipelines aborted due to error in distance-marginalization | 
| kappa_sym | PhenomXPHM | Not yet published on html | KILLED | [overview.html](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_gw190412/run_01/ks_sym_xphm/overview.html) | LHO: /home/divyajyoti.nln/SIQM_HM/run_gw190412/run_01/ks_sym_xphm | Pipelines aborted due to error in distance-marginalization |

## Table 3: GW190412-like systems (Faulty priors)

* Sampler: dynesty
* IFOs: H1, L1, V1
* Contact: divyajyoti.nln
* Recovery prior on kappa: \[-500,500\]
* All injections are zero-noise, with precession
* Network SNR~100 

| Param(s) | injection waveform | recovery waveform | No. of injections | config | results | rundir | Comments | 
|----------|--------------------|-------------------|-------------------|--------|---------|--------|----------| 
| BBH | XPHM | XPHM | 1 | [config](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_gw190412_like/bh_xphm/config/bh_xphm_data0_0-0_analysis_H1L1V1_dynesty_merge_config.ini) | [Summary-pages](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_gw190412_like/bh_xphm/home.html) | CIT: /home/divyajyoti.nln/SIQM_HM/run_bilby_gw190412_like/bh_xphm | | 
| kappa_sym | Pv2 | Pv2 | 1 | [config](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_gw190412_like/ks_sym_pv2/config/ks_sym_pv2_data0_0-0_analysis_H1L1V1_dynesty_merge_config.ini) | [Summary-pages](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_gw190412_like/ks_sym_pv2/home.html) | CIT: /home/divyajyoti.nln/SIQM_HM/run_bilby_gw190412_like/ks_sym_pv2 | | 
| kappa_sym | XPHM | XPHM | 1 | [config](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_gw190412_like/ks_sym_xphm/config/ks_sym_xphm_data0_0-0_analysis_H1L1V1_dynesty_merge_config.ini) | [Summary-pages](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_gw190412_like/ks_sym_xphm/home.html) | CIT: /home/divyajyoti.nln/SIQM_HM/run_bilby_gw190412_like/ks_sym_xphm | |

Comparison pages:

* [bh_xphm - kappa_xphm](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_gw190412_like/comparison_pages/bh_xphm-kappa_xphm/html/Comparison.html)
* [kappa_pv2 - kappa_xphm](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_gw190412_like/comparison_pages/kappa_pv2-kappa_xphm/html/Comparison.html)

## Table 2: m1=20, m2=10 (Faulty priors)

* Sampler: dynesty
* IFOs: H1, L1, V1
* Contact: divyajyoti.nln
* Recovery prior on kappa: \[-500,500\]
* All injections are zero-noise 

| Run | injection waveform | recovery waveform | No. of injections | config | results | rundir | Comments | 
|-----|--------------------|-------------------|-------------------|--------|---------|--------|----------| 
| BBH - run_01 | XPHM | XPHM | 1 | [config](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_20_m2_10/bh_xphm/config/bh_xphm_data0_0-0_analysis_H1L1V1_dynesty_merge_config.ini) nlive=1000, nact=10, no precession | [Summary-pages](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_20_m2_10/bh_xphm/home.html) | CIT: /home/divyajyoti.nln/SIQM_HM/run_bilby_m1_20_m2_10/bh_xphm | Network SNR~100                  | 
| kappa_sym - run_01 | Pv2 | Pv2 | 1 | [config](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_20_m2_10/ks_sym_pv2/config/ks_sym_pv2_data0_0-0_analysis_H1L1V1_dynesty_merge_config.ini) nlive=1000, nact=10, no precession | [Summary-pages](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_20_m2_10/ks_sym_pv2/home.html) | CIT: /home/divyajyoti.nln/SIQM_HM/run_bilby_m1_20_m2_10/ks_sym_pv2 | Network SNR~100          | 
| kappa_sym - run_01 | XPHM | XPHM | 1 | [config](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_20_m2_10/ks_sym_xphm/config/ks_sym_xphm_data0_0-0_analysis_H1L1V1_dynesty_merge_config.ini) nlive=1000, nact=10, no precession | [Summary-pages](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_20_m2_10/ks_sym_xphm/home.html) | CIT: /home/divyajyoti.nln/SIQM_HM/run_bilby_m1_20_m2_10/ks_sym_xphm | Network SNR~100         | 
| BBH - run_02 | XPHM | XPHM | 1 | [config](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_20_m2_10/run_02/bh_xphm/config/bh_xphm_data0_0-0_analysis_H1L1V1_dynesty_merge_config.ini) nlive=1000, nact=10, with precession | [Summary-pages](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_20_m2_10/run_02/bh_xphm/home.html) | LHO: /home/divyajyoti.nln/SIQM_HM/run_bilby_m1_20_m2_10/run_02/bh_xphm | Network SNR~40            | 
| kappa_sym - run_02 | Pv2 | Pv2 | 1 | [config](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_20_m2_10/run_02/ks_sym_pv2/config/ks_sym_pv2_data0_0-0_analysis_H1L1V1_dynesty_merge_config.ini) nlive=1000, nact=10, with precession | [Summary-pages](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_20_m2_10/run_02/ks_sym_pv2/home.html) | LHO: /home/divyajyoti.nln/SIQM_HM/run_bilby_m1_20_m2_10/run_02/ks_sym_pv2 | Network SNR~40    | 
| kappa_sym - run_02 | XPHM | XPHM | 1 | [config](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_20_m2_10/run_02/ks_sym_xphm/config/ks_sym_xphm_data0_0-0_analysis_H1L1V1_dynesty_merge_config.ini) nlive=1000, nact=10, with precession | [Summary-pages](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_20_m2_10/run_02/ks_sym_xphm/home.html) | LHO: /home/divyajyoti.nln/SIQM_HM/run_bilby_m1_20_m2_10/run_02/ks_sym_xphm | Network SNR~40   | 
| BBH - run_03 | XPHM | XPHM | 1 | [config](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_20_m2_10/run_03/bh_xphm/config/bh_xphm_data0_0-0_analysis_H1L1V1_dynesty_merge_config.ini) nlive=2000, nact=20, no precession | [Summary-pages](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_20_m2_10/run_03/bh_xphm/home.html) | LHO: /home/divyajyoti.nln/SIQM_HM/run_bilby_m1_20_m2_10/run_03/bh_xphm | Network SNR~40            | 
| kappa_sym - run_03 | Pv2 | Pv2 | 1 | nlive=2000, nact=20, no precession | [mid-run results](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_20_m2_10/run_03/ks_sym_pv2/home.html) (from 2 pipelines) | LHO: /home/divyajyoti.nln/SIQM_HM/run_bilby_m1_20_m2_10/run_03/ks_sym_pv2 | Status: Got aborted due to errors, Network SNR~40 | 
| kappa_sym - run_03 | XPHM | XPHM | 1 | [config](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_20_m2_10/run_03/ks_sym_xphm/config/ks_sym_xphm_data0_0-0_analysis_H1L1V1_dynesty_merge_config.ini) nlive=2000, nact=20, no precession | [mid-run result](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/run_bilby_m1_20_m2_10/run_03/ks_sym_xphm/home.html) (from 3 pipelines) | Status: KILLED LHO: /home/divyajyoti.nln/SIQM_HM/run_bilby_m1_20_m2_10/run_03/ks_sym_xphm | Network SNR~40 |

## Table 1: Test Injection Runs

* Sampler: dynesty
* IFOs: H1, L1, V1
* Contact: divyajyoti.nln
* Recovery prior on kappa: \[-500,500\] 

| Run no. | Param(s) | injection waveform | recovery waveform | No. of injections | config | results | rundir | Comments | 
|---------|----------|--------------------|-------------------|-------------------|--------|---------|--------|----------| 
| 1. | BBH | PhenomHM | PhenomHM | 1 | [config](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run/config/bbh_injection_file_data0_0_analysis_H1L1V1_dynesty_merge_config.ini) | [Summary-pages](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run/home.html) | CIT: /home/divyajyoti.nln/SIQM_HM/test_run/bbh_injection_file | gaussian-noise | 
| 2. | BBH | PhenomHM | PhenomHM | 3 | [config-files](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run/inj2/config/) | [Summary-pages](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run/inj2/home.html) | CIT: /home/divyajyoti.nln/SIQM_HM/test_run/inj2/bbh_injection | gaussian-noise, 1 injection was killed because it was stuck | 
| 3. | BBH | PhenomHM | PhenomHM | 3 | [config](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run/inj3/config/bbh_injection_data0_0_analysis_H1L1V1_dynesty_merge_config.ini) | [Summary-pages](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run/inj3/home.html) | CIT: /home/divyajyoti.nln/SIQM_HM/test_run/inj3/bbh_injection | gaussian-noise, 2 injections were killed because of errors | 
| 4. | kappa_s | PhenomD | PhenomD | 3 | [config](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run/inj4/config/bbh_injection_data1_0_analysis_H1L1V1_dynesty_merge_config.ini) | [Summary-pages](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run/inj4/home.html) | CIT: /home/divyajyoti.nln/SIQM_HM/test_run/inj4/bbh_injection | gaussian-noise, 2 injections were killed because of errors | 
| 5. | kappa_s | PhenomHM | PhenomHM | 1 | [config](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run/inj5/config/bbh_injection_data0_0-0_analysis_H1L1V1_dynesty_merge_config.ini) | [Summary-pages](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run/inj5/home.html) | CIT: /home/divyajyoti.nln/SIQM_HM/test_run/inj5/bbh_injection_A | Total 4 pipelines: 1 pipeline had to be killed since it was stuck. Results are from the other 3 pipelines | 
| 6. | kappa_s | PhenomXHM | PhenomXHM | 1 | [config](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run/ks_sym_xhm/config/bbh_injection_data0_0-0_analysis_H1L1V1_dynesty_merge_config.ini) | [Summary-pages](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run/ks_sym_xhm/home.html) | CIT: /home/divyajyoti.nln/SIQM_HM/test_run/ks_sym_xhm/bbh_injection | Total 4 pipelines: 1 pipeline had to be killed since it was stuck. Results are from the other 3 pipelines | 
| 7. | kappa_s | PhenomXPHM | PhenomXPHM | 1 | [config](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run/ks_sym_xphm/config/bbh_injection_data0_0-0_analysis_H1L1V1_dynesty_merge_config.ini) | [Summary-pages](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run/ks_sym_xphm/home.html) | CIT: /home/divyajyoti.nln/SIQM_HM/test_run/ks_sym_xphm/bbh_injection | |

Note: Injections are zero-noise unless mentioned otherwise in the comments