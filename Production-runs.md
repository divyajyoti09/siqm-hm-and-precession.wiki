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

### Table 3: XPHM injection and recovery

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

[Comparison with BBH](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run01/comparison_inj_xphm_rec_xphm_bbh_ks/home.html)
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
<td>

q=3

:100: :white_check_mark:
</td>
<td>

$`\kappa_s`$
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run01/inj_xphm_rec_ks_xphm/home.html)<br>34-42 days

[Comparison with BBH](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run01/comparison_inj_xphm_rec_xphm_bbh_ks/home.html)
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run01/inj_xphm_rec_ks_xphm`
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=5

:100: :white_check_mark:
</td>
<td>BBH</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run01/inj_xphm_rec_bh_xphm/home.html)<br>31-34 days

[Comparison with inj_xphm_rec_xp](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run01/comparison_bbh_inj_xphm_rec_xp_xphm/home.html)
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run01/inj_xphm_rec_bh_xphm`
</td>
<td>No</td>
<td>All parameters recovered. Comparison: Recovery with XPHM has higher bounds on spin posteriors.</td>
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

