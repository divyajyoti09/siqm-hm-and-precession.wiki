[[_TOC_]]

This page contains SIQM runs performed with bilby for GWTC events.

Symbols used:

:100: : Run complete

:warning: : Difference in some posteriors compared to LI O3 runs.

:white_check_mark: : Posteriors are acceptable

:interrobang: : Needs investigation

:railway_car: : Prior railing

envs used:

* CIT: /home/divyajyoti.nln/anaconda3/envs/kappa_bilby_2Mar23_xp
  * nickname used in tables: `env:kappa_bilby_2Mar23_xp`
  * this env is a clone of the git branches:
  * https://git.ligo.org/nv.krishnendu/lalsuite/-/tree/siqm_xp for lal (this was updated in July 2022)
  * https://git.ligo.org/nv.krishnendu/bilby/-/tree/kappa_bilby_13June22_rebase for bilby

<details>
<summary>

## GW190412

</summary>

<table>
<tr>
<th>S.No.</th>
<th>Run type</th>
<th>Status</th>
<th>Results</th>
<th>rundir</th>
<th>Comments</th>
</tr>
<tr>
<td>

1\. :white_check_mark:
</td>
<td>bh_pv2</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW190412/bilby_runs/run01/bh_pv2/home.html)

2 days

[Comparison-with-LI-O3a-run](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW190412/run01/comparison_with_LI_O3a_run/bh_pv2/home.html)
</td>
<td>

<span dir="">CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW190412/bilby_runs/run01/bh_pv2</span>
</td>
<td>Posterior match well with O3a run.</td>
</tr>
<tr>
<td>

2\. :white_check_mark:
</td>
<td>ks_pv2</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW190412/bilby_runs/run01/ks_pv2/home.html)

2-4 days

[Comparison with LI-O3a-run](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW190412/run01/comparison_with_LI_O3a_run/ks_pv2/home.html)
</td>
<td>

<span dir="">CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW190412/bilby_runs/run01/ks_pv2</span>
</td>
<td>All posteriors are in good agreement.</td>
</tr>
<tr>
<td>

3\. :white_check_mark:
</td>
<td>bh_xp</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW190412/bilby_runs/run01/bh_xp/home.html)

2-3 days
</td>
<td>

<span dir="">CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW190412/bilby_runs/run01/bh\_</span>xp
</td>
<td>Posteriors agree well with Pv2.</td>
</tr>
<tr>
<td>

4\. :warning:
</td>
<td>ks_xp</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW190412/bilby_runs/run01/ks_xp/home.html)

3-4 days

[Comparison with ks_pv2](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW190412/bilby_runs/run01/Comparison_ks_pv2_xp/home.html)

[Comparison with LI O3a ks_pv2](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW190412/run01/comparison_with_LI_O3a_run/ks_pv2_xp/home.html)
</td>
<td>

<span dir="">CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW190412/bilby_runs/run01/</span>ks_xp
</td>
<td>There are some differences in the posteriors between LI O3a ks_pv2 run and this one.</td>
</tr>
<tr>
<td>

5\. :white_check_mark:
</td>
<td>bh_xphm</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW190412/bilby_runs/run01/bh_xphm/home.html)

3-4 days

[Comparison BBH Pv2-XP-XPHM](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW190412/bilby_runs/run01/Comparison_bh_pv2_xp_xphm/home.html)
</td>
<td>

<span dir="">CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW190412/bilby_runs/run01/bh\_</span>xphm
</td>
<td>XPHM posteriors for masses and spins are slightly shifted compared to Pv2 and XP.</td>
</tr>
<tr>
<td>

6\. :white_check_mark:
</td>
<td>ks_xphm</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW190412/bilby_runs/run01/ks_xphm/home.html)

6-8 days

[Comparison ks Pv2-XP-XPHM](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW190412/bilby_runs/run01/Comparison_ks_pv2_xp_xphm/home.html)

[Comparison with LI O3a ks_pv2](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW190412/run01/comparison_with_LI_O3a_run/ks_pv2_xphm/home.html)
</td>
<td>

<span dir="">CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW190412/bilby_runs/run01/</span>ks_xphm
</td>
<td>Posteriors are slightly shifted compared to LI O3 run.</td>
</tr>
<tr>
<td>

7\. :hourglass_flowing_sand: 
</td>
<td>bh_xhm</td>
<td>RUNNING</td>
<td>

</td>
<td>CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW190412/bilby_runs/run01/bh_xhm</td>
<td>

</td>
</tr>
<tr>
<td>

8\. :hourglass_flowing_sand: 
</td>
<td>ks_xhm</td>
<td>RUNNING</td>
<td>

</td>
<td>CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW190412/bilby_runs/run01/ks_xhm</td>
<td>

</td>
</tr>
</table>

dummy text
</details>

<details>
<summary>

## GW170608

</summary>

<table>
<tr>
<th>S.No.</th>
<th>Run type</th>
<th>Status</th>
<th>Results</th>
<th>rundir</th>
<th>Comments</th>
</tr>
<tr>
<td>

1\. :white_check_mark:
</td>
<td>bh_pv2</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW170608/bilby_runs/run01/bh_pv2/home.html)

2-3 days

[Comparison with LI-O3a-run](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW170608/run01/comparison_with_LI_O3a_run/bh_pv2/home.html)
</td>
<td>

<span dir="">CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW170608/bilby_runs/run01/bh\_</span>pv2
</td>
<td>Posteriors agree well with LI O3a run.</td>
</tr>
<tr>
<td>

2\. :white_check_mark:
</td>
<td>ks_pv2</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW170608/bilby_runs/run01/ks_pv2/home.html)

2-3 days

[Comparison with LI-O3a-run](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW170608/run01/comparison_with_LI_O3a_run/ks_pv2/home.html)
</td>
<td>

<span dir="">CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW170608/bilby_runs/run01/ks_pv2</span>
</td>
<td>Posteriors agree well with LI O3a run.</td>
</tr>
<tr>
<td>

3\.
</td>
<td>bh_xp</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW170608/bilby_runs/run01/bh_xp/home.html)

2-3 days
</td>
<td>

<span dir="">CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW170608/bilby_runs/run01/bh\_</span>xp
</td>
<td>

</td>
</tr>
<tr>
<td>

4\. :white_check_mark:
</td>
<td>ks_xp</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW170608/bilby_runs/run01/ks_xp/home.html)

3-5 days

[Comparison with LI-O3a_ks_pv2](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW170608/run01/comparison_with_LI_O3a_run/ks_pv2_xp/home.html)

[Comparison with ks_pv2](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW170608/bilby_runs/run01/Comparison_ks_pv2_xp/home.html)
</td>
<td>

<span dir="">CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW170608/bilby_runs/run01/</span>ks_xp
</td>
<td>Posteriors are in good agreement with the LI O3a ks_pv2 run.</td>
</tr>
<tr>
<td>

5\.
</td>
<td>bh_xphm</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW170608/bilby_runs/run01/bh_xphm/home.html)

5-7 days
</td>
<td>

<span dir="">CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW170608/bilby_runs/run01/bh\_</span>xphm
</td>
<td>

</td>
</tr>
<tr>
<td>

6. :white_check_mark:
</td>
<td>ks_xphm</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW170608/bilby_runs/run01/ks_xphm/home.html)

6-8 days

[Comparison with LI O3a ks_pv2](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW170608/run01/comparison_with_LI_O3a_run/ks_pv2_xphm/home.html)

[Comparison ks Pv2-XP-XPHM](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW170608/bilby_runs/run01/Comparison_ks_pv2_xp_xphm/home.html)
</td>
<td>

<span dir="">CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW170608/bilby_runs/run01/</span>ks_xphm
</td>
<td>Posteriors are in good agreement with LI O3a run. The ks posterior is more contrained on positive side compared to LI O3a Pv2 run.</td>
</tr>
</table>

dummy text
</details>

<details>
<summary>

## GW151226

</summary>

<table>
<tr>
<th>S.No.</th>
<th>Run type</th>
<th>Status</th>
<th>Results</th>
<th>rundir</th>
<th>Comments</th>
</tr>
<tr>
<td>

1\. :white_check_mark:
</td>
<td>bh_pv2</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW151226/bilby_runs/run01/bh_pv2/home.html)

1-2 days

[Comparison with LI-O3a-run](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW151226/run01/comparison_with_LI_O3a_run/bh_pv2/home.html)
</td>
<td>

CIT:

/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW151226/bilby_runs/run01/bh_pv2
</td>
<td>Posteriors agree well with LI O3a run.</td>
</tr>
<tr>
<td>

2\. :white_check_mark:
</td>
<td>ks_pv2</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW151226/bilby_runs/run01/ks_pv2/home.html)

2-4 days

[Comparison with LI-O3a-run](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW151226/run01/comparison_with_LI_O3a_run/ks_pv2/home.html)
</td>
<td>

CIT:

/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW151226/bilby_runs/run01/ks_pv2
</td>
<td>Posteriors agree well with LI O3a run.</td>
</tr>
<tr>
<td>

3\.
</td>
<td>bh_xp</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW151226/bilby_runs/run01/bh_xp/home.html)

2 days
</td>
<td>

CIT:

/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW151226/bilby_runs/run01/bh_xp
</td>
<td>

</td>
</tr>
<tr>
<td>

4\. :white_check_mark:
</td>
<td>ks_xp</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW151226/bilby_runs/run01/ks_xp/home.html)

3-6 days

[Comparison with ks_pv2](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW151226/bilby_runs/run01/Comparsion_ks_pv2_xp/home.html)

[Comparison with LI O3a ks_pv2 run](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW151226/run01/comparison_with_LI_O3a_run/ks_pv2_xp/home.html)
</td>
<td>CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW151226/bilby_runs/run01/ks_xp</td>
<td>Posteriors are largely in agreement with Pv2 run</td>
</tr>
<tr>
<td>

5\.
</td>
<td>bh_xphm</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW151226/bilby_runs/run01/bh_xphm/home.html)

6-8 days
</td>
<td>

<span dir="">CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW151226/bilby_runs/run01/bh_xp</span>hm
</td>
<td>

</td>
</tr>
<tr>
<td>

6. :white_check_mark:
</td>
<td>ks_xphm</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW151226/bilby_runs/run01/ks_xphm/home.html)

10-12 days

[Comparison with LI O3a ks_pv2 run](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW151226/run01/comparison_with_LI_O3a_run/ks_pv2_xphm/home.html)

[Comparison ks Pv2-XP-XPHM](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW151226/bilby_runs/run01/Comparison_ks_pv2_xp_xphm/home.html)
</td>
<td>

<span dir="">CIT: /home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/GW151226/bilby_runs/run01/ks_xp</span>hm
</td>
<td>Results are consistent with LI O3a run.</td>
</tr>
</table>

dummy text
</details>

<details>
<summary>

## S191204r

</summary>

<table>
<tr>
<th>S.No.</th>
<th>Run type</th>
<th>Status</th>
<th>Results</th>
<th>rundir</th>
<th>Comments</th>
</tr>
<tr>
<td>

1\. :white_check_mark:
</td>
<td>bh_pv2</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S191204r/run01/bh_pv2/home.html), [Comparison with O3b LI run](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S191204r/run01/comparison_with_LI_O3b_run/bh_pv2/home.html)
</td>
<td>/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S191204r/run01/bh_pv2</td>
<td>Posteriors are in very good agreement with the O3b LI run</td>
</tr>
<tr>
<td>

2\. :white_check_mark:
</td>
<td>ks_pv2</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S191204r/run01/ks_pv2/home.html),

[Comparison with O3b LI run](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S191204r/run01/comparison_with_LI_O3b_run/ks_pv2/home.html), [Comparison with BBH](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S191204r/run01/comparison_pv2_bbh_ks/home.html)
</td>
<td>/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S191204r/run01/ks_pv2</td>
<td>Posteriors are in very good agreement with the O3b LI run</td>
</tr>
<tr>
<td>

3\. :white_check_mark:
</td>
<td>bh_xp</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S191204r/run01/bh_xp/home.html), [Comparison with BBH Pv2](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S191204r/run01/comparison_bbh_pv2_xp/home.html)
</td>
<td>/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S191204r/run01/bh_xp</td>
<td>Posteriors are in good agreement with BBH Pv2 run.</td>
</tr>
<tr>
<td>

4\. :white_check_mark:
</td>
<td>ks_xp</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S191204r/run01/ks_xp/home.html)

[Comparison with Pv2](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S191204r/run01/comparison_ks_pv2_xp/home.html)

[Comparison with BBH](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S191204r/run01/comparison_xp_bbh_ks/home.html)
</td>
<td>/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S191204r/run01/ks_xp</td>
<td>Posteriors are in good agreement with ks Pv2 run.</td>
</tr>
<tr>
<td>

5\.
</td>
<td>bh_xphm</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/S191204r/bilby_runs/run01/bh_xphm/home.html)
</td>
<td>/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/S191204r/bilby_runs/run01/bh_xphm</td>
<td>

</td>
</tr>
<tr>
<td>

6\. :white_check_mark:
</td>
<td>ks_xphm</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/S191204r/bilby_runs/run01/ks_xphm/home.html)

[Comparison with LI-O3b-ks_pv2](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/S191204r/bilby_runs/run01/comparison_with_LI_O3b_run/ks_pv2_xphm/home.html)
</td>
<td>/home/divyajyoti.nln/SIQM_HM/runs_ks_bilby_2.1.1_26May23/real_event_runs/S191204r/bilby_runs/run01/ks_xphm</td>
<td>Posteriors are in good agreement with LI run.</td>
</tr>
</table>

dummy text
</details>

<details>
<summary>

## S200225q

</summary>

<table>
<tr>
<th>S.No.</th>
<th>Run type</th>
<th>Status</th>
<th>Results</th>
<th>rundir</th>
<th>Comments</th>
</tr>
<tr>
<td>

1. :warning: :railway_car:
</td>
<td>bh_pv2</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S200225q/run01/bh_pv2/home.html)

[Comparison with O3b LI run](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S200225q/run01/comparison_with_LI_O3b_run/bh_pv2/home.html)
</td>
<td>/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S200225q/run01/bh_pv2</td>
<td>Bilby run has very low SNR hence posteriors are very spread out. Prior railing in mass parameters.</td>
</tr>
<tr>
<td>

2. :interrobang: :railway_car:
</td>
<td>ks_pv2</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S200225q/run01/ks_pv2/home.html)

[Comparison with BBH](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S200225q/run01/comparison_pv2_bbh_ks/home.html)

[Comparison with O3b LI run](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S200225q/run01/comparison_with_LI_O3b_run/ks_pv2/home.html)
</td>
<td>/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S200225q/run01/ks_pv2</td>
<td>Prior railing in masses, kappa not recovered.</td>
</tr>
<tr>
<td>

3. :interrobang: :railway_car:
</td>
<td>bh_xp</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S200225q/run01/bh_xp/home.html)

[Comparison with Pv2](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S200225q/run01/comparison_bbh_pv2_xp/home.html)
</td>
<td>/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S200225q/run01/bh_xp</td>
<td>

</td>
</tr>
<tr>
<td>

4. :interrobang:
</td>
<td>ks_xp</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S200225q/run01/ks_xp/home.html)

[Comparison with Pv2](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S200225q/run01/comparison_ks_pv2_xp/home.html)

[Comparison with BBH](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S200225q/run01/comparison_xp_bbh_ks/home.html)
</td>
<td>/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S200225q/run01/ks_xp</td>
<td>kappa not recovered.</td>
</tr>
</table>

dummy text
</details>

<details>
<summary>

## S191129u

</summary>

<table>
<tr>
<th>S.No.</th>
<th>Run type</th>
<th>Status</th>
<th>Results</th>
<th>rundir</th>
<th>Comments</th>
</tr>
<tr>
<td>

1. :white_check_mark:
</td>
<td>bh_pv2</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S191129u/run01/bh_pv2/home.html)

[Comparison with O3b LI run](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S191129u/run01/comparison_with_LI_O3b_run/bh_pv2/home.html)
</td>
<td>/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S191129u/run01/bh_pv2</td>
<td>Posteriors are in very good agreement with the O3b LI run</td>
</tr>
<tr>
<td>

2. :white_check_mark:
</td>
<td>ks_pv2</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S191129u/run01/ks_pv2/home.html)

[Comparison with O3b LI run](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S191129u/run01/comparison_with_LI_O3b_run/ks_pv2/home.html)
</td>
<td>/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S191129u/run01/ks_pv2</td>
<td>Posteriors are in very good agreement with the O3b LI run.</td>
</tr>
<tr>
<td>

3. :white_check_mark:
</td>
<td>bh_xp</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S191129u/run01/bh_xp/home.html)

[Comparison with Pv2](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S191129u/run01/comparison_bbh_pv2_xp/home.html)
</td>
<td>/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S191129u/run01/bh_xp</td>
<td>

</td>
</tr>
<tr>
<td>

4. :warning:
</td>
<td>ks_xp</td>
<td>COMPLETE</td>
<td>

[Results-page](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S191129u/run01/ks_xp/home.html)

[Comparison with Pv2](https://ldas-jobs.ligo.caltech.edu/\~divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S191129u/run01/comparison_ks_pv2_xp/home.html)
</td>
<td>/home/divyajyoti.nln/SIQM_HM/runs_kappa_bilby_2Mar23_xp/real_event_runs/O3b_events/bilby_runs/S191129u/run01/ks_xp</td>
<td>Comparion shows that there is some difference in chi_eff and kappa parameters. Some of the mass parameters are also slightly different.</td>
</tr>
</table>

dummy text
</details>

