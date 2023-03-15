[[_TOC_]]

This page details the HM and precession implementation of the spin-induced quadrupole moment test. Derived from [here](https://git.ligo.org/walter-delpozzo/cbc-review-wiki/-/wikis/Example-pipeline-review-page).

# Description of pipeline

Spinning compact objects get deformed due to their own spins leading to quadrupole and higher multipole moments. These moments get encoded in the post-Newtonian gravitational waveforms through the spin terms at different PN orders. In the state of art PN spinning waveform, Spin-induced quadrupole appears at 2PN and 3PN in LALSimulation. If the compact object is a BH, the multipole moments should be given by no-hair conjecture. Hence by accurately measuring this effect, we can test whether the high mass compact binaries we have detected so far are indeed BHs and hence constrain the allowed parameter space for BH mimickers.

# Purpose of pipeline

To perform injections and real event runs with XP/XPHM waveforms and constrain the SIQM parameter.

# Review

## Reviewee

- @divyajyoti.nln

## Reviewers

- @anuradha.gupta
- @ish.gupta
- @aditya.vijaykumar

## Details of the LALSiumation review

- Review branch: https://git.ligo.org/nv.krishnendu/lalsuite/-/tree/siqm_xp/

## Code change details

| File name | Lines modified | Reason for this modification | Reviewer | Comments | Final status |
|-----------|----------------|------------------------------|----------|----------|--------------|
|  |  |  |  |  |  |

## Analysis review: Parameter Estimation

- Brief summary of test runs: [Wiki page](https://git.ligo.org/divyajyoti.nln/siqm-hm-and-precession/-/wikis/Test-injections-XPHM/Brief-Summary-(PE-runs))
- [Comparisons between old and new installation](https://git.ligo.org/divyajyoti.nln/siqm-hm-and-precession/-/wikis/Test-injections-XPHM/Brief-Summary-(Comparison-between-various-envs))
- [Ongoing production runs](https://git.ligo.org/divyajyoti.nln/siqm-hm-and-precession/-/wikis/Production-runs)

## Other details

- No separate Bilby review is required

# Link to review telecons minutes

# Final review statement