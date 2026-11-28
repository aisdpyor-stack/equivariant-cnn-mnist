# Team project: theory, benchmarks, and galaxy morphology

**University of Amsterdam · ML Course 2026 · Yu Zhou, Jane Kukler, and Mark Volin**

Our team combined representation-theoretic background, controlled MNIST experiments, and a galaxy-morphology classification application. The [contribution summary](../reports/team_contributions_public.pdf) (22 May 2026) and [15-page presentation](../reports/team_presentation.pdf) document the overall project and results.

## Team roles
| Team member | Contribution |
|---|---|
| **Yu Zhou** | Read and summarized the first two chapters of Weiler & Cesa's paper and gave an internal talk; trained ordinary and C4 CNNs under upright and rotated conditions, aligned settings with Jane's C8 reference architecture, and studied 6/9 ambiguity using group restriction; also participated in conceptual discussions on the galaxy application |
| **Jane Kukler** | Worked through e2cnn tutorials and built a C8 MNIST reference model; implemented and trained ordinary and equivariant CNNs on galaxy-morphology data; ran Ray Tune searches; produced confusion matrices, learning curves, and test-accuracy plots; kept meeting notes |
| **Mark Volin** | Developed the theoretical exposition (group representations, Schur's lemma, SO(2) irreps, kernel constraints, and Clebsch-Gordan/Wigner-Eckart connections); wrote NumPy intertwining checks; built the final interactive HTML presentation |

My supporting report and slides in `archive/source/` cover the MNIST work and reading notes, separate from Mark's final interactive team slideshow.

## Galaxy-classification application
The presentation (pages 10 and 13) compares ordinary CNNs and a C8-equivariant network on galaxy morphology, with and without rotation augmentation, along with test-accuracy curves and a confusion matrix. Page 14 covers Ray Tune + ASHA tuning over learning rate, weight decay, batch size, and maximum frequency. See [GALAXY_RESULTS.md](GALAXY_RESULTS.md) for the reported metrics.

## Repository materials
- [MNIST notebooks](../notebooks/) and [commit history](../CONTRIBUTIONS.md)
- [Team presentation PDF](../reports/team_presentation.pdf)
- [Contribution summary](../reports/team_contributions_public.pdf)
- [Source notes](SOURCE_EVIDENCE.md)

Since the galaxy training scripts and checkpoints are not part of this repository, that track is documented here through the team presentation rather than executable code.
