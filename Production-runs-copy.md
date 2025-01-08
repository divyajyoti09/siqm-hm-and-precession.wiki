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
* CIT: /home/divyajyoti.nln/anaconda3/envs/ks_bilby_2.1.1_26May23
  * nickname used in tables: `env: ks_bilby_2.1.1_26May23`
  * this env is a clone of the git branches:
  * https://git.ligo.org/divyajyoti.nln/lalsuite/-/tree/siqm_xp_review for lal
  * https://git.ligo.org/divyajyoti.nln/bilby/-/tree/kappa_bilby_2.1.1 for bilby

<details>
<summary>

# Summary of trends we wish to study

</summary>

| S. No. | Fixed qty | Varying qty | Reason for studying this case | Runs Completed ( :white_check_mark: ) / Running ( :hourglass_flowing_sand: ) / Not yet launched ( :clock1: ) |
|--------|-----------|-------------|-------------------------------|--------------------------------------------------------------------------------------------------------------|
| 1\. | Spin magnitudes ( `a1,2` ) and angles ( `tilt1,2`, `phi12`, `phijl` ) | `q` -\> \[ 1, 1.5, 3, 5 \] | Gives us a physical picture of mass ratio dependence | :white_check_mark: |
| 2\. | `q=1.5`, `chi_p=0.3` | `chi_eff` -\> \[ +-0.3, +-0.5, +-0.7\] | Verifies that the `chi_eff` dependence seen in NVK's paper still holds for precessing systems | :hourglass_flowing_sand: |
| 3\. | `chi_eff=0.5`, `chi_p=0.5` | `q` -\> \[1, 1.5, 3, 5\] | Allows us to show the effect of mass ratio while having a control on the in-plane and out-of-plane contribution of spins. This control is not there in case 1 | :clock1: |
| 4\. | `q=3`, `chi_eff=0.5` | `chi_p` -\> \[0.3, 0.5, 0.7\] | Shows the effect of precession | :white_check_mark: |


# 

</details>

<details>
<summary>

# Comparison across different sets

</summary>

 Here we list the comparison pages across different sets.

* q=1.5, chi_p=0.3, inj_xp_rec_ks_xp : [Comparison chi_eff = 0.3, 0.5, 0.7](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Comparison_q_1pt5_set_3_1_5_inj_xp_rec_ks_xp/home.html)

</details>

<details>
<summary>

# Set 1: Positive Moderate `chi_eff`, low `chi_p`

</summary>

* Spin parameters sets used:
  * set 2: `a_1=0.6164414002968976, a_2=0.5913019533199598, theta_jn=0.46057215345171376, phi_jl=3.792612792923568, tilt_1=0.23147736397017868, tilt_2=0.937364663731812, phi_12=0.0`
  * set 10: `a_1: 0.6353366351785485, a_2: 0.34985711369071804, theta_jn: 0.47770579765665044, phi_jl: 3.2929801918955284, tilt_1: 0.4919308813447747, tilt_2: 0.41613250096978566, phi_12: 0.4100897592720134`
  * set 11: `a_1=0.6, a_2=0.35, theta_jn=0.46057215345171376, phi_jl=0.0, tilt_1=0.0, tilt_2=0.0, phi_12=0.0`

## Total mass = 30, Fixed SNR=40

Depending on the component masses, the spin angles mentioned above give different values of component spins, chi_eff, and chi_p. These are calculated to be as follows:

<table>
<tr>
<th>Spin set</th>
<th>Mass ratio</th>
<th>chi_eff</th>
<th>chi_p</th>
<th>iota</th>
<th>S1x</th>
<th>S1y</th>
<th>S1z</th>
<th>S2x</th>
<th>S2y</th>
<th>S2z</th>
</tr>
<tr>
<td rowspan="4">Set 2</td>
<td>1</td>
<td>

0\.475
</td>
<td>

0\.4766
</td>
<td>

0\.5283
</td>
<td>

0\.0992
</td>
<td>

0\.1008
</td>
<td>

0\.6
</td>
<td>

0\.3343
</td>
<td>

0\.3397
</td>
<td>

0\.35
</td>
</tr>
<tr>
<td>

1\.5
</td>
<td>

0\.5
</td>
<td>

0\.3
</td>
<td>

0\.5162
</td>
<td>

0\.1013
</td>
<td>

0\.0987
</td>
<td>

0\.6
</td>
<td>

0\.3414
</td>
<td>

0\.3326
</td>
<td>

0\.35
</td>
</tr>
<tr>
<td>3</td>
<td>

0\.5375
</td>
<td>

0\.1414
</td>
<td>

0\.5149
</td>
<td>

0\.1015
</td>
<td>

0\.0984
</td>
<td>

0\.6
</td>
<td>

0\.3422
</td>
<td>

0\.3318
</td>
<td>

0\.35
</td>
</tr>
<tr>
<td>5</td>
<td>

0\.5583
</td>
<td>

0\.1414
</td>
<td>

0\.5255
</td>
<td>

0\.0997
</td>
<td>

0\.1003
</td>
<td>

0\.6
</td>
<td>

0\.3359
</td>
<td>

0\.3381
</td>
<td>

0\.35
</td>
</tr>
<tr>
<td>Set 10</td>
<td>3</td>
<td>

0\.5
</td>
<td>

0\.3
</td>
<td>

0\.5149
</td>
<td>

0\.2792
</td>
<td>

0\.11
</td>
<td>

0\.56
</td>
<td>

0\.1
</td>
<td>

0\.1
</td>
<td>

0\.32
</td>
</tr>
<tr>
<td>Set 11</td>
<td>1</td>
<td>

0\.475
</td>
<td>0</td>
<td>

0\.4606
</td>
<td>0</td>
<td>0</td>
<td>

0\.6
</td>
<td>0</td>
<td>0</td>
<td>

0\.35
</td>
</tr>
</table>


### 

### Table 6: XHM injection and recovery

`env: ks_bilby_2.1.1_26May23`

Spin set used: set 11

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

q=1 :100: :white_check_mark: 
</td>
<td>BBH</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run06/inj_xhm_rec_bh_xhm/home.html)
</td>
<td>

CIT: 

/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run06/inj_xhm_rec_bh_xhm
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=1 :100: :white_check_mark: 
</td>
<td>

$`\kappa_s`$
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run06/inj_xhm_rec_ks_xhm/home.html)
</td>
<td>

CIT:

/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run06/inj_xhm_rec_ks_xhm
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
</table>



### Table 5: XPHM injection, XHM recovery

`env: ks_bilby_2.1.1_26May23`

Spin set used: set 2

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

q=1 :100: :white_check_mark:
</td>
<td>BBH</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run03/inj_xphm_rec_bh_xhm/home.html)

2-3 days
</td>
<td>

CIT:

/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run03/inj_xphm_rec_bh_xhm
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=1 :100:
</td>
<td>

$`\kappa_s`$
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run03/inj_xphm_rec_ks_xhm/home.html)

6-7 days
</td>
<td>

CIT:

/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run03/inj_xphm_rec_ks_xhm
</td>
<td>Yes</td>
<td>kappa posterior not recovered.</td>
</tr>
<tr>
<td>

q=1 :100:

Increased the length of the signal
</td>
<td>

$`\kappa_s`$
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run04/inj_xphm_rec_ks_xhm/home.html)
</td>
<td>

CIT:

/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run04/inj_xphm_rec_ks_xhm
</td>
<td>Yes</td>
<td>kappa posterior not recovered.</td>
</tr>
<tr>
<td>

q=1 :100:

q prior fixed at 1
</td>
<td>

$`\kappa_s`$
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run05/inj_xphm_rec_ks_xhm/home.html)
</td>
<td>

CIT:

/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run05/inj_xphm_rec_ks_xhm
</td>
<td>Yes</td>
<td>kappa posterior not recovered.</td>
</tr>
<tr>
<td>

q=1.5 :100: :white_check_mark:
</td>
<td>BBH</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1.5/k1_0_k2_0/run01/inj_xphm_rec_bh_xhm/home.html)

2-4 days
</td>
<td>

CIT:

/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1.5/k1_0_k2_0/run01/inj_xphm_rec_bh_xhm
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=1.5 :100: :white_check_mark:
</td>
<td>

$`\kappa_s`$
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1.5/k1_0_k2_0/run01/inj_xphm_rec_ks_xhm/home.html)

7-8 days
</td>
<td>

CIT:

/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1.5/k1_0_k2_0/run01/inj_xphm_rec_ks_xhm
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=3 :100: :white_check_mark:
</td>
<td>BBH</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run02/inj_xphm_rec_bh_xhm/html/inj_xphm_rec_bh_xhm_q_3_run02_data0_0-0_analysis_H1L1V1_merge_inj_xphm_rec_bh_xhm_q_3_run02_data0_0-0_analysis_H1L1V1_merge_masses_all.html)

4-5 days
</td>
<td>

CIT:

/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run02/inj_xphm_rec_bh_xhm
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=3 :100: :white_check_mark:
</td>
<td>

$`\kappa_s`$
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run02/inj_xphm_rec_ks_xhm/home.html)

11-12 days
</td>
<td>CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run02/inj_xphm_rec_bh_xhm</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=5 :100: :white_check_mark:
</td>
<td>BBH</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run03/inj_xphm_rec_bh_xhm/home.html)

5-9 days
</td>
<td>CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run03/inj_xphm_rec_bh_xhm</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=5 :100: :white_check_mark:
</td>
<td>

$`\kappa_s`$
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run03/inj_xphm_rec_ks_xhm/home.html)

8-12 days
</td>
<td>CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run03/inj_xphm_rec_ks_xhm</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
</table>


### 

### Table 4: XP injection, Pv2 recovery

`env: ks_bilby_2.1.1_26May23`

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

q=1 :100: :warning:

spin set 2
</td>
<td>BBH</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run03/inj_xp_rec_bh_pv2/home.html)

3-5 days
</td>
<td>

CIT:

`/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run03/inj_xp_rec_bh_pv2`
</td>
<td>No</td>
<td>chi_eff not recovered.</td>
</tr>
<tr>
<td>

q=1 :100: :white_check_mark:

spin set 2
</td>
<td>

$`\kappa_s`$
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run03/inj_xp_rec_ks_pv2/home.html)

4-6 days

[Comparison with inj_xp_rec_ks_xp](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run03/Comparison_inj_xp_rec_ks_pv2_xp/home.html)
</td>
<td>

CIT:

`/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run03/inj_xp_rec_ks_pv2`
</td>
<td>No</td>
<td>chi_eff recovery on border.</td>
</tr>
<tr>
<td>

q=1.5

:100: :white_check_mark:

spin set 2
</td>
<td>BBH</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_bh_pv2/home.html)

4-6 days
</td>
<td>

CIT:

`/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_bh_pv2`
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=1.5

:100: :white_check_mark:

spin set 2
</td>
<td>

$`\kappa_s`$
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_ks_pv2/)

8-11 days

[Comparison with inj_xp_rec_ks_xp](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1.5/k1_0_k2_0/run01/Comparison_inj_xp_rec_ks_pv2_xp/home.html)
</td>
<td>

CIT:

`/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_ks_pv2`
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=3

:100: :white_check_mark:

spin set 2
</td>
<td>BBH</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run02/inj_xp_rec_bh_pv2/home.html)

5-8 days
</td>
<td>

CIT:

`/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run02/inj_xp_rec_bh_pv2`
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=3

:100: :white_check_mark:

spin set 2
</td>
<td>

$`\kappa_s`$
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run02/inj_xp_rec_ks_pv2/home.html)

9-13 days

[Comparison with inj_xp_rec_ks_xp](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run02/Comparison_inj_xp_rec_ks_pv2_xp/home.html)
</td>
<td>

CIT:

`/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run02/inj_xp_rec_ks_pv2`
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=3 :100: :white_check_mark:

spin set 10
</td>
<td>BBH</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run03/inj_xp_rec_bh_pv2/home.html)

6-7 days
</td>
<td>

CIT:

/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run03/inj_xp_rec_bh_pv2
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=3 :100: :warning:

spin set 10
</td>
<td>

$`kappa_s`$
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run03/inj_xp_rec_ks_pv2/home.html)

9-11 days
</td>
<td>

CIT:

/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run03/inj_xp_rec_ks_pv2
</td>
<td>No</td>
<td>Masses (except mchirp) not recovered.</td>
</tr>
<tr>
<td>

q=5

:100: :white_check_mark:

spin set 2
</td>
<td>BBH</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run03/inj_xp_rec_bh_pv2/home.html)

10-13 days
</td>
<td>

CIT:

`/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run03/inj_xp_rec_bh_pv2`
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=5

:100: :white_check_mark:

spin set 2
</td>
<td>

$`\kappa_s`$
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run03/inj_xp_rec_ks_pv2/home.html)

14-18 days
</td>
<td>

CIT:

`/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run03/inj_xp_rec_ks_pv2`
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
</table>


### 

### Table 3: XPHM injection and recovery

Spin set used: set 2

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
<td>

BBH

`env:kappa_bilby_2Mar23_xp`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run01/inj_xphm_rec_bh_xphm/home.html)<br>16-18 days

[Comparison with inj_xphm_rec_xp](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run01/comparison_bbh_inj_xphm_rec_xp_xphm/home.html)
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run01/inj_xphm_rec_bh_xphm`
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

`env:kappa_bilby_2Mar23_xp`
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

q=1 :100: :white_check_mark:

q prior fixed to 1
</td>
<td>

$`\kappa_s`$

`env:ks_bilby_2.1.1_26May23`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run05/inj_xphm_rec_ks_xphm/home.html)
</td>
<td>

CIT:

`/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run05/inj_xphm_rec_ks_xphm`
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=1.5

:100: :white_check_mark:
</td>
<td>

BBH

`env:ks_bilby_2.1.1_26May23`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1.5/k1_0_k2_0/run01/inj_xphm_rec_bh_xphm/home.html)

10-14 days
</td>
<td>

CIT:

`/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1.5/k1_0_k2_0/run01/inj_xphm_rec_bh_xphm`
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=1.5

:100: :white_check_mark:
</td>
<td>

$`\kappa_s`$

`env:ks_bilby_2.1.1_26May23`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1.5/k1_0_k2_0/run01/inj_xphm_rec_ks_xphm/home.html)

24-29 days
</td>
<td>

CIT:

`/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1.5/k1_0_k2_0/run01/inj_xphm_rec_ks_xphm`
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

BBH

`env:kappa_bilby_2Mar23_xp`
</td>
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

`env:kappa_bilby_2Mar23_xp`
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
<td>

BBH

`env:kappa_bilby_2Mar23_xp`
</td>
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
<td>

q=5

:100: :white_check_mark:
</td>
<td>

$`\kappa_s`$

`env:kappa_bilby_2Mar23_xp`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run01/inj_xphm_rec_ks_xphm/home.html)<br>48-56 days

[Comparison with BBH](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run01/comparison_inj_xphm_rec_xphm_bbh_ks/home.html)
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run01/inj_xphm_rec_ks_xphm`
</td>
<td>No</td>
<td>All parameters recovered well.</td>
</tr>
</table>


### 

### Table 2: XPHM injection, XP recovery

Spin set used: set 2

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
<td>

BBH

`env:kappa_bilby_2Mar23_xp`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run01/inj_xphm_rec_bh_xp/home.html)

8-9 days
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run01/inj_xphm_rec_bh_xp`
</td>
<td>No</td>
<td>Total mass has prior railing but that is normal.</td>
</tr>
<tr>
<td>

q=1

:100: :interrobang:
</td>
<td>

$`\kappa_s`$

`env:kappa_bilby_2Mar23_xp`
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

q=1 :100: :hourglass_flowing_sand: :white_check_mark:

q prior fixed at 1
</td>
<td>

$`\kappa_s`$

`env:ks_bilby_2.1.1_26May23`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run05/inj_xphm_rec_ks_xp/home.html)
</td>
<td>

CIT:

`/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run05/inj_xphm_rec_ks_xp`
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=1.5

:100: :white_check_mark:
</td>
<td>

BBH

`env:ks_bilby_2.1.1_26May23`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1.5/k1_0_k2_0/run01/inj_xphm_rec_bh_xp/home.html)

6-7 days
</td>
<td>

CIT:

`/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1.5/k1_0_k2_0/run01/inj_xphm_rec_bh_xp`
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=1.5

:100: :white_check_mark:
</td>
<td>

$`\kappa_s`$

`env:ks_bilby_2.1.1_26May23`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1.5/k1_0_k2_0/run01/inj_xphm_rec_ks_xp/home.html)

15-18 days
</td>
<td>

CIT:

`/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1.5/k1_0_k2_0/run01/inj_xphm_rec_ks_xp`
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

BBH

`env:kappa_bilby_2Mar23_xp`
</td>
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

:100: :railway_car: :warning:
</td>
<td>

$`\kappa_s`$

`env:kappa_bilby_2Mar23_xp`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run01/inj_xphm_rec_ks_xp/home.html)<br>16-21 days

[Comparison with BBH](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run01/comparison_inj_xphm_rec_xp_bbh_ks/home.html)

[Comparison with q=1](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/Comparison_M_30_q_1_3/k1_0_k2_0/run01/inj_xphm_rec_ks_xp/home.html)
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run01/inj_xphm_rec_ks_xp`
</td>
<td>Yes</td>
<td>All parameters recovered, kappa posterior has very broad tails, with prior railing.</td>
</tr>
<tr>
<td>

q=3

:100: :white_check_mark:
</td>
<td>

$`\kappa_s`$

`env:ks_bilby_2.1.1_26May23`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run01/inj_xphm_rec_ks_xp/home.html)

13-18 days
</td>
<td>

CIT:

`/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run02/inj_xphm_rec_ks_xp`
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=5

:100: :white_check_mark:
</td>
<td>

BBH

`env:kappa_bilby_2Mar23_xp`
</td>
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
<td>

q=5

:100: :white_check_mark:
</td>
<td>

$`\kappa_s`$

`env:kappa_bilby_2Mar23_xp`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run01/inj_xphm_rec_ks_xp/home.html)<br>30-34 days

[Comparison with BBH](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run01/comparison_inj_xphm_rec_xp_bbh_ks/home.html)
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run01/inj_xphm_rec_ks_xp`
</td>
<td>No</td>
<td>All parameters recovered well.</td>
</tr>
</table>


### 

### Table 1: XP injection and recovery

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

spin set 2
</td>
<td>

BBH

`env:kappa_bilby_2Mar23_xp`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run01/inj_xp_rec_bh_xp/home.html)

8-11 days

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

spin set 2
</td>
<td>

$`\kappa_s`$

`env:kappa_bilby_2Mar23_xp`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run01/inj_xp_rec_ks_xp/home.html)<br>11-15 days

[Comparison with BBH](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run01/comparison_inj_xp_rec_xp_bbh_ks/home.html)

[Comparison with inj_xphm_rec_xp](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_1/k1_0_k2_0/run01/comparison_ks_inj_xp_xphm_rec_xp/home.html)

[Comparison q_1_3_5](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/Comparison_M_30_q_1_3_5/k1_0_k2_0/run01_02/inj_xp_rec_ks_xp/home.html)

[Comparison_q_1_1.5_3_5](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/Comparison_M_30_q_1_1pt5_3_5/k1_0_k2_0/run01_02/inj_xp_rec_ks_xp/home.html)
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

q=1.5

:100: :white_check_mark:

spin set 2
</td>
<td>

BBH

`env:ks_bilby_2.1.1_26May23`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_bh_xp/)

5-6 days
</td>
<td>

CIT:

`/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_bh_xp`
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=1.5

:100: :white_check_mark:

spin set 2
</td>
<td>

$`\kappa_s`$

`env:ks_bilby_2.1.1_26May23`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_ks_xp/home.html)

12-17 days
</td>
<td>

CIT:

`/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_bh_xp`
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=3

:100: :white_check_mark:

spin set 2
</td>
<td>

BBH

`env:kappa_bilby_2Mar23_xp`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run01/inj_xp_rec_bh_xp/home.html)

13-15 days

[Comparison with inj_xphm_rec_xp](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run01/comparison_bbh_inj_xp_xphm_rec_xp/home.html)
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run01/inj_xp_rec_bh_xp`
</td>
<td>No</td>
<td>All parameters recovered, posteriors look good. Comparison shows overlapping posteriors perfectly.</td>
</tr>
<tr>
<td>

q=3

:100: :railway_car: :warning:

spin set 2
</td>
<td>

$`\kappa_s`$

`env:kappa_bilby_2Mar23_xp`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run01/inj_xp_rec_ks_xp/home.html)<br>17-20 days

[Comparison with BBH](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run01/comparison_inj_xp_rec_xp_bbh_ks/home.html)

[Comparison with inj_xphm_rec_xp](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run01/comparison_ks_inj_xp_xphm_rec_xp/home.html)
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run01/inj_xp_rec_ks_xp`
</td>
<td>Yes</td>
<td>All parameters recovered, kappa posterior has very broad tails, with prior railing.</td>
</tr>
<tr>
<td>

q=3

:100: :white_check_mark:

spin set 2
</td>
<td>

$`\kappa_s`$

`env:ks_bilby_2.1.1_26May23`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run02/inj_xp_rec_ks_xp/home.html)

16-19 days
</td>
<td>

CIT:

`/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run02/inj_xp_rec_ks_xp`
</td>
<td>No</td>
<td>All parameters recovered</td>
</tr>
<tr>
<td>

q=3 :100: :white_check_mark:

spin set 10
</td>
<td>

BBH

`env:ks_bilby_2.1.1_26May23`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run03/inj_xp_rec_bh_xp/home.html)

7-9 days
</td>
<td>

CIT:

/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run03/inj_xp_rec_bh_xp
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=3 :100: :white_check_mark:

spin set 10
</td>
<td>

$`\kappa_s`$

`env:ks_bilby_2.1.1_26May23`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run03/inj_xp_rec_ks_xp/home.html)

13-17 days
</td>
<td>

CIT:

/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_1/M_30_q_3/k1_0_k2_0/run03/inj_xp_rec_ks_xp
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=5

:100: :white_check_mark:

spin set 2
</td>
<td>

BBH

`env:kappa_bilby_2Mar23_xp`
</td>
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
<td>

q=5

:100: :white_check_mark:

spin set 2
</td>
<td>

$`\kappa_s`$

`env:kappa_bilby_2Mar23_xp`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run01/inj_xp_rec_ks_xp/home.html)<br>28-30 days

[Comparison with BBH](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run01/comparison_inj_xp_rec_xp_bbh_ks/home.html)
</td>
<td>

CIT: `/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/Prod_runs_set_1/M_30_q_5/k1_0_k2_0/run01/inj_xp_rec_ks_xp`
</td>
<td>No</td>
<td>All parameters recovered well.</td>
</tr>
</table>

</details>

<details>
<summary>

# Set 2: (Running) Negative Moderate `chi_eff`, low `chi_p`

</summary>

* <span dir="">Spin parameter set used:</span>
  * <span dir="">set 5: `a_1=0.6164414002968976, a_2=0.5913019533199598, theta_jn=`</span>`0.616103288041528`<span dir="">`, phi_jl=`</span>`0.9124204555133141`<span dir="">`, tilt_1=`</span>`2.9101152896196147`<span dir="">`, tilt_2=`</span>`2.2042279898579813`<span dir="">`, phi_12=0.0`</span>

## <span dir="">Total mass = 30, Fixed SNR=40</span>

<span dir="">Depending on the component masses, the spin angles mentioned above give different values of component spins, chi_eff, and chi_p. These are calculated to be as follows:</span>

* <span dir="">`q = 1.5`</span>
  * <span dir="">`'iota': 0.5162, 'S1x': -0.1013, 'S1y': -0.0987, 'S1z': -0.6, 'S2x': -0.3414, 'S2y': -0.3326, 'S2z': -0.35`</span>
  * <span dir="">`chi_eff = -0.5`</span>
  * <span dir="">`chi_p = 0.3`</span>

### <span dir="">Table 2: XP injection and recovery</span>

<table>
<tr>
<th>

<div>

<span dir="">Configuration</span>

</div></th>
<th>

<div>

<span dir="">Run type</span>

</div></th>
<th>

<div>

<span dir="">Results</span>

</div></th>
<th>

<div>

<span dir="">LDG cluster location</span>

</div></th>
<th>More investigation needed or not</th>
<th>Any other comments</th>
</tr>
<tr>
<td>

<div>

<span dir="">q=1.5 </span>:100: :white_check_mark:

</div></td>
<td>

<div>

<span dir="">BBH</span>

<span dir="">`env:ks_bilby_2.1.1_26May23`</span>

</div></td>
<td>

<div>

[<span dir="">R</span>esults-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_2/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_bh_xp/home.html)

11-18 days

</div></td>
<td>

<div>

<span dir="">CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_2/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_bh\_</span>xp

</div></td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

<div>

<span dir="">q=1.5 </span>:100: :interrobang:

</div></td>
<td>

<div>

<span dir="">`\kappa_s`</span>

<span dir="">`env:ks_bilby_2.1.1_26May23`</span>

</div></td>
<td>

<div>

[<span dir="">R</span>esults-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_2/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_ks_xp/home.html)

25-31 days

[Result from repeat run](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_2/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_ks_xp_copy/home.html)

</div></td>
<td>

<div>

<span dir="">CIT:</span>

<span dir="">/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_2/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_ks\_</span>xp

</div></td>
<td>Yes</td>
<td>kappa samples are too spread out in the prior region. Repeat run also has the same behaviour.</td>
</tr>
</table>


### Table 1: XP injection, Pv2 recovery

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

q=1.5 :100: :warning:
</td>
<td>

BBH

<span dir="">`env:ks_bilby_2.1.1_26May23`</span>
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_2/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_bh_pv2/home.html)

16-20 days
</td>
<td>CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_2/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_bh_pv2</td>
<td>No</td>
<td>mchirp, chi_eff not recovered.</td>
</tr>
<tr>
<td>

q=1.5 :100:
</td>
<td>

$`\kappa_s`$

`env:ks_bilby_2.1.1_26May23`
</td>
<td>

Results-page

29-35 days
</td>
<td>

CIT:

/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_2/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_ks_pv2
</td>
<td>

</td>
<td>

</td>
</tr>
</table>

</details>

<details>
<summary>

# Set 3: Positive Low `chi_eff`<span dir="">, low</span> `chi_p`

</summary>

* <span dir="">Spin parameter set used:</span>
  * <span dir="">set 6: `a_1=`</span>`0.4242640687119286`<span dir="">`, a_2=`</span>`0.4996378688610381`<span dir="">`, theta_jn=`</span>`0.4567557554766564`<span dir="">`, phi_jl=`</span>`3.7823589268797466`<span dir="">`, tilt_1=`</span>`0.33983690945412265`<span dir="">`, tilt_2=`</span>`1.2658757295736172`<span dir="">`, phi_12=`</span>`6.283185307179586`

## <span dir="">Total mass = 30, Fixed SNR=40</span>

<span dir="">Depending on the component masses, the spin angles mentioned above give different values of component spins, chi_eff, and chi_p. These are calculated to be as follows:</span>

* <span dir="">`q = 1.5`</span>
  * <span dir="">`'iota': 0.5162, 'S1x': 0.1013, 'S1y': 0.0987, 'S1z': 0.4, 'S2x': 0.3414, 'S2y': 0.3326, 'S2z': 0.15`</span>
  * <span dir="">`chi_eff =`</span> `0.3`
  * <span dir="">`chi_p = 0.3`</span>

### <span dir="">Table 2: XP injection and recovery</span>

<table>
<tr>
<th>

<div>

<div>

<span dir="">Configuration</span>

</div>
</div></th>
<th>

<div>

<div>

<span dir="">Run type</span>

</div>
</div></th>
<th>

<div>

<div>

<span dir="">Results</span>

</div>
</div></th>
<th>

<div>

<div>

<span dir="">LDG cluster location</span>

</div>
</div></th>
<th>More investigation needed or not</th>
<th>Any other comments</th>
</tr>
<tr>
<td>

<div>

<div>

<span dir="">q=1.5 </span>:100: :white_check_mark:

</div>
</div></td>
<td>

<div>

<div>

<span dir="">BBH</span>

<span dir="">`env:ks_bilby_2.1.1_26May23`</span>

</div>
</div></td>
<td>

<div>

<div>

[<span dir="">R</span>esults-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_3/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_bh_xp/home.html)

7-10 days

</div>
</div></td>
<td>

<div>

<div>

<span dir="">CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_3/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_bh_xp</span>

</div>
</div></td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

<div>

<div>

<span dir="">q=1.5 </span>:100: :white_check_mark:

</div>
</div></td>
<td>

<div>

<div>

<span dir="">`\kappa_s`</span>

<span dir="">`env:ks_bilby_2.1.1_26May23`</span>

</div>
</div></td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_3/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_ks_xp/home.html)

13-17 days
</td>
<td>

<div>

<div>

<span dir="">CIT:</span>

<span dir="">/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_3/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_ks_xp</span>

</div>
</div></td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
</table>


### <span dir="">Table 1: XP injection, Pv2 recovery</span>

<table>
<tr>
<th>

<div>

<span dir="">Configuration</span>

</div></th>
<th>

<div>

<span dir="">Run type</span>

</div></th>
<th>

<div>

<span dir="">Results</span>

</div></th>
<th>

<div>

<span dir="">LDG cluster location</span>

</div></th>
<th>More investigation needed or not</th>
<th>Any other comments</th>
</tr>
<tr>
<td>

<div>

<span dir="">q=1.5 </span>:100: :white_check_mark:

</div></td>
<td>

<div>

<span dir="">BBH</span>

<span dir="">`env:ks_bilby_2.1.1_26May23`</span>

</div></td>
<td>

<div>

[<span dir="">R</span>esults-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_3/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_bh_pv2/home.html)

7-8 days

</div></td>
<td>

<div>

<span dir="">CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_3/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_bh_pv2</span>

</div></td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

<div>

<span dir="">q=1.5 </span>:100: :white_check_mark:

</div></td>
<td>

<div>

<span dir="">`\kappa_s`</span>

<span dir="">`env:ks_bilby_2.1.1_26May23`</span>

</div></td>
<td>

<div>

[<span dir="">R</span>esults-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_3/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_ks_pv2/home.html)

9-13 days

</div></td>
<td>

<div>

<span dir="">CIT:</span>

<span dir="">/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_3/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_ks_pv2</span>

</div></td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
</table>

</details>

<details>
<summary>

# Set 4: (Running) Negative Low `chi_eff`<span dir="">, </span>low `chi_p`

</summary>

* <span dir="">Spin parameter set used:</span>
  * <span dir="">set 7: `a_1=0.4242640687119286, a_2=0.4996378688610381, theta_jn=`</span>`0.6058191719931822`<span dir="">`, phi_jl=`</span>`0.9009266530953057`<span dir="">`, tilt_1=`</span>`2.8017557441356704`<span dir="">`, tilt_2=`</span>`1.8757169240161762`<span dir="">`, phi_12=`</span>`0.0`

## <span dir="">Total mass = 30, Fixed SNR=40</span>

<span dir="">Depending on the component masses, the spin angles mentioned above give different values of component spins, chi_eff, and chi_p. These are calculated to be as follows:</span>

* <span dir="">`q = 1.5`</span>
  * <span dir="">`'iota': -0.5162, 'S1x': -0.1013, 'S1y': -0.0987, 'S1z': -0.4, 'S2x': -0.3414, 'S2y': -0.3326, 'S2z': -0.15`</span>
  * <span dir="">`chi_eff =`</span> `-0.3`
  * <span dir="">`chi_p = 0.3`</span>

### Table 2: XP injection and recovery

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

q=1.5 :100: :white_check_mark:
</td>
<td>

BBH

`env:ks_bilby_2.1.1_26May23`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_4/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_bh_xp/home.html)

14-17 days
</td>
<td>

<span dir="">CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_4/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_bh\_</span>xp
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=1.5 :hourglass_flowing_sand: :warning:
</td>
<td>

$`\kappa_s`$

`env:ks_bilby_2.1.1_26May23`
</td>
<td>

RUNNING

[Results-from-3-chains](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_4/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_ks_xp/home.html)
</td>
<td>

<span dir="">CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_4/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_ks_xp</span>
</td>
<td>Yes</td>
<td>Kappa posterior has very long tail. A repeat run has been launched.</td>
</tr>
</table>


### Table 1: XP injection, Pv2 recovery

<table>
<tr>
<th>

<div>

<div>

<span dir="">Configuration</span>

</div>
</div></th>
<th>

<div>

<div>

<span dir="">Run type</span>

</div>
</div></th>
<th>

<div>

<div>

<span dir="">Results</span>

</div>
</div></th>
<th>

<div>

<div>

<span dir="">LDG cluster location</span>

</div>
</div></th>
<th>More investigation needed or not</th>
<th>

<div>

<div>

<span dir="">Any other comments</span>

</div>
</div></th>
</tr>
<tr>
<td>

<div>

<div>

<span dir="">q=1.5</span> :100: :white_check_mark:

</div>
</div></td>
<td>

<div>

<div>

<span dir="">BBH</span>

<span dir="">`env:ks_bilby_2.1.1_26May23`</span>

</div>
</div></td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_4/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_bh_pv2/home.html)

15-19 days
</td>
<td>

<div>

<div>

<span dir="">CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_4/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_bh_pv2</span>

</div>
</div></td>
<td>No</td>
<td>

All parameters recovered.

<div>

<div>

</div>
</div></td>
</tr>
<tr>
<td>

<div>

<div>

<span dir="">q=1.5</span> :100: :interrobang:

</div>
</div></td>
<td>

$`\kappa_s`$

<span dir="">`env:ks_bilby_2.1.1_26May23`</span>
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_4/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_ks_xp_copy1/home.html)
</td>
<td>CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_4/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_ks_pv2</td>
<td>Yes</td>
<td>The kappa samples are spread out in the prior region.</td>
</tr>
</table>

</details>

<details>
<summary>

# Set 5: Positive High `chi_eff`<span dir="">, low</span> `chi_p`

</summary>

* <span dir="">Spin parameter set used:</span>
  * <span dir="">set 8: `a_1=`</span>`0.8124038404635961`<span dir="">`, a_2=`</span>`0.727762323839315`<span dir="">`, theta_jn=`</span>`0.46393620146855075`<span dir="">`, phi_jl=`</span>`3.801394990891059`<span dir="">`, tilt_1=`</span>`0.17496904566568927`<span dir="">`, tilt_2=`</span>`0.7140110593685581`<span dir="">`, phi_12=`</span>`6.283185307179586`

## <span dir="">Total mass = 30, Fixed SNR=40</span>

<span dir="">Depending on the component masses, the spin angles mentioned above give different values of component spins, chi_eff, and chi_p. These are calculated to be as follows:</span>

* <span dir="">`q = 1.5`</span>
  * <span dir="">`'iota': 0.5162, 'S1x': 0.1013, 'S1y': 0.0987, 'S1z': 0.8, 'S2x': 0.3414, 'S2y': 0.3326, 'S2z': 0.55`</span>
  * <span dir="">`chi_eff =`</span> `0.7`
  * <span dir="">`chi_p = 0.3`</span>

### Table 2: XP injection and recovery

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

q=1.5 :100: :white_check_mark:
</td>
<td>

BBH

`env:ks_bilby_2.1.1_26May23`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_5/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_bh_xp/home.html)

6-7 days
</td>
<td>

<span dir="">CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_5/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_bh\_</span>xp
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=1.5 :100: :white_check_mark:
</td>
<td>

$`\kappa_s`$

`env:ks_bilby_2.1.1_26May23`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_5/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_ks_xp/home.html)

11-14 days

[Comparison with inj_xp_rec_ks_pv2](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_5/M_30_q_1.5/k1_0_k2_0/run01/Comparison_inj_xp_rec_ks_pv2_xp/home.html)
</td>
<td>

<span dir="">CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_5/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec\_</span>ks_xp
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
</table>


### 

### Table 1: XP injection, Pv2 recovery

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

q=1.5 :100: :warning:
</td>
<td>

BBH

`env:ks_bilby_2.1.1_26May23`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_5/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_bh_pv2/home.html)

4-5 days
</td>
<td>

<span dir="">CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_5/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_bh\_</span>pv2
</td>
<td>No</td>
<td>chi_eff not recovered, mchirp recovery on the border.</td>
</tr>
<tr>
<td>

q=1.5 :100: :warning:
</td>
<td>

$`\kappa_s`$

`env:ks_bilby_2.1.1_26May23`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_5/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_ks_pv2/home.html)

7-9 days
</td>
<td>

<span dir="">CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_5/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec\_</span>ks_pv2
</td>
<td>No</td>
<td>chi_eff not recovered. kappa posterior looks good.</td>
</tr>
</table>

</details>

<details>
<summary>

# Set 6: Negative High `chi_eff`<span dir="">, low</span> `chi_p`

</summary>

* <span dir="">Spin parameter set used:</span>
  * <span dir="">set 9: `a_1=0.8124038404635961, a_2=0.727762323839315, theta_jn=`</span>`0.6289974758864098`<span dir="">`, phi_jl=`</span>`0.9261202964766699`<span dir="">`, tilt_1=`</span>`2.966623607924104`<span dir="">`, tilt_2=`</span>`2.4275815942212353`<span dir="">`, phi_12=`</span>`0.0`

## <span dir="">Total mass = 30, Fixed SNR=40</span>

<span dir="">Depending on the component masses, the spin angles mentioned above give different values of component spins, chi_eff, and chi_p. These are calculated to be as follows:</span>

* <span dir="">`q = 1.5`</span>
  * <span dir="">`'iota': 0.5162, 'S1x': -0.1013, 'S1y': -0.0987, 'S1z': -0.8, 'S2x': -0.3414, 'S2y': -0.3326, 'S2z': -0.55`</span>
  * <span dir="">`chi_eff =`</span> `-0.7`
  * <span dir="">`chi_p = 0.3`</span>

### Table 2: XP injection and recovery

<table>
<tr>
<th>Configuration</th>
<th>Run type</th>
<th>Results</th>
<th>LDG cluster location</th>
<th>More investigation need or not</th>
<th>Any other comments</th>
</tr>
<tr>
<td>

q=1.5 :100: :white_check_mark:
</td>
<td>

BBH

`env:ks_bilby_2.1.1_26May23`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_6/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_bh_xp/home.html)

13-16 days
</td>
<td>

<span dir="">CIT:</span>

<span dir="">/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_6/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec\_</span>bh_xp
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=1.5 :100: :white_check_mark:
</td>
<td>

$`\kappa_s`$

`env: ks_bilby_2.1.1_26May23`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_6/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_ks_xp/home.html)

25-27 days
</td>
<td>

<span dir="">CIT:</span>

<span dir="">/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_6/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_ks_xp</span>
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
</table>


### 

### Table 1: XP injection, Pv2 recovery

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

q=1.5 :100: :white_check_mark:
</td>
<td>

BBH

`env:ks_bilby_2.1.1_26May23`
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_6/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_bh_pv2/home.html)

9-14 days
</td>
<td>

CIT:

/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_6/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_bh_pv2
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=1.5 :100: :warning:
</td>
<td>

$`\kappa_s`$
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_6/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_ks_pv2/home.html)

27-30 days
</td>
<td>

<span dir="">CIT:</span>

<span dir="">/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_6/M_30_q_1.5/k1_0_k2_0/run01/inj_xp_rec_ks\_</span>pv2
</td>
<td>No</td>
<td>chi_eff note recovered. kappa recovered on border.</td>
</tr>
</table>

</details>

<details>
<summary>

# Set 7: Positive Moderate `chi_eff`, moderate `chi_p`

</summary>

* Spin parameter set used
  * Set 11: `a_1: 0.7507329751649384, a_2: 0.4270831300812525, theta_jn: 0.4144268887396829, phi_jl: 3.3779314230722806, tilt_1: 0.7288547264526308, tilt_2: 0.723839254154331, phi_12: 0.1418970546041639`

## Total mass = 30, Fixed SNR = 40

Depending on the component masses, the spin angles mentioned above give different values of component spins, chi_eff, and chi_p. These are calculated to be as follows:

* `q = 3`
  * `'iota': 0.5149, 'S1x': 0.4, 'S1y': 0.3, 'S1z': 0.56, 'S2x': 0.2, 'S2y': 0.2, 'S2z': 0.32`
  * `chi_eff =` `0.5`
  * `chi_p = 0.5`

### Table 2: XP injection and recovery

`env:ks_bilby_2.1.1_26May23`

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

q=3 :100: :white_check_mark:
</td>
<td>BBH</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_7/M_30_q_3/k1_0_k2_0/run01/inj_xp_rec_bh_xp/home.html)

7-9 days
</td>
<td>

CIT:

/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_7/M_30_q_3/k1_0_k2_0/run01/inj_xp_rec_bh_xp
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=3 :100: :white_check_mark:
</td>
<td>

$`\kappa_s`$
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_7/M_30_q_3/k1_0_k2_0/run01/inj_xp_rec_ks_xp/home.html)

15-19 days
</td>
<td>

CIT:

/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_7/M_30_q_3/k1_0_k2_0/run01/inj_xp_rec_ks_xp
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
</table>


### 

### Table 1: XP injection, Pv2 recovery

<table>
<tr>
<th>Configuration</th>
<th>Run type</th>
<th>Results</th>
<th>LDG Cluster location</th>
<th>More investigation needed or not</th>
<th>Any other comments</th>
</tr>
<tr>
<td>

q=3 :100: :warning:
</td>
<td>BBH</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_7/M_30_q_3/k1_0_k2_0/run01/inj_xp_rec_bh_pv2/home.html)

6-7 days
</td>
<td>

CIT:

/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_7/M_30_q_3/k1_0_k2_0/run01/inj_xp_rec_bh_pv2
</td>
<td>No</td>
<td>chi_p not recovered.</td>
</tr>
<tr>
<td>

q=3 :100: :warning:
</td>
<td>

$`\kappa_s`$
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_7/M_30_q_3/k1_0_k2_0/run01/inj_xp_rec_ks_pv2/home.html)

11-13 days
</td>
<td>

CIT:

/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_7/M_30_q_3/k1_0_k2_0/run01/inj_xp_rec_ks_pv2
</td>
<td>No</td>
<td>Masses (except mchirp), spins (except chi_eff) not recovered.</td>
</tr>
</table>

</details>

<details>
<summary>

# Set 8: Positive Moderate `chi_eff`, high `chi_p`

</summary>

* Spin parameter set used
  * set 12: `a_1: 0.8964629161320617, a_2: 0.5314132102234569, theta_jn: 0.39711840342073884, phi_jl: 3.1945170866019432, tilt_1: 0.8960781608923547, tilt_2: 0.9245825256689585, phi_12: 0.12395407244736456`

## Total mass = 30, Fixed SNR = 40

Depending on the component masses, the spin angles mentioned above give different values of component spins, chi_eff, and chi_p. These are calculated to be as follows:

* `q = 3`
  * `'iota': 0.5149, 'S1x': 0.5524, 'S1y': 0.43, 'S1z': 0.56, 'S2x': 0.3, 'S2y': 0.3, 'S2z': 0.32`
  * `chi_eff = 0.5`
  * `chi_p = 0.7`

### Table 2: XP injection and recovery

`env: ks_bilby_2.1.1_26May23`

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

q=3 :100: :white_check_mark:
</td>
<td>BBH</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_8/M_30_q_3/k1_0_k2_0/run01/inj_xp_rec_bh_xp/home.html)

9-11 days
</td>
<td>

CIT:

/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_8/M_30_q_3/k1_0_k2_0/run01/inj_xp_rec_bh_xp
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
<tr>
<td>

q=3 :100: :white_check_mark:
</td>
<td>

$`\kappa_s`$
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_8/M_30_q_3/k1_0_k2_0/run01/inj_xp_rec_ks_xp/home.html)

17-20 days
</td>
<td>

CIT:

/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_8/M_30_q_3/k1_0_k2_0/run01/inj_xp_rec_ks_xp
</td>
<td>No</td>
<td>All parameters recovered.</td>
</tr>
</table>


### 

### Table 1: XP injection, Pv2 recovery

`env: ks_bilby_2.1.1_26May23`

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

q=3 :100: :warning:
</td>
<td>BBH</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_8/M_30_q_3/k1_0_k2_0/run01/inj_xp_rec_bh_pv2/home.html)

6-9 days
</td>
<td>

CIT:

/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_8/M_30_q_3/k1_0_k2_0/run01/inj_xp_rec_bh_pv2
</td>
<td>No</td>
<td>chi_p not recovered, chi_eff recovered on border.</td>
</tr>
<tr>
<td>

q=3 :100: :warning:
</td>
<td>

$`\kappa_s`$
</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_8/M_30_q_3/k1_0_k2_0/run01/inj_xp_rec_ks_pv2/home.html)

14-17 days
</td>
<td>

CIT:

/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/Prod_runs_set_8/M_30_q_3/k1_0_k2_0/run01/inj_xp_rec_ks_pv2
</td>
<td>No</td>
<td>Spins, kappa not recovered.</td>
</tr>
</table>

</details>

