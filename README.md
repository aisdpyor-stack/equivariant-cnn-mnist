# Equivariant Neural Networks: Symmetry, Generalization, and Group Restriction
**University of Amsterdam · May 2026 · Yu Zhou**

Our team studied E(2)-equivariant steerable convolutional networks from representation-theoretic foundations through controlled benchmarks and an application to galaxy-morphology classification.

**Team roles:** I led the group's literature review and internal seminar on Weiler & Cesa (2019), designed and ran the controlled 2×2 equivariance benchmarks and `C4 → {e}` group-restriction (symmetry-breaking) experiments, wrote the technical report, and contributed to conceptual discussions on the galaxy-morphology track. Jane Kukler led the galaxy-morphology experiments and Ray Tune hyperparameter tuning, and Mark Volin developed the theoretical presentation slides, NumPy intertwining checks, and final interactive slideshow. See [TEAM_PROJECT.md](docs/TEAM_PROJECT.md) and [CONTRIBUTIONS.md](CONTRIBUTIONS.md) for the full breakdown.

This repository is a personal fork of [ajanekukler-droid/e2cnn](https://github.com/ajanekukler-droid/e2cnn), built on [QUVA-Lab/e2cnn](https://github.com/QUVA-Lab/e2cnn).

## Start here
- [Team slides](reports/team_presentation.pdf) · [Team contribution summary](reports/team_contributions_public.pdf) · [Galaxy results](docs/GALAXY_RESULTS.md)
- [Team project overview](docs/TEAM_PROJECT.md)
- [Main experiment notebook](notebooks/mnist_equivariance.ipynb): CNN/C4 comparisons and the 6/9 restriction study
- [Initial CNN baseline](notebooks/cnn_baseline.ipynb)
- [Personal contributions and commit history](CONTRIBUTIONS.md)
- [Results and notes](docs/RESULTS.md) · [Running the notebooks](docs/REPRODUCIBILITY.md)
- [Technical report](archive/source/ML4PA_project_files2027_YUZHOU/Technical_Section.pdf) · [Presentation](archive/source/ML4PA_project_files2027_YUZHOU/Technical_Section.pptx)

## Research questions
We investigated how E(2)-equivariant architectures improve rotation generalization while exposing the trade-off between global group invariance and orientation-sensitive labels (`6` vs. `9`), alongside Jane Kukler's extension of the framework to galaxy-morphology classification.

Specifically, I examined (1) how built-in C4 equivariance compares with rotation data augmentation across upright and rotated test regimes, and (2) how partial group restriction (`C4 → {e}`) before the final convolutional block preserves rotation-aware features while resolving 6↔9 orientation ambiguity.

## My contribution
- **Theoretical foundation & seminar:** Studied Chapters 1–2 of Weiler & Cesa ([arXiv:1911.08251](https://arxiv.org/abs/1911.08251)), authored reading notes on E(2) steerable representations, and delivered the internal seminar introducing the mathematical framework to the team.
- **Controlled 2×2 equivariance study:** Built an aligned ordinary CNN baseline and refactored the C4 steerable CNN experiment to evaluate all four combinations of architecture (CNN vs. C4 steerable CNN) and training regime (upright vs. rotation-augmented) on both upright and rotated test sets, tracking per-epoch learning curves and saving checkpoints.
- **Symmetry-breaking (`C4 → {e}`) analysis:** Implemented `RestrictedSteerableCNN` using `RestrictionModule` before the final convolutional block and quantified direct `6↔9` confusions across standard, C4-equivariant, and restricted models.
- **Technical communication & collaboration:** Authored the technical report and supporting presentation slides, and contributed to conceptual discussions on the galaxy-classification application.

See [CONTRIBUTIONS.md](CONTRIBUTIONS.md) for detailed file and commit links.

## Team galaxy-classification results
In the [team slides](reports/team_presentation.pdf) (pages 10 and 13), the equivariant model without rotation augmentation reaches **80.73% best test accuracy**, compared with **77.13%** for the rotation-augmented ordinary CNN. Jane led these experiments and the Ray Tune/ASHA search, and Mark built the final presentation. The galaxy training scripts and checkpoints are not included in this repository; see [GALAXY_RESULTS.md](docs/GALAXY_RESULTS.md) for details.

## MNIST results
Values below come from the saved outputs in the [original notebook](https://github.com/ajanekukler-droid/e2cnn/blob/52aee2880e1a46ec216e53df9ed5b735ba98dbd9/ML4PA_project_files2027_YUZHOU/ENN_baseline_adapted_and_69problem%20%282%29.ipynb).

| Model / training condition | Upright test accuracy | Rotated test accuracy |
|---|---:|---:|
| CNN / upright training | 99.35% | 46.68% |
| C4 steerable CNN / upright training | 97.59% | 86.51% |
| CNN / rotation augmentation | 96.53% | 96.83% |
| C4 steerable CNN / rotation augmentation | 94.22% | 97.60% |

These are single-run final evaluations from the first comparison stage (before the separate 6/9 retraining). Because test rotations are sampled randomly at evaluation time, later plots may show slightly different rotated-test values.

In the upright-trained 6/9 comparison, direct 6↔9 swaps were **100 / 1,967 (5.08%)** for the C4 model and **0 / 1,967** for both the standard CNN and the restricted `C4 → {e}` model. Note that these are single-run results and the models differ in parameter count, input masking, and pooling—see [RESULTS.md](docs/RESULTS.md) for details.

## Repository layout
```text
notebooks/        Curated notebooks (outputs cleared for clean re-runs)
docs/             Team roles, results, and reproduction notes
reports/          Team presentation and contribution summary
archive/source/   Original source snapshot, reports, and upstream code
CONTRIBUTIONS.md  Detailed contributions and commit links
LICENSE           Upstream BSD Clear license
```

## Attribution
This project builds on `e2cnn` by Maurice Weiler and Gabriele Cesa ([arXiv:1911.08251](https://arxiv.org/abs/1911.08251), [upstream README](archive/source/README.md), [LICENSE](LICENSE)). The team's steerable CNN implementation was adapted from Jane's initial setup.
