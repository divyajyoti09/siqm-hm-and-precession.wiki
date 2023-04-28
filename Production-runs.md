[[_TOC_]]

This is a dedicated page to perform various analyses to see the measurability of spin-induced quadrupole moment parameters for BBH signals with higher modes and spin-induced orbital precession present.

Symbols used:

:100: : Run complete

:white_check_mark: : Posteriors are acceptable

:interrobang: : Needs investigation

:warning: : Has some feature

:railway_car: : Prior railing, or railing against a value.

envs used:

* CIT: /home/divyajyoti.nln/anaconda3/envs/kappa_bilby_2Mar23_xp
  * nickname used in tables: `env:kappa_bilby_2Mar23_xp`
  * this env is a clone of the git branches:
  * https://git.ligo.org/nv.krishnendu/lalsuite/-/tree/siqm_xp for lal (this was updated in July 2022)
  * https://git.ligo.org/nv.krishnendu/bilby/-/tree/kappa_bilby_13June22_rebase for bilby

# Set 1: Inclination$`=30^o, \chi_{eff}=0.5, \chi_p=0.3`$

* Spin parameter set used:
  * set 2: `spin1x=0.1`, `spin1y=0.1`, `spin1z=0.6`, `spin2x=0.337`, `spin2y=0.337`, `spin2z=0.35`

## Total mass = 30, Fixed SNR=40

### Table 3: XPHM injection and recovery (Uniform prior on mchirp and q)

<table>
<tr>
<th>Configuration</th>
<th>Run type</th>
<th>Results</th>
<th>LDG cluster location</th>
<th>More investigation needed or not</th>
<th>Any other comments</th>
</tr>
<tr>
<td>

q=1

:100: :railway_car:
</td>
<td>BBH</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run01/inj_xphm_rec_bh_xphm/home.html)<br>16-18 days

[Comparison with inj_xphm_rec_xp](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run01/comparison_bbh_inj_xphm_rec_xp_xphm/home.html)
</td>
<td>

\-CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run01/inj_xphm_rec_bh_xphm`
</td>
<td>

</td>
<td>Prior railing in m1, m2, M. All other parameters recovered. Comparison: matching mostly.</td>
</tr>
<tr>
<td>

q=1

:100: :interrobang:
</td>
<td>

$`\kappa_s`$
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run01/inj_xphm_rec_ks_xphm/home.html)<br>23-26 days
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run01/inj_xphm_rec_ks_xphm`
</td>
<td>Yes. It might be because of mass parameters.</td>
<td>

$`\delta\kappa_s=0`$not recovered.
</td>
</tr>
<tr>
<td>

q=3

:100: :white_check_mark:
</td>
<td>BBH</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run01/inj_xphm_rec_bh_xphm/home.html)<br>23-26 days
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run01/inj_xphm_rec_bh_xphm`
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>q=3</td>
<td>

$`\kappa_s`$
</td>
<td>

[overview.html](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run01/inj_xphm_rec_ks_xphm/overview.html)<br>RUNNING on CIT pcdev1
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run01/inj_xphm_rec_ks_xphm`
</td>
<td>

</td>
<td>

</td>
</tr>
<tr>
<td>q=5</td>
<td>BBH</td>
<td>

[overview.html](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run01/inj_xphm_rec_bh_xphm/overview.html)<br>RUNNING on CIT pcdev6
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run01/inj_xphm_rec_bh_xphm`
</td>
<td>

</td>
<td>

</td>
</tr>
<tr>
<td>q=5</td>
<td>

$`\kappa_s`$
</td>
<td>

[overview.html](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run01/inj_xphm_rec_ks_xphm/overview.html)<br>RUNNING on CIT pcdev6
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run01/inj_xphm_rec_ks_xphm`
</td>
<td>

</td>
<td>

</td>
</tr>
</table>

### Table 2: XPHM injection, XP recovery (Uniform prior on mchirp and q)

<table>
<tr>
<th>Configuration</th>
<th>Run type</th>
<th>Results</th>
<th>LDG cluster location</th>
<th>More investigation needed or not</th>
<th>Any other comments</th>
</tr>
<tr>
<td>

q=1

:100: :railway_car:
</td>
<td>BBH</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run01/inj_xphm_rec_bh_xp/home.html)
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run01/inj_xphm_rec_bh_xp`
</td>
<td>

Yes, injection lines for $`\chi_{eff}`$ and $`\chi_p`$ are not correct.
</td>
<td>Total mass has prior railing.</td>
</tr>
<tr>
<td>

q=1

:100: :interrobang:
</td>
<td>

$`\kappa_s`$
</td>
<td>

[Result-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run01/inj_xphm_rec_ks_xp/home.html)<br>10-13 days

[Comparison with BBH](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run01/comparison_inj_xphm_rec_xp_bbh_ks/home.html)
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run01/inj_xphm_rec_ks_xp`
</td>
<td>

Yes, $`\kappa_s=0 `$not recovered. Rest all parameters recovered.
</td>
<td>

Comparsion with BBH: $`\chi_{eff}`$ , chirp_mass shifted.
</td>
</tr>
<tr>
<td>

q=3

:100: :white_check_mark:
</td>
<td>BBH</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run01/inj_xphm_rec_bh_xp/home.html)<br>13-15 days
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run01/inj_xphm_rec_bh_xp`
</td>
<td>No</td>
<td>All parameters recovered. Very slight prior railing in total mass.</td>
</tr>
<tr>
<td>

q=3

:100: :white_check_mark: :railway_car:
</td>
<td>

$`\kappa_s`$
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run01/inj_xphm_rec_ks_xp/home.html)<br>16-21 days

[Comparison with BBH](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run01/comparison_inj_xphm_rec_xp_bbh_ks/home.html)
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run01/inj_xphm_rec_ks_xp`
</td>
<td>No</td>
<td>All parameters recovered, kappa posterior has very broad tails, with prior railing.</td>
</tr>
<tr>
<td>

q=5

:100: :white_check_mark:
</td>
<td>BBH</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run01/inj_xphm_rec_bh_xp/home.html)<br>20-23 days
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run01/inj_xphm_rec_bh_xp`
</td>
<td>No</td>
<td>All parameters recovered well.</td>
</tr>
<tr>
<td>q=5</td>
<td>

$`\kappa_s`$
</td>
<td>

[overview.html](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run01/inj_xphm_rec_ks_xp/overview.html)<br>RUNNING on CIT pcdev6
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run01/inj_xphm_rec_ks_xp`
</td>
<td>

</td>
<td>

</td>
</tr>
</table>

### Table 1: XP injection and recovery (Uniform prior on mchirp and q)

<table>
<tr>
<th>Configuration</th>
<th>Run type</th>
<th>Results</th>
<th>LDG cluster location</th>
<th>More investigation needed or not</th>
<th>Any other comments</th>
</tr>
<tr>
<td>

q=1

:100: :railway_car:
</td>
<td>BBH</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run01/inj_xp_rec_bh_xp/home.html)

[Comparison with inj_xphm_rec_xp](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run01/comparison_bbh_inj_xp_xphm_rec_xp/home.html)
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run01/inj_xp_rec_bh_xp`
</td>
<td>Yes</td>
<td>Railing in mass parameters, might be related to signal duration or SNR but not sure. Comparison with inj_xphm_rec_xp is perfectly matching.</td>
</tr>
<tr>
<td>

q=1

:100: :warning: :railway_car:
</td>
<td>

$`\kappa_s`$
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run01/inj_xp_rec_ks_xp/home.html)<br>11-15 days

[Comparison with BBH](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run01/comparison_inj_xp_rec_xp_bbh_ks/home.html)

[Comparison with inj_xphm_rec_xp](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run01/comparison_ks_inj_xp_xphm_rec_xp/home.html)
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run01/inj_xp_rec_ks_xp`
</td>
<td>

</td>
<td>

Slight bimodality in $`\chi_{eff}`$ , chirp_mass. $`\kappa_s=0`$ recovered.
</td>
</tr>
<tr>
<td>

q=3

:100: :white_check_mark:
</td>
<td>BBH</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run01/inj_xp_rec_bh_xp/home.html)

[Comparison with inj_xphm_rec_xp](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run01/comparison_bbh_inj_xp_xphm_rec_xp/home.html)
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run01/inj_xp_rec_bh_xp`
</td>
<td>No</td>
<td>All parameters recovered, posteriors look good. Comparison shows overlapping posteriors perfectly.</td>
</tr>
<tr>
<td>q=3</td>
<td>

$`\kappa_s`$
</td>
<td>

[overview.html](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run01/inj_xp_rec_ks_xp/overview.html)<br>RUNNING on CIT pcdev1

par5 is broken signature for h5py.
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run01/inj_xp_rec_ks_xp`
</td>
<td>

</td>
<td>

</td>
</tr>
<tr>
<td>

q=5

:100: :white_check_mark:
</td>
<td>BBH</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run01/inj_xp_rec_bh_xp/home.html)<br>19-22 days
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run01/inj_xp_rec_bh_xp`
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>q=5</td>
<td>

$`\kappa_s`$
</td>
<td>

[overview.html](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run01/inj_xp_rec_ks_xp/overview.html)<br>RUNNING on CIT pcdev6
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run01/inj_xp_rec_ks_xp`
</td>
<td>

</td>
<td>

</td>
</tr>
</table>

# Set 2: Inclination$`=0^o, \chi_{eff}=0.5, \chi_p=0.3`$

# Set 3: Inclination$`=90^o, \chi_{eff}=0.5, \chi_p=0.3`$

# Extra runs

### Table e3: XPHM injection and recovery (UniformInComponents prior on mchirp and q)

Prior ranges were also broadened compared to run01.

<table>
<tr>
<th>

<div>

<div>

<div>Configuration</div>
</div>
</div></th>
<th>

<div>

<div>

<div>Run type</div>
</div>
</div></th>
<th>

<div>

<div>

<div>Results</div>
</div>
</div></th>
<th>

<div>

<div>

<div>LDG cluster location</div>
</div>
</div></th>
<th>

<div>

<div>

<div>More investigation needed or not</div>
</div>
</div></th>
<th>

<div>

<div>

<div>Any other comments</div>
</div>
</div></th>
</tr>
<tr>
<td>

<div>

<div>

<div>q=1</div>
</div>
</div></td>
<td>

<div>

<div>

<div>BBH</div>
</div>
</div></td>
<td>

<div>

<div>

[overview.html](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run02/inj_xphm_rec_bh_xphm/overview.html)

Running on CIT pcdev1

</div>
</div></td>
<td>

<div>

<div>

<div>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run02/inj_xphm_rec_bh_xphm`

</div>
</div>
</div></td>
<td>

<div>

<div>

<div>

</div>
</div>
</div></td>
<td>

<div>

<div>

<div>

</div>
</div>
</div></td>
</tr>
<tr>
<td>

<div>

<div>

<div>q=1</div>
</div>
</div></td>
<td>

`\\kappa_s`
</td>
<td>

<div>

<div>

<div>

[overview.html](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run02/inj_xphm_rec_ks_xphm/overview.html)\
RUNNING on CIT pcdev1

</div>
</div>
</div></td>
<td>

<div>

<div>

<div>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run02/inj_xphm_rec_ks_xphm`

</div>
</div>
</div></td>
<td>

<div>

<div>

<div>

</div>
</div>
</div></td>
<td>

<div>

<div>

<div>

</div>
</div>
</div></td>
</tr>
</table>

### Table e2: XPHM injection, XP recovery (UniformInComponents prior on mchirp and q)

Prior ranges were also broadened compared to run01.

<table>
<tr>
<th>

<div>

<div>Configuration</div>
</div></th>
<th>

<div>

<div>Run type</div>
</div></th>
<th>

<div>

<div>Results</div>
</div></th>
<th>

<div>

<div>LDG cluster location</div>
</div></th>
<th>

<div>

<div>More investigation needed or not</div>
</div></th>
<th>

<div>

<div>Any other comments</div>
</div></th>
</tr>
<tr>
<td>

<div>

<div>q=1</div>
</div></td>
<td>

<div>

<div>BBH</div>
</div></td>
<td>

<div>

[overview.html](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run02/inj_xphm_rec_bh_xp/overview.html)

Running on CIT pcdev1

</div></td>
<td>

<div>

<div>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run02/inj_xphm_rec_bh_xp`

</div>
</div></td>
<td>

<div>

<div>

</div>
</div></td>
<td>

<div>

<div>

</div>
</div></td>
</tr>
<tr>
<td>

<div>

<div>q=1</div>
</div></td>
<td>

`\\kappa_s`
</td>
<td>

<div>

<div>

[overview.html](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run02/inj_xphm_rec_ks_xp/overview.html)\
RUNNING on CIT pcdev1

</div>
</div></td>
<td>

<div>

<div>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run02/inj_xphm_rec_ks_xp`

</div>
</div></td>
<td>

<div>

<div>

</div>
</div></td>
<td>

<div>

<div>

</div>
</div></td>
</tr>
</table>

### Table e1: XP injection and recovery (UniformInComponents prior on mchirp and q)

Prior ranges were also broadened compared to run01.

<table>
<tr>
<th>

<div>Configuration</div></th>
<th>

<div>Run type</div></th>
<th>

<div>Results</div></th>
<th>

<div>LDG cluster location</div></th>
<th>

<div>More investigation needed or not</div></th>
<th>

<div>Any other comments</div></th>
</tr>
<tr>
<td>

<div>

q=1

:100: :white_check_mark: :railway_car:

</div></td>
<td>

<div>BBH</div></td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run02/inj_xp_rec_bh_xp/home.html)

12-16 days
</td>
<td>

<div>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run02/inj_xp_rec_bh_xp`

</div></td>
<td>Yes</td>
<td>

Railing in mass parameters, might be related to signal duration or SNR but not sure.

<div>

</div></td>
</tr>
<tr>
<td>

<div>q=1</div></td>
<td>

<div>

`\\kappa_s`

</div></td>
<td>

<div>

[overview.html](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run02/inj_xp_rec_ks_xp/overview.html)\
RUNNING on CIT pcdev1

</div></td>
<td>

<div>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run02/inj_xp_rec_ks_xp`

</div></td>
<td>

<div>

</div></td>
<td>

<div>

</div></td>
</tr>
</table>

### 