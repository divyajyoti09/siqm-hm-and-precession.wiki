[[_TOC_]]

Here we discuss a brief summary of the findings from the PhenomXP/PhenomXPHM comparisons to IMRPhenomPv2 results

# Comprehensive Summary of all runs

# PhenomXP-XPHM comparisons

- We use the latest siqm_xp branch with the previous: latest commit [here](https://git.ligo.org/nv.krishnendu/lalsuite/-/commit/d132237fa9015408ebac8437be94bfdfac6652ea "rewriting the 3pn ss so term")
- The bilby implementation of spin-induced quadrupole moments is used for PE
- The `old` case is from this [version of kappa_bilby](https://git.ligo.org/nv.krishnendu/bilby/-/tree/kappa_bilby_03May2021) and the `new` case is from this version of [kappa_lambda](https://git.ligo.org/nv.krishnendu/bilby/-/tree/kappa_bilby_13June22_rebase)

## HM precessing spin injection and recovery: ks symmetric prior. XPHM vs XP vs Pv2

### SIQM run

[Comparison page XPHM-XP-Pv2](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/comparison_ks_pv2_xp_xphm/home.html)

| chi_eff | m_chirp |
|---------|---------|
| ![combined_1d_posterior_chi_eff](uploads/fd8cbfac083b577ab5615b33cc6c10c6/combined_1d_posterior_chi_eff.png) | ![combined_1d_posterior_chirp_mass](uploads/c8ce39c21a9936d82090fcf10b04e05e/combined_1d_posterior_chirp_mass.png) |

#### ks

![combined_1d_posterior_dQuadMonS](uploads/19bd474d32a3c17dcac4efbc4c29c73c/combined_1d_posterior_dQuadMonS.png)

## Precessing spin injection and recovery: ks symmetric prior. Pv2 vs XP

### BBH run

[Comparison page XP-Pv2](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/comparison_bh_pv2_xp/home.html)

| chi_eff | m_chirp |
|---------|---------|
| ![combined_bh_pv2_xp_1d_posterior_chi_eff](uploads/a0c29cec0d72bcac6d5447c2bb04ab6e/combined_bh_pv2_xp_1d_posterior_chi_eff.png) | ![combined_bh_pv2_xp_1d_posterior_chirp_mass](uploads/bacaac78515b73af2d9584b5487e2e5c/combined_bh_pv2_xp_1d_posterior_chirp_mass.png) |

### SIQM run

[Comparison page XP-Pv2](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run13/comparison_ks_pv2_xp/home.html)

| chi_eff | m_chirp |
|---------|---------|
| ![combined_ks_pv2_xp_1d_posterior_chi_eff](uploads/f9332ded4843bc3a18c81821d6a8a666/combined_ks_pv2_xp_1d_posterior_chi_eff.png) | ![combined_ks_pv2_xp_1d_posterior_chirp_mass](uploads/9a5f778e037d7cff476a9928f79bba6f/combined_ks_pv2_xp_1d_posterior_chirp_mass.png) |

#### ks

![combined_ks_pv2_xp_1d_posterior_dQuadMonS](uploads/e88063705a0ed7adfe8ba0b70b459138/combined_ks_pv2_xp_1d_posterior_dQuadMonS.png)

## Precessing spin injection and recovery: ks positive prior. Pv2 vs XP

### SIQM run

[Comparison page Pv2-XP](https://ldas-jobs.ligo-wa.caltech.edu/\~divyajyoti.nln/SIQM_HM/test_run_kappa_bilby_20July22/run12/comparison_ks_positive_prior_pv2_xp/home.html)

| chi_eff | m_chirp |
|---------|---------|
| ![combined_ks_pv2_xp_1d_posterior_chi_eff](uploads/b69d8c10a0d55b1394a30f0a7aa195f6/combined_ks_pv2_xp_1d_posterior_chi_eff.png) | ![combined_ks_pv2_xp_1d_posterior_chirp_mass](uploads/16c6877f65ef0d985aa6082722e7d4c3/combined_ks_pv2_xp_1d_posterior_chirp_mass.png) |

#### ks

![combined_ks_pv2_xp_1d_posterior_dQuadMonS](uploads/431c5da1da340b2313ba9bde6f3178ff/combined_ks_pv2_xp_1d_posterior_dQuadMonS.png)

## Summary

```
 - 
```

## To-Do

```
 - 
```