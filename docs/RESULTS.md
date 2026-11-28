# Recorded results and interpretation

## Evidence
Source: `ML4PA_project_files2027_YUZHOU/ENN_baseline_adapted_and_69problem (2).ipynb` at source commit `52aee2880e1a46ec216e53df9ed5b735ba98dbd9`, preserved in [archive/source](../archive/source/ML4PA_project_files2027_YUZHOU).

## Rotation experiment
The final training outputs report 46.68% rotated-test accuracy for upright-trained CNN, 96.83% for rotation-augmented CNN, and 97.60% for rotation-augmented C4 CNN. These are the printed final training evaluations, not values reconstructed from a separate comparison plot. RandomRotation resamples angles on each evaluation, so later evaluations may differ.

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
