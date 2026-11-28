# Personal contribution — Yu Zhou

Our team project combined handwritten-digit benchmarking with an equivariant-network application to galaxy classification. I led the MNIST experimental implementation and analysis and contributed to conceptual discussions of the galaxy application. Jane Kukler led the galaxy-classification implementation, and Mark Volin developed the theoretical exposition and final interactive presentation. We used e2cnn and shared steerable-network work; this contribution summary does not claim authorship of that library or invention of equivariance/group restriction.

## Collaboration and team roles

| Workstream | Primary role | My contribution |
|---|---|---|
| Handwritten-digit benchmarks | Yu Zhou | Ordinary/C4 CNN experiment implementation, upright/rotated comparison, learning curves, group-restriction and 6/9 analysis, technical/presentation materials |
| Galaxy classification | Jane Kukler | Participation in conceptual discussion and ideas for the application; not claimed as lead galaxy-model coding or training |

The [supplied team summary](reports/team_contributions_public.pdf) now documents named roles: Jane's C8 reference architecture, galaxy experiments, Ray Tune searches and plots; Mark's theory, NumPy Clebsch-Gordan checks and final interactive HTML slideshow; and my literature review/internal talk and MNIST work. My additional participation in galaxy ideas/discussion follows my clarification. The [slides](reports/team_presentation.pdf) provide reported galaxy results, while the galaxy model code remains unavailable. See [TEAM_PROJECT.md](docs/TEAM_PROJECT.md).

## Literature review and team communication
The contribution summary records my reading and summary of the first two chapters of arXiv:1911.08251v2 and an internal talk on its main results. My archived technical/report/presentation files support that work. The final interactive team slideshow is credited to Mark Volin, distinct from my own supporting slides.

## Detailed MNIST code contribution
| Work | Code evidence |
|---|---|
| Establish initial ordinary-CNN baseline | `CNN_baseline_YUZHOU.ipynb`: CNN class, training loop, upright/randomly rotated loaders, accuracy-drop summary; disclosure identifies UvA tutorial and Claude assistance |
| Adapt a deeper baseline to the team's experiment | Both main versions: `BaselineCNN`, six convolutional blocks, selected kernel/padding/downsampling structure, Adam settings, 29×29 preprocessing |
| Compare training augmentation and architecture jointly | First stage: ordinary and C4 CNNs trained on upright and augmented inputs, each tested on upright and randomly rotated inputs |
| Parameterize/refactor the steerable experiment | `CNSteerableCNN(N)`, `train_steerable`, field types, group pooling, and checkpoint saving; source credits Jane's model and AI-assisted cleanup |
| Record/visualize training dynamics | Version (2): per-epoch upright/rotated histories for all four runs, comparison bars and learning curves |
| Investigate orientation ambiguity | Later cells retrain upright ordinary/C4 models, implement `RestrictedSteerableCNN` and `RestrictionModule(..., id=1)` before block 6, then evaluate direct 6→9/9→6 confusions |
| Research communication | Account-linked uploads of reading notes, technical report/drafts, and presentation files |

Selected architecture/training choices are aligned; the models are not identical except for equivariance. For example, 24 regular C4 fields correspond to 96 scalar orientation channels, whereas the baseline uses 24 ordinary channels. Masking, pooling and trainable parameter counts also differ.

The constructor supports other cyclic orders, but reviewed experiment calls use N=4. No completed C8/C12/C16 sweep is claimed merely because the class is parameterized.

## Experimental versions
- Initial baseline: independent architecture, normalization and five-epoch configuration.
- Version (1): architecture/augmentation comparisons and 6/9 restriction study.
- Version (2): extended per-epoch histories/visualizations and distinct recorded results.
- Within version (2), the first four-way comparison and later retrained 6/9 study are separate runs; their accuracies must not be mixed into one row.

Eight account-linked source commits between 18 and 25 May include moves/uploads; this is not an effort or ownership percentage.

## AI assistance and shared implementation
The initial baseline explicitly discloses Claude-generated initial code based on a UvA tutorial, explanations, and contributor review. Main notebooks credit Jane's steerable architecture and disclose Claude-assisted cleanup/debugging. Original records are preserved. The experimental adaptations, comparisons, restriction implementation, interpretation and communication are the contribution presented here.

## Original commit evidence

| Date (UTC) | Commit | Files / evidence |
|---|---|---|
| 2026-05-25 | [new version of colab code including the accurancy per epoch](https://github.com/ajanekukler-droid/e2cnn/commit/52aee2880e1a46ec216e53df9ed5b735ba98dbd9) | `ML4PA_project_files2027_YUZHOU/ENN_baseline_adapted_and_69problem (2).ipynb` |
| 2026-05-23 | [Add technical section draft (ENN/MNIST experiments)](https://github.com/ajanekukler-droid/e2cnn/commit/42e4d3d0aec183aa9b86aebe00a609ff8e4eed7a) | `ML4PA_project_files2027_YUZHOU/Technical_Section.pdf`; `ML4PA_project_files2027_YUZHOU/Technical_Section.pptx`; `ML4PA_project_files2027_YUZHOU/Technical_Section_Draft.pdf`; `ML4PA_project_files2027_YUZHOU/report Raw draft.pdf` |
| 2026-05-22 | [Refined the codes](https://github.com/ajanekukler-droid/e2cnn/commit/b43b6745a63609541b82fdd210d75dc335aae802) | `ML4PA_project_files2027_YUZHOU/ENN_baseline_adapted_and_69problem (1).ipynb` |
| 2026-05-22 | [change name of files for who did what summary](https://github.com/ajanekukler-droid/e2cnn/commit/3f6fd5ec6a45f0d8b8d41ec9806f101740707248) | `ML4PA_project_files2027_YUZHOU/CNN_baseline_YUZHOU.ipynb`; `ML4PA_project_files2027_YUZHOU/E2 group note of paper reading.pdf`; `ML4PA_project_files2027_YUZHOU/ENN_baseline_adapted_and_69problem (1).ipynb`; `ML4PA_project_files2027_YUZHOU/ml_ENN_report a brief tuor of practical ENN.pdf` |
| 2026-05-21 | [Add files via upload](https://github.com/ajanekukler-droid/e2cnn/commit/d4d93dcc07d4a631c976acd6a4eba3c14fe39306) | `project_files2027/E2 group note of paper reading.pdf`; `project_files2027/ml_ENN_report a brief tuor of practical ENN.pdf` |
| 2026-05-21 | [ENN Baseline Alignment, Code Refactoring & "6 vs 9" Confusion Investigation](https://github.com/ajanekukler-droid/e2cnn/commit/df971176d7ba0faec5ea0311647d4896366836e2) | `project_files2027/ENN_baseline_adapted_and_69problem (1).ipynb` |
| 2026-05-18 | [Rename ml_cnn_baseline.ipynb to project_files2027/CNN_baseline_YUZHOU.ipynb](https://github.com/ajanekukler-droid/e2cnn/commit/17ef3db7ebba023f224d888570c4e3f76c00043d) | `project_files2027/CNN_baseline_YUZHOU.ipynb` |
| 2026-05-18 | [Add MNIST CNN baseline](https://github.com/ajanekukler-droid/e2cnn/commit/d73a48d5df54182fad9c1b62d439c2ce77592c66) | `ml_cnn_baseline.ipynb` |


## Suggested application wording
> Collaborated on an equivariant-neural-network project spanning handwritten-digit benchmarks and galaxy classification. Led the MNIST workstream, implementing ordinary/C4 CNN comparisons, learning-curve analysis, and a group-restriction study of 6/9 ambiguity. Also contributed ideas to Jane Kukler's galaxy-classification application.

See [RESULTS.md](docs/RESULTS.md) for version-specific evidence and [AUDIT.md](docs/AUDIT.md) for documentation checks.
