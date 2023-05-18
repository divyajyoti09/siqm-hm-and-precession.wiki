* Contact: divyajyoti.nln
* Brief summary of the last investigation is [here](https://git.ligo.org/divyajyoti.nln/siqm-hm-and-precession/-/wikis/Test-injections-XPHM/Brief-Summary#summary)
* envs used:
  * LHO: /home/divyajyoti.nln/.conda/envs/kappa_bilby_20July22
    * nickname used in tables: `env:kappa_bilby_20July22`
    * this env is a clone of the git branches:
    * https://git.ligo.org/nv.krishnendu/lalsuite/-/tree/siqm_xp for lal (this was updated in July 2022)
    * https://git.ligo.org/nv.krishnendu/bilby/-/tree/kappa_bilby_13June22_rebase for bilby
  * LHO: /home/divyajyoti.nln/.conda/envs/kappa_bilby_9Nov22
    * nickname used in tables: `env:kappa_bilby_9Nov22`
    * this env is a clone of the git branches:
    * https://git.ligo.org/nv.krishnendu/bilby/-/tree/kappa_bilby_13June22_rebase for bilby
    * LAL is installed by default when installing `gw_requirements.txt` by bilby.
  * CIT: /home/divyajyoti.nln/anaconda3/envs/kappa_bilby_2Mar23_xp
    * nickname used in tables: `env:kappa_bilby_2Mar23_xp`
    * this env is a clone of the git branches:
    * https://git.ligo.org/nv.krishnendu/lalsuite/-/tree/siqm_xp for lal (this was updated in July 2022)
    * https://git.ligo.org/nv.krishnendu/bilby/-/tree/kappa_bilby_13June22_rebase for bilby
* Sampler: dynesty
* These are sanity checks for the new bug fix in XPHM waveform
* Symbols and their meanings:
  * :white_check_mark: The runs are fine.
  * :hourglass_flowing_sand: Running
  * :warning: Kappa posterior is fine but some other parameters need further investigation
  * :interrobang: Needs serious investigation

[[_TOC_]]

# waveform sanity (XP/XPHM with Pv2) checks so far

| S. No. | Type | details | link to the results page | Final remarks |
|--------|------|---------|--------------------------|---------------|
| 1 | Waveform plots: precessing |  | [link](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/waveforms/) | results look fine |
| 2 | Aligned-spin inj and rec | Masses (30+20); |  |  |
| 3 | Precessing-spin inj and rec | Masses (30+20); | [Comparison-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/comparison_ks_pv2_xp/home.html) |  |
| 4 | Precessing-spin inj and rec (only positive kappa) | Masses (30+20); | [Comparison-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/comparison_ks_positive_prior_pv2_xp/home.html) |  |
| 5 | Aligned-spin inj and rec; f_isco | Masses (10+5) |  |  |
| 6 | Precessing-spin inj and rec; f_isco | Masses (10+5) |  |  |

# Comparisons between old installation in CIT and new installation in LHO:

* old installation in CIT:
  * location: `/home/divyajyoti.nln/anaconda3/envs/kappa_bilby_4Jan2022`
  * bilby installed from: https://git.ligo.org/nv.krishnendu/bilby/-/tree/kappa_bilby_03May2021
  * lal installed from: https://git.ligo.org/nv.krishnendu/lalsuite/-/tree/siqm_xp (commit a900445f20c231895173c86e80aa0bfd50ad29b2)
* new installation in LHO:
  * location: `/home/divyajyoti.nln/.conda/envs/kappa_bilby_20July22`
  * bilby installed from: https://git.ligo.org/nv.krishnendu/bilby/-/tree/kappa_bilby_13June22_rebase
  * lal installed from: https://git.ligo.org/nv.krishnendu/lalsuite/-/tree/siqm_xp (latest commit)

## Table 2: Exactly same runs

| S. No. | Run type | Old run<br>(CIT) | CIT run dir | New run<br>(LHO) | LHO run dir | Comparison page | Remarks |
|--------|----------|------------------|-------------|------------------|-------------|-----------------|---------|
| 1.<br>:white_check_mark: | bh_pv2 | run08 | `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/bh_pv2` | run13 | `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/bh_pv2` | [Comparison-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/compare_envs_kappa_bilby_4Jan2022_20July22/run08_run13/bh_pv2/home.html) | Masses and spins are largely consistent. [Full remarks](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/compare_envs_kappa_bilby_4Jan2022_20July22/run08_run13/bh_pv2/remarks.txt) |
| 2.<br>:warning: | ks_pv2 | run08 | `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/ks_pv2` | run13 | `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/ks_pv2` | [Comparison-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/compare_envs_kappa_bilby_4Jan2022_20July22/run08_run13/ks_pv2/home.html) | \* chi_eff posterior is significantly shifted for LHO run<br>\* kappa posteriors are consistent and 0 is well within 90% bounds. [Full remarks](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/compare_envs_kappa_bilby_4Jan2022_20July22/run08_run13/ks_pv2/remarks.txt) |
| 3.<br>:white_check_mark: | bh_xp | run08 | `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/bh_xp` | run13 | `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/bh_xp` | [Comparison-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/compare_envs_kappa_bilby_4Jan2022_20July22/run08_run13/bh_xp/home.html) | Masses and spins consistent, values recovered. |
| 4.<br>:interrobang: | ks_xp | run08 | `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/ks_xp_nact_30` | run13 | `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/ks_xp` | [Comparison-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/compare_envs_kappa_bilby_4Jan2022_20July22/run08_run13/ks_xp/home.html) | Mass, spins, and kappa posteriors are consistent but kappa=0 is borderline recovery. |

* [Comparison of ks_pv2_run08 CIT bilby run with ks_pv2_lal_run13 LHO run](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/compare_envs_kappa_bilby_4Jan2022_20July22/run08_run13/ks_pv2_run08_bilby_run13_lal/home.html) :warning:
  * Remarks: LAL posteriors are jittery because only 3 chains completed successfully but are centered around the injection values.
  * `chirp_mass` for both runs matches but the other mass posteriors are shifted considerably for Bilby run.
  * Spin posteriors are largely consistent, especially `chi_eff` and `chi_p`
  * kappa posteriors are consistent with 0 within 90%
* [Comparison of ks_pv2_run13 LHO with the corresponding lal run on LHO](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/comparison_ks_pv2_bilby_lal/home.html) :warning:
  * `chirp_mass` for both runs is largely consistent but the other mass posteriors are shifted considerably for Bilby run.
  * Spin posteriors for Bilby are shifted away from the injection values (and also from LAL posteriors)
  * kappa posteriors are consistent with 0 within 90%

## Table 1: Same runs but different mass priors

| S. No. | Run type | Old run<br>(CIT) | CIT run dir | New run<br>(LHO) | LHO run dir | Comparison page | Remarks |
|--------|----------|------------------|-------------|------------------|-------------|-----------------|---------|
| 1.<br>:white_check_mark: | bh_pv2 | run08 | `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/bh_pv2` | run12 | `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/bh_pv2` | [Comparison-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/compare_envs_kappa_bilby_4Jan2022_20July22/run08_run12/bh_pv2/home.html) | Mass and spin posteriors are largely consistent |
| 2.<br>:interrobang: | ks_pv2 | run08 | `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/ks_pv2` | run12 | `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/ks_pv2` | [Comparison-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/compare_envs_kappa_bilby_4Jan2022_20July22/run08_run12/ks_pv2/home.html) | Masses are largely consistent but most spin parameters are not. kappa posterior is shifted for LHO away from 0. |
| 3.<br>:white_check_mark: | bh_xp | run08 | `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/bh_xp` | run12 | `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/bh_xp` | [Comparison-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/compare_envs_kappa_bilby_4Jan2022_20July22/run08_run12/bh_xp/home.html) | Mass and spin posteriors are matching. |
| 4.<br>:warning: | ks_xp | run08 | `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4Jan2022_env/run08/ks_xp_nact_30` | run12 | `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/ks_xp` | [Comparison-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/compare_envs_kappa_bilby_4Jan2022_20July22/run08_run12/ks_xp/home.html) | Masses, spins, and kappa posteriors are matching perfectly but 0 is near the border in kappa posterior. |

# m1=30, m2=20

* IFOs: H1, L1, V1
* Recovery prior on kappa: \[-500,500\] unless stated otherwise
* All injections are zero-noise
* Sampler settings: `nlive=2000`, `nact=10` unless stated otherwise.

## Table 7: Aligned spin injection, aligned spin recovery

* envs:
  * `kappa_bilby_20July22`
  * `kappa_bilby_2Mar23_xp`
* Spin parameter sets used:
  * set 3: `spin1x=0`, `spin1y=0`, `spin1z=0.6`, `spin2x=0`, `spin2y=0`, `spin2z=0.35`.

<table>
<tr>
<th>S. No.</th>
<th>Run</th>
<th>injection waveform</th>
<th>injection settings</th>
<th>recovery waveform</th>
<th>config</th>
<th>Status</th>
<th>results</th>
<th>rundir</th>
<th>Comments</th>
</tr>
<tr>
<td>

1\.<br>:white_check_mark:
</td>
<td>

run18 - bbh_aligned_spin<br>`kappa_bilby_20July22`
</td>
<td>Pv2</td>
<td>

`iota=30 deg`, `chi_p=0.0`, `chi_eff=0.5` (spins set 3)
</td>
<td>Pv2</td>
<td>Aligned spin injection, aligned spin recovery</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run18/bh_pv2_aligned_spin/home.html)
</td>
<td>

LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run18/bh_pv2_aligned_spin/`
</td>
<td>

Network SNR<span dir="">\~</span>53.
</td>
</tr>
<tr>
<td>

2\.<br>:x:
</td>
<td>

run18 - ks_aligned_spin<br>`kappa_bilby_20July22`
</td>
<td>Pv2</td>
<td>

`iota=30 deg`, `chi_p=0.0`, `chi_eff=0.5` (spins set 3)
</td>
<td>Pv2</td>
<td>Aligned spin injection, aligned spin recovery</td>
<td>FAILED</td>
<td>

</td>
<td>

LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run18/ks_pv2_aligned_spin/`
</td>
<td>

`EOF error: Ran out of input`
</td>
</tr>
<tr>
<td>

3\.<br>:x:
</td>
<td>

run18 - bbh_aligned_spin<br>`kappa_bilby_20July22`
</td>
<td>XP</td>
<td>

`iota=30 deg`, `chi_p=0.0`, `chi_eff=0.5` (spins set 3)
</td>
<td>XP</td>
<td>Aligned spin injection, aligned spin recovery</td>
<td>FAILED</td>
<td>

</td>
<td>

LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run18/bh_xp_aligned_spin/`
</td>
<td>

`EOF error: Ran out of input`
</td>
</tr>
<tr>
<td>

4\.<br>:x:
</td>
<td>

run18 - ks_aligned_spin<br>`kappa_bilby_20July22`
</td>
<td>XP</td>
<td>

`iota=30 deg`, `chi_p=0.0`, `chi_eff=0.5` (spins set 3)
</td>
<td>XP</td>
<td>Aligned spin injection, aligned spin recovery</td>
<td>FAILED</td>
<td>

</td>
<td>

LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run18/ks_xp_aligned_spin/`
</td>
<td>

`EOF error: Ran out of input`
</td>
</tr>
<tr>
<td>

5\.

:warning:
</td>
<td>

run19 - ks_aligned_spin<br>`kappa_bilby_2Mar23_xp`
</td>
<td>Pv2</td>
<td>

`iota=30 deg`, `chi_p=0.0`, `chi_eff=0.5` (spins set 3)
</td>
<td>Pv2</td>
<td>Aligned spin injection, aligned spin recovery</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run19/ks_pv2_aligned_spin/home.html)

[Comparison with BBH](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run19/comparison_pv2_bbh_ks/home.html)
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run19/ks_pv2_aligned_spin/`
</td>
<td>Only chirp mass recovered among masses, chi_eff has bimodality.</td>
</tr>
<tr>
<td>

6\.

:white_check_mark:
</td>
<td>

run19 - bh_aligned_spin<br>`kappa_bilby_2Mar23_xp`
</td>
<td>XP</td>
<td>

`iota=30 deg`, `chi_p=0.0`, `chi_eff=0.5` (spins set 3)
</td>
<td>XP</td>
<td>Aligned spin injection, aligned spin recovery</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run19/bh_xp_aligned_spin/home.html)

[Comparison with Pv2](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run19/comparison_bbh_aligned_spin_pv2_xp/home.html)
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run19/bh_xp_aligned_spin/`
</td>
<td>

</td>
</tr>
<tr>
<td>

7\.

:white_check_mark:
</td>
<td>

run19 - ks_aligned_spin<br>`kappa_bilby_2Mar23_xp`
</td>
<td>XP</td>
<td>

`iota=30 deg`, `chi_p=0.0`, `chi_eff=0.5` (spins set 3)
</td>
<td>XP</td>
<td>Aligned spin injection, aligned spin recovery</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run19/ks_xp_aligned_spin/home.html)

[Comparison with BBH](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run19/comparison_xp_bbh_ks/home.html)

[Comparison with Pv2](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run19/comparison_ks_aligned_spin_pv2_xp/home.html)
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run19/ks_xp_aligned_spin/`
</td>
<td>

</td>
</tr>
</table>

## Table 6: Negative precessing spin injection

* envs:
  * LHO: `kappa_bilby_20July22`
  * CIT: `kappa_bilby_2Mar23_xp`
* Spin parameter sets used:
  * set 4: `spin1x=-0.1`, `spin1y=-0.1`, `spin1z=-0.6`, `spin2x=-0.337`, `spin2y=-0.337`, `spin2z=-0.35`.
* Component in mass prior with sampling in `Mc`, `q` (unless stated otherwise)

<table>
<tr>
<th>S. No.</th>
<th>Run</th>
<th>injection waveform</th>
<th>injection settings</th>
<th>recovery waveform</th>
<th>config</th>
<th>Status</th>
<th>results</th>
<th>rundir</th>
<th>Comments</th>
</tr>
<tr>
<td>1.</td>
<td>

run17 - ks

`kappa_bilby_20July22`
</td>
<td>XP</td>
<td>

`iota=30 deg`, `chi_p=0.3`, `chi_eff=-0.5` (spins set 4)
</td>
<td>XP</td>
<td>Precessing spin injection and recovery</td>
<td>COMPLETE with 2 chains</td>
<td>

[Results](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run17/ks_xp/home.html)
</td>
<td>

LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run17/ks_xp/`
</td>
<td>

</td>
</tr>
<tr>
<td>2.</td>
<td>

run17 - ks

`kappa_bilby_20July22`
</td>
<td>XPHM</td>
<td>

`iota=30 deg`, `chi_p=0.3`, `chi_eff=-0.5` (spins set 4)
</td>
<td>XPHM</td>
<td>HM Precessing spin injection and recovery</td>
<td>Ran out of memory</td>
<td>

[overview.html](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run17/ks_xphm/overview.html)
</td>
<td>

LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run17/ks_xphm/`
</td>
<td>

</td>
</tr>
<tr>
<td>3.</td>
<td>

run20 - bbh

:interrobang:
</td>
<td>Pv2</td>
<td>

`iota=30 deg`, `chi_p=0.3`, `chi_eff=-0.5` (spins set 4)
</td>
<td>Pv2</td>
<td>Precessing spin injection and recovery</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run20/bh_pv2/home.html)
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run20/bh_pv2`
</td>
<td>

Bimodalities in masses and spins. chirp mass not recovered. Maybe because of low `nact=10` , because `nact=30` run shows better results.
</td>
</tr>
<tr>
<td>4.</td>
<td>

run20 - ks

:white_check_mark:
</td>
<td>Pv2</td>
<td>

`iota=30 deg`, `chi_p=0.3`, `chi_eff=-0.5` (spins set 4)
</td>
<td>Pv2</td>
<td>Precessing spin injection and recovery</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run20/ks_pv2/home.html)

[Comparison with BBH](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run20/comparison_pv2_bbh_ks/home.html)

[Comparison with bh_pv2_nact_30](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run20/comparison_pv2_bbh_nact_30_ks/home.html)
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run20/ks_pv2`
</td>
<td>All parameters recovered well.</td>
</tr>
<tr>
<td>5.</td>
<td>

run20 - bbh

:white_check_mark:
</td>
<td>XP</td>
<td>

`iota=30 deg`, `chi_p=0.3`, `chi_eff=-0.5` (spins set 4)
</td>
<td>XP</td>
<td>Precessing spin injection and recovery</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run20/bh_xp/home.html)

[Comparison with Pv2](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run20/comparison_bbh_pv2_xp/home.html)
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run20/bh_xp`
</td>
<td>Most all parameters recovered.</td>
</tr>
<tr>
<td>6.</td>
<td>

run20 - ks

:warning:
</td>
<td>XP</td>
<td>

`iota=30 deg`, `chi_p=0.3`, `chi_eff=-0.5` (spins set 4)
</td>
<td>XP</td>
<td>Precessing spin injection and recovery</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run20/ks_xp/home.html)

[Comparison with Pv2](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run20/comparison_ks_pv2_xp/home.html)

[Comparison with BBH](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run20/comparison_xp_bbh_ks/home.html)
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run20/ks_xp`
</td>
<td>chirp mass, total mass, chi_eff not recovered. kappa posterior entirely in positive side, sharply peaked at 0.</td>
</tr>
<tr>
<td>7.</td>
<td>

run20 - bbh

:white_check_mark:
</td>
<td>XPHM</td>
<td>

`iota=30 deg`, `chi_p=0.3`, `chi_eff=-0.5` (spins set 4)
</td>
<td>XPHM</td>
<td>HM Precessing spin injection and recovery</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run20/bh_xphm/home.html)
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run20/bh_xphm`
</td>
<td>All parameters recovered well.</td>
</tr>
<tr>
<td>8.</td>
<td>

run20 - ks

:warning:
</td>
<td>XPHM</td>
<td>

`iota=30 deg`, `chi_p=0.3`, `chi_eff=-0.5` (spins set 4)
</td>
<td>XPHM</td>
<td>HM Precessing spin injection and recovery</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run20/ks_xphm/home.html)

[Comparison with BBH](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run20/comparison_xphm_bbh_ks/home.html)
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run20/ks_xphm`
</td>
<td>chirp mass, total mass not recovered. Needs further investigation.</td>
</tr>
<tr>
<td>9.</td>
<td>

run20 - bh (nact=30)

:white_check_mark:
</td>
<td>Pv2</td>
<td>

`iota=30 deg`, `chi_p=0.3`, `chi_eff=-0.5` (spins set 4)
</td>
<td>Pv2</td>
<td>Precessing spin injection and recovery</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run20/bh_pv2_nact_30/home.html)
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_2Mar23_xp/run20/bh_pv2_nact_30`
</td>
<td>Bi/trimodalities in some posteriors but injection values are recovered.</td>
</tr>
</table>

## Table 5: Precessing spin injection, precessing spin recovery (env: kappa_bilby_9Nov22)

* `env:kappa_bilby_9Nov22`
* Spin parameter sets used:
  * set 2: `spin1x=0.1`, `spin1y=0.1`, `spin1z=0.6`, `spin2x=0.337`, `spin2y=0.337`, `spin2z=0.35`.
* Component in mass prior with sampling in `Mc`, `q` (unless stated otherwise)

| S. No. | Run | injection waveform | injection settings | recovery waveform | config | Status | results | rundir | Comments |
|--------|-----|--------------------|--------------------|-------------------|--------|--------|---------|--------|----------|
| 1. | run15 - bbh | Pv2 | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | Pv2 | Precessing spin injection and recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_9Nov22/run15/bh_pv2/home.html)<br>[Comparison with run13 (kappa_bilby_20July22_env)](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/compare_envs_kappa_bilby_20July22_9Nov22/run13_run15/bh_pv2/home.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_9Nov22/run15/bh_pv2/` |  |
| 2. | run15 - default bbh | Pv2 | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | Pv2 | Precessing spin injection and recovery | COMPLETE | \* [Results-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_9Nov22/run15/default_bh_pv2/home.html)<br>\* [Comparison with run13 (kappa_bilby_20July22_env)](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/compare_envs_kappa_bilby_20July22_9Nov22/run13_run15/default_bh_pv2/home.html)<br>\* [Comparison with `lal_siqm` model](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_9Nov22/run15/comparison_pv2_bbh_default_bbh/home.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_9Nov22/run15/default_bh_pv2/` |  |
| 3. | run15 - ks | Pv2 | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | Pv2 | Precessing spin injection and recovery | COMPLETE | \* [Results-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_9Nov22/run15/ks_pv2/home.html)<br>\* [Comparison with run13 (kappa_bilby_20July22_env)](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/compare_envs_kappa_bilby_20July22_9Nov22/run13_run15/ks_pv2/home.html)<br>\* [Comparison with bbh](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_9Nov22/run15/comparison_pv2_bbh_ks/home.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_9Nov22/run15/ks_pv2/` |  |

## Table 4: HM, Precessing spin injection, HM, precessing spin recovery

* `env:kappa_bilby_20July22`
* Spin parameter sets used:
  * set 2: `spin1x=0.1`, `spin1y=0.1`, `spin1z=0.6`, `spin2x=0.337`, `spin2y=0.337`, `spin2z=0.35`.
* Component in mass prior with sampling in `Mc`, `q` (unless stated otherwise)

| S. No. | Run | injection waveform | injection settings | recovery waveform | config | Status | results | rundir | Comments |
|--------|-----|--------------------|--------------------|-------------------|--------|--------|---------|--------|----------|
| 1.<br>:white_check_mark: | run13 - bbh | XPHM | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | XPHM | HM, Precessing spin injection and recovery, Uniform in `chirp_mass` and `q` | COMPLETE | \* [Results-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/bh_xphm/home.html)<br>\* [Comparison with XP](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/comparison_bbh_xp_xphm/home.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/bh_xphm/` | Network SNR<span dir="">\~</span>34 |
| 2.<br>:white_check_mark: | run13 - default bbh | XPHM | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | XPHM | HM, Precessing spin injection and recovery, Uniform in `chirp_mass` and `q` | COMPLETE | \* [Results-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/default_bh_xphm/home.html)<br>\* [Comparison with `lal_siqm` model](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/comparison_xphm_bbh_default_bbh/home.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/default_bh_xphm/` | Network SNR<span dir="">\~</span>34 |
| 3.<br>:warning: | run13 - ks | XPHM | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | XPHM | HM, Precessing spin injection and recovery, Uniform in `chirp_mass` and `q` | COMPLETE | \* [Results-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/ks_xp/home.html)<br>\* [Comparison with XP](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/comparison_ks_xp_xphm/home.html)<br>\* [Comparison with XP and Pv2](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/comparison_ks_pv2_xp_xphm/home.html)<br>\* [Comparison with BBH](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/comparison_xphm_bbh_ks/home.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/ks_xp/` | Largely in agreement with XP run. Kappa is recovered at the borderline. |

## Table 3: Non-spinning injection and recovery

* `env:kappa_bilby_20July22`

| S. No. | Run | injection waveform | injection settings | recovery waveform | config | Status | results | rundir | Comments |
|--------|-----|--------------------|--------------------|-------------------|--------|--------|---------|--------|----------|
| 1.<br>:white_check_mark: | run14 - bbh | Pv2 | `iota=30 deg` | Pv2 | Non-spinning injection and recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run14/bh_pv2/home.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4July2022/run14/bh_pv2/` |  |
| 2.<br>:white_check_mark: | run14 - default bbh | Pv2 | `iota=30 deg` | Pv2 | Non-spinning injection and recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run14/default_bh_pv2/home.html)<br>[Comparison with `lal_siqm` model BBH run](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run14/comparison_pv2_bbh_default_bbh/home.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4July2022/run14/default_bh_pv2/` |  |

## Table 2: Precessing spin injection, precessing spin recovery, positive prior on `ks`

* `env:kappa_bilby_20July22`
* Prior on `ks`: \[0, 500\]
* Spin parameter sets used:
  * set 2: `spin1x=0.1`, `spin1y=0.1`, `spin1z=0.6`, `spin2x=0.337`, `spin2y=0.337`, `spin2z=0.35`.

| S. No. | Run | injection waveform | injection settings | recovery waveform | config | Status | results | rundir | Comments |
|--------|-----|--------------------|--------------------|-------------------|--------|--------|---------|--------|----------|
| 1.<br>:ballot_box_with_check: | run12 - ks_positive_prior | Pv2 | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | Pv2 | Precessing spin injection and recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/ks_pv2_positive_prior/home.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4July2022/run12/ks_pv2_positive_prior/` | Bimodalities in masses, trace plots indicate problem in convergence. `mchirp` and `chi_eff` recovered on border. ks crowded around zero. Network SNR<span dir="">\~</span>54 |
| 2. | run12 - ks_positive_prior | XP | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | XP | Precessing spin injection and recovery | COMPELTE | [Results-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/ks_xp_positive_prior/home.html)<br>[Comparison with Pv2](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/comparison_ks_positive_prior_pv2_xp/home.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_4July2022/run12/ks_xp_positive_prior/` | Network SNR<span dir="">\~</span>54 |

## Table 1: Precessing spin injection, precessing spin recovery (env: kappa_bilby_20July22)

* `env:kappa_bilby_20July22`
* Spin parameter sets used:
  * set 2: `spin1x=0.1`, `spin1y=0.1`, `spin1z=0.6`, `spin2x=0.337`, `spin2y=0.337`, `spin2z=0.35`.
* Component in mass prior with sampling in `Mc`, `q` (unless stated otherwise)

| S. No. | Run | injection waveform | injection settings | recovery waveform | config | Status | results | rundir | Comments |
|--------|-----|--------------------|--------------------|-------------------|--------|--------|---------|--------|----------|
| 1.<br>:white_check_mark: | run12 - bbh | Pv2 | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | Pv2 | Precessing spin injection and recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/bh_pv2/home.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/bh_pv2/` | All parameters recovered well. SNR <span dir="">\~</span> 54. |
| 2. | run12 - ks | Pv2 | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | Pv2 | Precessing spin injection and recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/ks_pv2/home.html)<br>[Comparison with BBH](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/comparison_pv2_bbh_ks/home.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/ks_pv2/` | `chi_eff` not recovered, kappa recovery on border. SNR <span dir="">\~</span> 54. |
| 3.<br>:white_check_mark: | run12 - bbh | XP | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | XP | Precessing spin injection and recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/bh_xp/home.html)<br>[Comparison with Pv2](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/comparison_bbh_pv2_xp/home.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/bh_xp/` | All parameters recovered. Consistent with bh_pv2. `chi_eff` and `mchirp` posteriors for Pv2 are tighter than XP. |
| 4.<br>:ballot_box_with_check: | run12 - ks | XP | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | XP | Precessing spin injection and recovery | COMPLETE | [Results-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/ks_xp/home.html)<br>[Comparison with BBH](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/comparison_xp_bbh_ks/home.html)<br>[Comparison with Pv2](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/comparison_ks_pv2_xp/home.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/ks_xp/` | All parameters recovered, kappa on border. Comparison with Pv2: kappa posterior tighter, `chi_eff` wider. `chi_eff` is peaking at the same value as Pv2 but because of wider width, it is recovering the injection. SNR <span dir="">\~</span> 54 |
| 5. | run13 - ks_lal | Pv2 | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | Pv2 | LALInference run, Precessing spin injection and recovery, Uniform in `chirp_mass` and `q` | COMPLETE (only 3 chains were successful) | [Summary-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/ks_pv2_lal/home.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/ks_pv2_lal/` | Posteriors are jittery but it could be because of low number of samples. kappa=0 recovered very well. |
| 6. | run13 - bbh | Pv2 | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | Pv2 | Precessing spin injection and recovery, Uniform in `chirp_mass` and `q` | COMPLETE | [Results-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/bh_pv2/home.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/bh_pv2/` | Network SNR<span dir="">\~</span>34, most all posteriors are fine, m1, m2 have bimodalities, injections values recovered. |
| 7. | run13 - ks | Pv2 | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | Pv2 | Precessing spin injection and recovery, Uniform in `chirp_mass` and `q` | COMPLETE | [Results-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/ks_pv2/home.html)<br>[Comparison with BBH](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/comparison_pv2_bbh_ks/home.html)<br>[Comparison with run12](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/compare_run_12_13/ks_pv2/home.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/ks_pv2/` |  |
| 8. | run13 - bbh | XP | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | XP | Precessing spin injection and recovery, Uniform in `chirp_mass` and `q` | COMPLETE | [Results-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/bh_xp/home.html)<br>[Comparison with Pv2](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/comparison_bbh_pv2_xp/home.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/bh_xp/` | Network SNR<span dir="">\~</span>34, most all posteriors are fine, injections values recovered. |
| 9. | run13 - ks | XP | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2) | XP | Precessing spin injection and recovery, Uniform in `chirp_mass` and `q` | COMPLETE | [Results-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/ks_xp/home.html)<br>[Comparison with BBH](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/comparison_xp_bbh_ks/home.html)<br>[Comparison with Pv2](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/comparison_ks_pv2_xp/home.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/ks_xp/` | Network SNR<span dir="">\~</span>34, most all posteriors are fine, m1, m2 have bimodalities, injections values recovered but 0 is just included on the border, kappa posterior almost entirely in the negative prior space. |
| 10.<br>:white_check_mark: | run13 - default bbh | Pv2 | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2), <br>Using the default `lal_binary_black_hole` model | Pv2 | Precessing spin injection and recovery, Uniform in `chirp_mass` and `q` | COMPLETE | [Results-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/default_bh_pv2/home.html)<br>[Comparison with `lal_siqm` model bbh run](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/comparison_pv2_bbh_default_bbh/home.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/default_bh_pv2/` | Network SNR<span dir="">\~</span>54, most all posteriors are fine, injections values recovered. |
| 11.<br>:white_check_mark: | run13 - default bbh | XP | `iota=30 deg`, `chi_p=0.3`, `chi_eff=0.5` (spins set 2), <br>Using the default `lal_binary_black_hole` model | XP | Precessing spin injection and recovery, Uniform in `chirp_mass` and `q` | COMPLETE | \* [Results-page](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/default_bh_xp/home.html)<br>\* [Comparison with `lal_siqm` model bbh run](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/comparison_xp_bbh_default_bbh/home.html) \* <br>[Comparison with default_bh_pv2](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/comparison_default_bbh_pv2_xp/home.html) | LHO: `/home/divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/default_bh_xp/` | Network SNR<span dir="">\~</span>54, most all posteriors are fine, injections values recovered. Results consistent with Pv2. |

