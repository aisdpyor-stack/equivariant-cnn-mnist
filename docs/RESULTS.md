# Recorded results and interpretation

## Evidence
Source: `ML4PA_project_files2027_YUZHOU/ENN_baseline_adapted_and_69problem (2).ipynb` at source commit `52aee2880e1a46ec216e53df9ed5b735ba98dbd9`, preserved in [archive/source](../archive/source/ML4PA_project_files2027_YUZHOU).

## Four-way architecture/augmentation experiment
Final printed evaluations from the first stage of version (2):

| Model / training condition | Upright test accuracy | Rotated test accuracy |
|---|---:|---:|
| CNN / upright training | 99.35% | 46.68% |
| C4 steerable CNN / upright training | 97.59% | 86.51% |
| CNN / rotation augmentation | 96.53% | 96.83% |
| C4 steerable CNN / rotation augmentation | 94.22% | 97.60% |

The code logs per-epoch results, draws comparison bars/learning curves, and saves ordinary/rotated CNN and augmented C4 checkpoints. These are training-run evaluations, not values reconstructed from a plot image. RandomRotation resamples test angles, so later plot evaluations may differ. The later 6/9 stage retrains models separately.

The constructor supports other cyclic orders, but reviewed runs invoke N=4. No completed sweep over other orders is inferred.

## Orientation ambiguity
A separate part of the notebook retrains upright models and reports:

| Model | Upright overall accuracy | Direct 6↔9 errors / true 6-or-9 samples |
|---|---:|---:|
| Standard CNN | 99.410% | 0 / 1,967 |
| C4 steerable CNN | 97.960% | 100 / 1,967 (5.08%) |
| Restricted C4→{e} | 99.38% | 0 / 1,967 |

The restricted model also reports 45.59% on randomly rotated test inputs. The experiment illustrates an orientation/generalization trade-off rather than a universally superior architecture. Feature equivariance and an invariant classification readout are different concepts; group pooling removes orientation information that may be useful for distinguishing digits.

## Limits
- Saved outputs document historical runs; portfolio preparation did not rerun training.
- No multiple-seed estimate, confidence interval, or controlled hyperparameter sweep is available.
- The ordinary baseline and steerable model are not parameter matched (recorded 592,466 vs. 1,037,619 for the rotation-training comparison). Regular representations contain multiple orientation channels. Pooling operations also differ.
- Randomly sampled rotated test images change across evaluation calls and are not a fixed benchmark split shared across every model.
- Test accuracy was inspected during training; a separate validation set would improve future model selection.
- The 6/9 metric only counts 6→9 and 9→6; other mistakes are excluded.
- The historical per-epoch plotting cell used a zero-filled fallback for missing histories. The curated notebook now raises an explicit error instead of plotting invented zero values.

## Version distinction
Version (1) records different single-run values (for example 46.11%, 96.72% and 97.58% in its rotated-test comparison, and 92/1,967 = 4.68% direct 6/9 errors in its later C4 run). The main README consistently uses version (2), including 100/1,967 = 5.08%. Initial-baseline and version (1) values are not interchangeable with version (2).

## Structural control limits
The steerable model uses a MaskModule whereas the baseline does not. A regular field carries N orientation channels, so nominal multiplicity is not scalar-channel budget. Parameter counts and pooling also differ. This is a practical architecture/augmentation comparison, not a single-factor causal test or new network theory.

## Galaxy results have a different source
The supplied presentation documents Jane Kukler's galaxy-morphology experiments, including augmentation comparisons and tuning. See [GALAXY_RESULTS.md](GALAXY_RESULTS.md) for the slide-reported test/validation metrics and [SOURCE_EVIDENCE.md](SOURCE_EVIDENCE.md) for page references. The presentation's MNIST snapshot is kept separate from this page's version-(2) notebook results.
