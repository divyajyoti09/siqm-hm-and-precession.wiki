[[_TOC_]]

This page details the HM and precession implementation of the spin-induced quadrupole moment test. Derived from [here](https://git.ligo.org/walter-delpozzo/cbc-review-wiki/-/wikis/Example-pipeline-review-page).

# Description of pipeline

Spinning compact objects get deformed due to their own spins leading to quadrupole and higher multipole moments. These moments get encoded in the post-Newtonian gravitational waveforms through the spin terms at different PN orders. In the state of art PN spinning waveform, Spin-induced quadrupole appears at 2PN and 3PN in LALSimulation. If the compact object is a BH, the multipole moments should be given by no-hair conjecture. Hence by accurately measuring this effect, we can test whether the high mass compact binaries we have detected so far are indeed BHs and hence constrain the allowed parameter space for BH mimickers.

# Purpose of pipeline

To perform injections and real event runs with XP/XPHM waveforms and constrain the SIQM parameter.

# Review

* [Review page](https://git.ligo.org/waveforms/reviews/imrphenomx/-/wikis/home) of PhenomX models

## Reviewee

- @divyajyoti.nln

## Reviewers

- @anuradha.gupta
- @ish.gupta
- @aditya.vijaykumar

## Details of the LALSimulation review

- Review branch: https://git.ligo.org/divyajyoti.nln/lalsuite/-/tree/siqm_xp_review
  * This branch was forked from lalsuite/master at tag of [lalsuite-v7.13](https://git.ligo.org/lscsoft/lalsuite/-/tree/lalsuite-v7.13)
  * Then the changes from Krishnendu's git branch [siqm_xp](https://git.ligo.org/nv.krishnendu/lalsuite/-/tree/siqm_xp) were committed.

## Code change details

<table>
<tr>
<th>File name</th>
<th>Lines modified</th>
<th>Reason for this modification</th>
<th>Reviewer</th>
<th>Comments</th>
<th>Final status</th>
</tr>
<tr>
<td>lalsimulation/lib/LALSimIMRPhenomX_internals.c</td>
<td>

[152](https://git.ligo.org/divyajyoti.nln/lalsuite/-/commit/0e1cf4b247291d21b54a0d940282ab82606e4318#67ab7c7b025cff9f92e2754e247afa3ee2f6d587_152_152 "edited LALSimIMRPhenomX files to include SIQM terms")

[960](https://git.ligo.org/divyajyoti.nln/lalsuite/-/commit/0e1cf4b247291d21b54a0d940282ab82606e4318#67ab7c7b025cff9f92e2754e247afa3ee2f6d587_959_960 "edited LALSimIMRPhenomX files to include SIQM terms")

[1618](https://git.ligo.org/divyajyoti.nln/lalsuite/-/commit/0e1cf4b247291d21b54a0d940282ab82606e4318#67ab7c7b025cff9f92e2754e247afa3ee2f6d587_1615_1618 "edited LALSimIMRPhenomX files to include SIQM terms")-[1619](https://git.ligo.org/divyajyoti.nln/lalsuite/-/commit/0e1cf4b247291d21b54a0d940282ab82606e4318#67ab7c7b025cff9f92e2754e247afa3ee2f6d587_1615_1619 "edited LALSimIMRPhenomX files to include SIQM terms")

[1664](https://git.ligo.org/divyajyoti.nln/lalsuite/-/commit/0e1cf4b247291d21b54a0d940282ab82606e4318#67ab7c7b025cff9f92e2754e247afa3ee2f6d587_1658_1664 "edited LALSimIMRPhenomX files to include SIQM terms")

[1680](https://git.ligo.org/divyajyoti.nln/lalsuite/-/commit/de36ee4b6dc56919e6c56d2d7d262f107c5155b5#67ab7c7b025cff9f92e2754e247afa3ee2f6d587_1681_1680 "type fix from decimals to fractions in LALSimIMRPhenomX_internals.c")-[1691](https://git.ligo.org/divyajyoti.nln/lalsuite/-/commit/ba133ceefc11f8a636427665ce460be15fff047f#67ab7c7b025cff9f92e2754e247afa3ee2f6d587_1692_1691 "rearranging terms in LALSimIMRPhenomX_internals.c")

[2424](https://git.ligo.org/divyajyoti.nln/lalsuite/-/commit/0e1cf4b247291d21b54a0d940282ab82606e4318#67ab7c7b025cff9f92e2754e247afa3ee2f6d587_2416_2424 "edited LALSimIMRPhenomX files to include SIQM terms")

[2428](https://git.ligo.org/divyajyoti.nln/lalsuite/-/commit/0e1cf4b247291d21b54a0d940282ab82606e4318#67ab7c7b025cff9f92e2754e247afa3ee2f6d587_2420_2428 "edited LALSimIMRPhenomX files to include SIQM terms")

[2430](https://git.ligo.org/divyajyoti.nln/lalsuite/-/commit/0e1cf4b247291d21b54a0d940282ab82606e4318#67ab7c7b025cff9f92e2754e247afa3ee2f6d587_2422_2430 "edited LALSimIMRPhenomX files to include SIQM terms")
</td>
<td>Including SIQM terms in the PhenomX waveform code.</td>
<td>

</td>
<td>

</td>
<td>

</td>
</tr>
<tr>
<td>lalsimulation/lib/LALSimIMRPhenomX_internals.h</td>
<td>

[169](https://git.ligo.org/divyajyoti.nln/lalsuite/-/commit/0e1cf4b247291d21b54a0d940282ab82606e4318#7f6fffd7b2b1b13bdea5c59c50f8fa62f9beab01_169_169 "edited LALSimIMRPhenomX files to include SIQM terms")
</td>
<td>Including SIQM terms in the PhenomX waveform code.</td>
<td>

</td>
<td>

</td>
<td>

</td>
</tr>
<tr>
<td>lalsimulation/lib/LALSimIMRPhenomX_precession.c</td>
<td>

[80](https://git.ligo.org/divyajyoti.nln/lalsuite/-/commit/0e1cf4b247291d21b54a0d940282ab82606e4318#f01aee1f641d9920ff152453add2ec84687a181d_80_80 "edited LALSimIMRPhenomX files to include SIQM terms")
</td>
<td>Including SIQM terms in the PhenomX waveform code.</td>
<td>

</td>
<td>

</td>
<td>

</td>
</tr>
<tr>
<td>lalsimulation/lib/LALSimInspiral.c</td>
<td>

[7085](https://git.ligo.org/divyajyoti.nln/lalsuite/-/commit/3087e1a255752c09cc569e164f7ff232067d5e53#a00bb572cea48aa5fe089b2c4fb4d41d058b57b1_7089_7085 "fix to LALSimInspiral.c")-[7088](https://git.ligo.org/divyajyoti.nln/lalsuite/-/commit/3087e1a255752c09cc569e164f7ff232067d5e53#a00bb572cea48aa5fe089b2c4fb4d41d058b57b1_7089_7088 "fix to LALSimInspiral.c")
</td>
<td>Updating the file to include the above changes.</td>
<td>

</td>
<td>

</td>
<td>

</td>
</tr>
</table>

## Waveform Tests

| Test | Description | Reviewer | Applies to | Issues | :white_check_mark: or :x: |
|------|-------------|----------|------------|--------|---------------------------|
| Standard waveform tests | Basic tests to check the WF generation is various regions of parameter space |  | XAS/XHM/XP/XPHM |  |  |
| Changes do not modify other approximants | Mismatch between WFs from master branch and review branch |  | XAS/XHM/XP/XPHM |  |  |
| Consistency with BBH limit of SIQM parameter | Putting $`\kappa_s=0`$ reproduces BBH waveform |  | XAS/XHM/XP/XPHM |  |  |
| XHM consistency with XAS | Taking `mode_array=\\\[\\\[2,2\\\], \\\[2,-2\\\]\\\]` for XHM reproduces XAS. |  | XAS/XHM |  |  |
| XP consistency with XAS | Aligned spin limit of XP reproduces XAS |  | XAS/XP |  |  |
| XPHM consistency with XAS/XP/XHM | Dominant mode and aligned spin limits for XPHM reproduce respective waveforms |  | XAS/XHM/XP/XPHM |  |  |
| Consistency with other approximants | Consistency between XAS/PhenomD, XP/Pv2/Pv3, XHM/PhenomHM, XPHM/Pv3HM |  | XAS/XHM/XP/XPHM |  |  |

## Analysis review: Parameter Estimation

- Brief summary of test runs: [Wiki page](https://git.ligo.org/divyajyoti.nln/siqm-hm-and-precession/-/wikis/Test-injections-XPHM/Brief-Summary-(PE-runs))
- [Comparisons between old and new installation](https://git.ligo.org/divyajyoti.nln/siqm-hm-and-precession/-/wikis/Test-injections-XPHM/Brief-Summary-(Comparison-between-various-envs))
- [Ongoing production runs](https://git.ligo.org/divyajyoti.nln/siqm-hm-and-precession/-/wikis/Production-runs)

## Other details

- No separate Bilby review is required

# Link to review telecons minutes

[21st March, 2023](https://git.ligo.org/divyajyoti.nln/siqm-hm-and-precession/-/wikis/Review-of-HM-and-precession-implementation/telecon-210323)

# Final review statement