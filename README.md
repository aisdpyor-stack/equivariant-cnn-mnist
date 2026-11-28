# Equivariant CNNs on MNIST
**Yu Zhou · Team research/course project · May 2026**

An experimental study of rotation generalization and the trade-off between rotation invariance and orientation-sensitive digit recognition.

This is my portfolio fork of [ajanekukler-droid/e2cnn](https://github.com/ajanekukler-droid/e2cnn), which is based on [QUVA-Lab/e2cnn](https://github.com/QUVA-Lab/e2cnn). My work is the experimental contribution described below; the e2cnn library and its underlying theory were developed by the upstream authors.

## Start here
- [Main experiment notebook](notebooks/mnist_equivariance.ipynb): CNN/C4 comparisons and the 6/9 restriction experiment.
- [Initial CNN baseline](notebooks/cnn_baseline.ipynb).
- [My contribution and commit evidence](CONTRIBUTIONS.md).
- [Results and limitations](docs/RESULTS.md) · [Running the notebooks](docs/REPRODUCIBILITY.md).
- [Technical report](archive/source/ML4PA_project_files2027_YUZHOU/Technical_Section.pdf) · [Presentation](archive/source/ML4PA_project_files2027_YUZHOU/Technical_Section.pptx).

## Research question
When does a rotation-aware inductive bias improve generalization, and when does removing orientation information hurt the task? I compared ordinary CNNs and C4-equivariant steerable CNNs on upright and randomly rotated MNIST, then investigated restricting the symmetry group before the final convolutional block.

## My contribution
- Developed and evaluated an ordinary CNN baseline, with disclosed AI assistance.
- Aligned aspects of the baseline architecture and training settings with the team's steerable CNN implementation.
- Adapted and refactored the team's equivariant notebook, compared upright/rotation-augmented training, and visualized results.
- Implemented and evaluated a C4-to-trivial-group restriction experiment for 6/9 ambiguity.
- Prepared paper-reading notes, a technical report, and presentation materials.

See [CONTRIBUTIONS.md](CONTRIBUTIONS.md) for file-level evidence, shared ownership, and AI assistance disclosure.

## Recorded results
Values below come from saved outputs in the [original notebook at the source revision](https://github.com/ajanekukler-droid/e2cnn/blob/52aee2880e1a46ec216e53df9ed5b735ba98dbd9/ML4PA_project_files2027_YUZHOU/ENN_baseline_adapted_and_69problem%20%282%29.ipynb). They have not been independently rerun for this portfolio.

| Model / training condition | Rotated test accuracy |
|---|---:|
| CNN / upright training | 46.68% |
| CNN / rotation augmentation | 96.83% |
| C4 steerable CNN / rotation augmentation | 97.60% |

In a separate upright-trained comparison, direct 6↔9 errors were **100/1,967 (5.08%)** for the C4 model and **0/1,967** for both the standard CNN and restricted C4→{e} model. Zero observed pairwise errors is not zero overall classification error or a general guarantee.

These are exploratory single-run results. Parameter counts, field/channel interpretation, pooling, and randomly sampled test rotations differ, so the comparison is not a parameter-matched causal isolation of equivariance. See [limitations](docs/RESULTS.md).

## Repository layout
```text
notebooks/        Curated entry points; new execution outputs cleared
docs/             Results, reproduction notes, and portfolio changes
archive/source/   Unmodified source snapshot, including reports and upstream code
CONTRIBUTIONS.md  Personal contribution and original commit links
LICENSE           Preserved upstream BSD Clear license
```

The fork retains the original commit history. Reorganization affects this personal fork only.

## Attribution
The project uses e2cnn by Maurice Weiler and Gabriele Cesa; see their [2019 paper](https://arxiv.org/abs/1911.08251), [upstream README](archive/source/README.md), and [LICENSE](LICENSE). The team steerable implementation is credited to Jane in the original experiment notes. This portfolio does not claim authorship of the library or all inherited code.
