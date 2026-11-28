# Recorded results and interpretation

## Source
`ML4PA_project_files2027_YUZHOU/ENN_baseline_adapted_and_69problem (2).ipynb` at commit `52aee2880e1a46ec216e53df9ed5b735ba98dbd9`, preserved in [archive/source](../archive/source/ML4PA_project_files2027_YUZHOU).

## Four-way architecture and augmentation experiment
Final printed evaluations from the first stage of version (2):

| Model / training condition | Upright test accuracy | Rotated test accuracy |
|---|---:|---:|
| CNN / upright training | 99.35% | 46.68% |
| C4 steerable CNN / upright training | 97.59% | 86.51% |
| CNN / rotation augmentation | 96.53% | 96.83% |
| C4 steerable CNN / rotation augmentation | 94.22% | 97.60% |

The notebook logs per-epoch accuracies, plots comparison bars and learning curves, and saves model checkpoints. Because `RandomRotation` resamples test angles at evaluation time, later plot evaluations can differ slightly from the final training-run printout. The 6/9 study below retrains the models separately.

## Orientation ambiguity (6 vs. 9)
A separate section retrains upright models and compares direct `6↔9` confusions:

| Model | Upright overall accuracy | Direct 6↔9 errors / true 6-or-9 samples |
|---|---:|---:|
| Standard CNN | 99.410% | 0 / 1,967 |
| C4 steerable CNN | 97.960% | 100 / 1,967 (5.08%) |
| Restricted C4→{e} | 99.38% | 0 / 1,967 |

The restricted model scores 45.59% on randomly rotated test inputs. This highlights the trade-off between rotation invariance and orientation sensitivity: global group pooling discards orientation cues needed to tell a `6` from a `9`, whereas restricting to the trivial group before the final block restores that distinction on upright digits.

## Experimental notes
- These are single-run results from the saved notebooks (without multi-seed error bars or a dedicated validation split).
- The ordinary baseline and C4 steerable model are not parameter-matched (592,466 vs. 1,037,619 parameters in the rotation-training comparison), and they also differ in input masking (`MaskModule`) and pooling, since regular C4 fields carry 4 orientation channels per field.
- Test rotations are sampled randomly at evaluation time rather than using a fixed pre-saved rotated test set.
- The 6/9 metric counts direct `6→9` and `9→6` swaps specifically; other mistakes are captured in overall accuracy.
- In the curated notebook, the per-epoch plotting helper raises an explicit error if histories are missing rather than padding with zeros.

## Version notes
Version (1) records slightly different single-run numbers (e.g., 46.11%, 96.72%, and 97.58% in rotated-test comparisons, and 92/1,967 = 4.68% direct 6/9 errors for C4). The main README uses version (2) consistently.

## Galaxy results
For Jane Kukler's galaxy-morphology experiments and Ray Tune results from the team presentation, see [GALAXY_RESULTS.md](GALAXY_RESULTS.md) and [SOURCE_EVIDENCE.md](SOURCE_EVIDENCE.md).
