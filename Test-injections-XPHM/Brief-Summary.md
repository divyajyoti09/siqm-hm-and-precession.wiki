[[_TOC_]]

Here we discuss a brief summary of the findings from the PhenomXP/PhenomXPHM comparisons to IMRPhenomPv2 results

# PhenomXP comparisons
## Waveform plots
   - SIQM_XP implementation details
     - By default spin-induced quadrupole moment terms are not present with IMRPhenomX family models. Unlike IMRPhenomPv3, Pv3HM etc., where the inspiral phase is the [TaylorF2 PNCoeffiecients phase](https://git.ligo.org/nv.krishnendu/lalsuite/-/blob/master/lalsimulation/lib/LALSimInspiralPNCoefficients.c)
     - We change the original [PhenomX-original-LALSimIMRPhenomX_internals.c](https://git.ligo.org/nv.krishnendu/lalsuite/-/blob/master/lalsimulation/lib/LALSimIMRPhenomX_internals.c#L1657-1682) to [PhenomX-siqm-xp-LALSimIMRPhenomX_internals.c](https://git.ligo.org/nv.krishnendu/lalsuite/-/blob/siqm_xp/lalsimulation/lib/LALSimIMRPhenomX_internals.c#L1661-1696). More details about this addition will be discussed elsewhere. 
     - This patch is reviewed by @sayantani.datta and @divyajyoti.nln, and implanted by @nv.krishnendu 
     - The last bug was fixed with this [commit](https://git.ligo.org/nv.krishnendu/lalsuite/-/commit/d132237fa9015408ebac8437be94bfdfac6652ea), basically, there was a numerical error propagation entirely coming from the way the terms were copied from the Mathematica notebook to the c file. 
     - From the last bug-fix, our main comparison plots are below.
       - Low spinning case
       - ![wf_phase_ks_100_low_spins](uploads/40d08253a04d3e5c471364c22f60caeb/wf_phase_ks_100_low_spins.png)
       - High spinning case
       - ![wf_phase_ks_100_high_spins](uploads/54869d9123e86d580a52631ae99449ac/wf_phase_ks_100_high_spins.png)
       - BBH case
       - ADD
     - Other plots can be found from [this link](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/compare_envs_kappa_bilby_4Jan2022_4July2022/waveform_plots/)
     - Contact @divyajyoti.nln for any further questions
     - Main findings:
       - The last bug fix has not affected the waveform plots
       - We need to understand the waveform differences better

## Parameter estimation results

   - We compare the latest siqm_xp branch with the previous: latest commit [here](https://git.ligo.org/nv.krishnendu/lalsuite/-/commit/d132237fa9015408ebac8437be94bfdfac6652ea)
   - The bilby implementation of spin-diced quadrupole moments is used for PE
   - The `old` case is from this [version of kappa_bilby](https://git.ligo.org/nv.krishnendu/bilby/-/tree/kappa_bilby_03May2021) and the `new` case is from this version of [kappa_lambda](https://git.ligo.org/nv.krishnendu/bilby/-/tree/kappa_bilby_13June22_rebase)
   - All the comparison pages are accessible from this [link](https://ldas-jobs.ligo.caltech.edu/~divyajyoti.nln/SIQM_HM/compare_envs_kappa_bilby_4Jan2022_20July22/)
   
#### ks_positivePrior_PhenomPv2
- ![mc_pv2_ksP](uploads/59a91742e0102abfa1304942fa77400f/mc_pv2_ksP.png)
- ![q_pv2_ksP](uploads/e26170ad057e73079b4dfb23da42ed3e/q_pv2_ksP.png)
- ![chieff_pv2_ksP](uploads/e26170ad057e73079b4dfb23da42ed3e/chieff_pv2_ksP.png)
- ![chip_pv2_ksP](uploads/e26170ad057e73079b4dfb23da42ed3e/chip_pv2_ksP.png)
#### ks_symmetricPrior_PhenomPv2
![mc_pv2_ksS](uploads/59a91742e0102abfa1304942fa77400f/mc_pv2_ksS.png)
![q_pv2_ksS](uploads/e26170ad057e73079b4dfb23da42ed3e/q_pv2_ksS.png)
![chieff_pv2_ksS](uploads/e26170ad057e73079b4dfb23da42ed3e/chieff_pv2_ksS.png)
![chip_pv2_ksS](uploads/e26170ad057e73079b4dfb23da42ed3e/chip_pv2_ksS.png)
#### ks_positivePrior_PhenomXP
![mc_xp_ksP](uploads/59a91742e0102abfa1304942fa77400f/mc_xp_ksP.png)
![q_xp_ksP](uploads/e26170ad057e73079b4dfb23da42ed3e/q_xp_ksP.png)
![chieff_xp_ksP](uploads/e26170ad057e73079b4dfb23da42ed3e/chieff_xp_ksP.png)
![chip_xp_ksP](uploads/e26170ad057e73079b4dfb23da42ed3e/chip_xp_ksP.png)
#### ks_symmetricPrior_PhenomXP
![mc_xp_ksS](uploads/59a91742e0102abfa1304942fa77400f/mc_xp_ksS.png)
![q_xp_ksS](uploads/e26170ad057e73079b4dfb23da42ed3e/q_xp_ksS.png)
![chieff_xp_ksS](uploads/e26170ad057e73079b4dfb23da42ed3e/chieff_xp_ksS.png)
![chip_xp_ksS](uploads/e26170ad057e73079b4dfb23da42ed3e/chip_xp_ksS.png)
#### Summary
     - The last bug-fix doesn't affect PhenomXP results
     - We may still investigate the differences: 
#### To-Do
     - Why phenompv2 results have changed from the previous installation to this one
     - Lunch more cases for PhenomXP 