# Equivariant Neural Networks: MNIST Benchmarks and Galaxy Classification
**Collaborative project · May 2026 · Yu Zhou's experimental portfolio**

Our team studied equivariant neural networks through two complementary workstreams: controlled handwritten-digit benchmarks and an application to galaxy classification from astronomical images.

**Team roles:** I led the MNIST benchmarking and orientation-ambiguity experiments. Jane Kukler led the galaxy-classification implementation, and I also contributed to conceptual discussions for that application. The curated code in this repository documents my MNIST work; the broader team scope and division of work are described in [TEAM_PROJECT.md](docs/TEAM_PROJECT.md). Mark Volin contributed the theoretical exposition, NumPy representation checks and final interactive presentation.

This is my portfolio fork of [ajanekukler-droid/e2cnn](https://github.com/ajanekukler-droid/e2cnn), which is based on [QUVA-Lab/e2cnn](https://github.com/QUVA-Lab/e2cnn). My work is the experimental contribution described below; the e2cnn library and its underlying theory were developed by the upstream authors.

## Start here
- [Team slides](reports/team_presentation.pdf) · [Named team contributions](reports/team_contributions_public.pdf) · [Documented galaxy results](docs/GALAXY_RESULTS.md).
- [Team project and galaxy-classification workstream](docs/TEAM_PROJECT.md): project scope, collaboration, and contribution boundaries.
- [Main experiment notebook](notebooks/mnist_equivariance.ipynb): CNN/C4 comparisons and the 6/9 restriction experiment.
- [Initial CNN baseline](notebooks/cnn_baseline.ipynb).
- [My contribution and commit evidence](CONTRIBUTIONS.md).
- [Results and limitations](docs/RESULTS.md) · [Running the notebooks](docs/REPRODUCIBILITY.md).
- [Technical report](archive/source/ML4PA_project_files2027_YUZHOU/Technical_Section.pdf) · [Presentation](archive/source/ML4PA_project_files2027_YUZHOU/Technical_Section.pptx).

## Research questions
The team investigated how symmetry-aware models can support image classification, using MNIST to examine rotation generalization and orientation-sensitive labels, alongside a galaxy-morphology classification application led by Jane Kukler.

In my benchmark work, I compared ordinary CNNs and C4-equivariant steerable CNNs under upright/rotation-augmented training, then investigated group restriction for 6/9 ambiguity. The galaxy workstream extended the team's project to astronomical images; my role there was conceptual discussion rather than lead implementation.

## My contribution
- Read and summarized the first two chapters of Weiler & Cesa's paper and gave an internal team presentation, as recorded in the contribution summary.
- Led the handwritten-digit benchmarking workstream and contributed ideas in team discussions about the galaxy-classification application.
- Developed and evaluated an ordinary CNN baseline, with disclosed AI assistance.
- Aligned aspects of the baseline architecture and training settings with the team's steerable CNN implementation.
- Adapted/refactored the team's steerable implementation and evaluated a 2×2 experiment: ordinary versus C4 CNN, each trained on upright versus rotation-augmented data, tested on both conditions.
- Extended the later notebook with per-epoch accuracy histories and cross-model bar/learning-curve plots, and saved model checkpoints.
- Implemented and evaluated C4-to-trivial-group restriction before the last convolutional block, with a separate upright-trained comparison and direct 6↔9 error analysis.
- Prepared paper-reading notes, a technical report, and presentation materials.

See [CONTRIBUTIONS.md](CONTRIBUTIONS.md) for file-level evidence, shared ownership, and AI assistance disclosure.

## Team galaxy-classification results
The [team slides](reports/team_presentation.pdf), pages 10 and 13, report **80.73% best test accuracy** for the equivariant model without rotation augmentation, compared with **77.13%** for the augmented ordinary CNN. Jane led these experiments and Ray Tune/ASHA tuning; Mark produced the final presentation. These are slide-reported results, with the source code/checkpoints currently unavailable. See [the full comparison and limitations](docs/GALAXY_RESULTS.md).

## Recorded MNIST results
Values below come from saved outputs in the [original notebook at the source revision](https://github.com/ajanekukler-droid/e2cnn/blob/52aee2880e1a46ec216e53df9ed5b735ba98dbd9/ML4PA_project_files2027_YUZHOU/ENN_baseline_adapted_and_69problem%20%282%29.ipynb). They have not been independently rerun for this portfolio.

| Model / training condition | Upright test accuracy | Rotated test accuracy |
|---|---:|---:|
| CNN / upright training | 99.35% | 46.68% |
| C4 steerable CNN / upright training | 97.59% | 86.51% |
| CNN / rotation augmentation | 96.53% | 96.83% |
| C4 steerable CNN / rotation augmentation | 94.22% | 97.60% |

These are final per-training-run printed evaluations from the first comparison stage, not the later independently retrained 6/9 models. Random test rotations are resampled; a later comparison plot may therefore contain different rotated-test values.

In a separate upright-trained comparison, direct 6↔9 errors were **100/1,967 (5.08%)** for the C4 model and **0/1,967** for both the standard CNN and restricted C4→{e} model. Zero observed pairwise errors is not zero overall classification error or a general guarantee.

These are exploratory single-run results. Parameter counts, field/channel interpretation, input masking, pooling, and randomly sampled test rotations differ, so the comparison is not a parameter-matched causal isolation of equivariance. See [limitations](docs/RESULTS.md).

## Repository layout
```text
notebooks/        Curated entry points; new execution outputs cleared
docs/             Team roles, source evidence, results, and reproduction notes
reports/          Team presentation and contribution summary
archive/source/   Unmodified source snapshot, including reports and upstream code
CONTRIBUTIONS.md  Personal contribution and original commit links
LICENSE           Preserved upstream BSD Clear license
```

The fork retains the original commit history. Reorganization affects this personal fork only.

## Attribution
The project uses e2cnn by Maurice Weiler and Gabriele Cesa; see their [2019 paper](https://arxiv.org/abs/1911.08251), [upstream README](archive/source/README.md), and [LICENSE](LICENSE). The team steerable implementation is credited to Jane in the original experiment notes. This portfolio does not claim authorship of the library or all inherited code.
