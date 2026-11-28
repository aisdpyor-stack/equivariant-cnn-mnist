# Personal contribution — Yu Zhou

Our team project combined handwritten-digit benchmarking with an equivariant-network application to galaxy classification. I led the MNIST experimental implementation and analysis and took part in conceptual discussions on the galaxy application. Jane Kukler led the galaxy-classification implementation, and Mark Volin developed the theoretical exposition and final interactive presentation.

## Team roles

| Workstream | Lead | My contribution |
|---|---|---|
| Handwritten-digit benchmarks | Yu Zhou | Ordinary/C4 CNN implementation, upright/rotated comparison, learning curves, group-restriction and 6/9 analysis, technical report and slides |
| Galaxy classification | Jane Kukler | Conceptual discussions and ideas for the application |

The [team contribution summary](reports/team_contributions_public.pdf) outlines everyone's roles: Jane's C8 reference architecture, galaxy experiments, Ray Tune searches, and plots; Mark's theory, NumPy Clebsch-Gordan checks, and final interactive HTML slideshow; and my literature review, internal talk, and MNIST experiments. The [slides](reports/team_presentation.pdf) report the galaxy results, while the galaxy training code itself is not in this repository. See [TEAM_PROJECT.md](docs/TEAM_PROJECT.md) for more context.

## Literature review and team communication
I read and summarized the first two chapters of Weiler & Cesa ([arXiv:1911.08251](https://arxiv.org/abs/1911.08251)) and gave an internal talk on the main results. My reading notes, technical report, and supporting slides are preserved in `archive/source/` (separate from Mark Volin's final interactive team slideshow).

## Detailed MNIST code contribution
| Work | Code evidence |
|---|---|
| Initial ordinary-CNN baseline | `CNN_baseline_YUZHOU.ipynb`: CNN class, training loop, upright/randomly rotated loaders, accuracy-drop summary (built from a UvA tutorial with Claude assistance) |
| Deeper baseline aligned with team setup | `BaselineCNN`: six convolutional blocks, matching kernel/padding/downsampling structure, Adam settings, and 29×29 preprocessing |
| 2×2 architecture & augmentation comparison | Ordinary and C4 CNNs trained on upright and rotation-augmented inputs, each tested on upright and randomly rotated inputs |
| Parameterized steerable experiment | `CNSteerableCNN(N)`, `train_steerable`, field types, group pooling, and checkpoint saving (adapted from Jane's model, with AI-assisted cleanup) |
| Training dynamics & visualization | Version (2): per-epoch upright/rotated histories for all four runs, comparison bar charts, and learning curves |
| Orientation ambiguity (`6` vs. `9`) | Separate upright retraining of ordinary/C4 models, `RestrictedSteerableCNN` with `RestrictionModule(..., id=1)` before block 6, and direct `6→9` / `9→6` confusion counts |
| Research communication | Reading notes, technical report/drafts, and presentation slides |

While the architecture and training settings are aligned, the two models are not strictly parameter-matched: 24 regular C4 fields correspond to 96 scalar orientation channels (vs. 24 ordinary channels in the baseline), and input masking, pooling, and total parameter counts also differ. All experiment runs use `N = 4`.

## Experimental versions
- **Initial baseline:** standalone 5-epoch CNN with its own normalization.
- **Version (1):** architecture/augmentation comparisons and the initial 6/9 restriction study.
- **Version (2):** added per-epoch accuracy histories, learning-curve plots, and separately retrained 6/9 models (kept separate from the first-stage 2×2 table).

## AI assistance
The initial baseline notebook notes that the starter script was generated with Claude based on a UvA tutorial and then reviewed and adapted. The main notebooks also credit Jane's steerable architecture and note Claude-assisted refactoring and debugging.

## Original commit history

| Date (UTC) | Commit | Files |
|---|---|---|
| 2026-05-25 | [new version of colab code including the accurancy per epoch](https://github.com/ajanekukler-droid/e2cnn/commit/52aee2880e1a46ec216e53df9ed5b735ba98dbd9) | `ML4PA_project_files2027_YUZHOU/ENN_baseline_adapted_and_69problem (2).ipynb` |
| 2026-05-23 | [Add technical section draft (ENN/MNIST experiments)](https://github.com/ajanekukler-droid/e2cnn/commit/42e4d3d0aec183aa9b86aebe00a609ff8e4eed7a) | `ML4PA_project_files2027_YUZHOU/Technical_Section.pdf`; `ML4PA_project_files2027_YUZHOU/Technical_Section.pptx`; `ML4PA_project_files2027_YUZHOU/Technical_Section_Draft.pdf`; `ML4PA_project_files2027_YUZHOU/report Raw draft.pdf` |
| 2026-05-22 | [Refined the codes](https://github.com/ajanekukler-droid/e2cnn/commit/b43b6745a63609541b82fdd210d75dc335aae802) | `ML4PA_project_files2027_YUZHOU/ENN_baseline_adapted_and_69problem (1).ipynb` |
| 2026-05-22 | [change name of files for who did what summary](https://github.com/ajanekukler-droid/e2cnn/commit/3f6fd5ec6a45f0d8b8d41ec9806f101740707248) | `ML4PA_project_files2027_YUZHOU/CNN_baseline_YUZHOU.ipynb`; `ML4PA_project_files2027_YUZHOU/E2 group note of paper reading.pdf`; `ML4PA_project_files2027_YUZHOU/ENN_baseline_adapted_and_69problem (1).ipynb`; `ML4PA_project_files2027_YUZHOU/ml_ENN_report a brief tuor of practical ENN.pdf` |
| 2026-05-21 | [Add files via upload](https://github.com/ajanekukler-droid/e2cnn/commit/d4d93dcc07d4a631c976acd6a4eba3c14fe39306) | `project_files2027/E2 group note of paper reading.pdf`; `project_files2027/ml_ENN_report a brief tuor of practical ENN.pdf` |
| 2026-05-21 | [ENN Baseline Alignment, Code Refactoring & "6 vs 9" Confusion Investigation](https://github.com/ajanekukler-droid/e2cnn/commit/df971176d7ba0faec5ea0311647d4896366836e2) | `project_files2027/ENN_baseline_adapted_and_69problem (1).ipynb` |
| 2026-05-18 | [Rename ml_cnn_baseline.ipynb to project_files2027/CNN_baseline_YUZHOU.ipynb](https://github.com/ajanekukler-droid/e2cnn/commit/17ef3db7ebba023f224d888570c4e3f76c00043d) | `project_files2027/CNN_baseline_YUZHOU.ipynb` |
| 2026-05-18 | [Add MNIST CNN baseline](https://github.com/ajanekukler-droid/e2cnn/commit/d73a48d5df54182fad9c1b62d439c2ce77592c66) | `ml_cnn_baseline.ipynb` |

See [RESULTS.md](docs/RESULTS.md) for the recorded experimental numbers.
