# Equivariant Neural Networks: MNIST Benchmarks and Galaxy Classification
**University of Amsterdam · May 2026 · Yu Zhou**

Our team studied equivariant neural networks across two complementary tracks: controlled handwritten-digit benchmarks on MNIST and an application to galaxy-morphology classification.

**Team roles:** I led the MNIST benchmarking and orientation-ambiguity experiments. Jane Kukler led the galaxy-classification implementation (with my participation in conceptual discussions), and Mark Volin developed the theoretical exposition, NumPy representation checks, and final interactive presentation. See [TEAM_PROJECT.md](docs/TEAM_PROJECT.md) for the full team overview.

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
We explored how symmetry-aware models help with image classification—using MNIST to examine rotation generalization and orientation-sensitive digits (`6` vs. `9`), alongside Jane Kukler's galaxy-morphology experiments on astronomical images.

In my MNIST work, I compared ordinary CNNs and C4-equivariant steerable CNNs under upright and rotation-augmented training, then applied group restriction to handle 6/9 orientation ambiguity.

## My contribution
- Read and summarized the first two chapters of Weiler & Cesa (2019) and gave an internal team presentation.
- Led the MNIST benchmarking track and participated in conceptual discussions on the galaxy-classification application.
- Built an ordinary CNN baseline and aligned its architecture and training settings with the team's steerable CNN setup.
- Refactored the steerable CNN experiment and ran a 2×2 comparison: ordinary vs. C4 CNN, trained on upright vs. rotation-augmented data and tested on both.
- Added per-epoch accuracy tracking, comparison plots, and model checkpoints.
- Implemented and evaluated C4-to-trivial-group (`C4 → {e}`) restriction before the last convolutional block, along with a direct 6↔9 confusion analysis.
- Wrote paper-reading notes, a technical report, and supporting slides.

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
