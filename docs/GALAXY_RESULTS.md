# Galaxy morphology: results from the team presentation

## Overview
Source: [team presentation](../reports/team_presentation.pdf) (pages 10, 13, and 14). As noted in the [contribution summary](../reports/team_contributions_public.pdf), Jane Kukler led the galaxy-classification experiments, Ray Tune search, and plots; my involvement in this track was conceptual discussion.

The galaxy training scripts and checkpoints are not included in this repository.

## Data and models
Page 10 describes galaxy images from GalaxyZoo (with Galaxy10 DECaLS cited on page 15) evaluated using a C8-equivariant network—a discrete eightfold rotation group well-suited to astronomical images where galaxy orientation is arbitrary.

## Reported comparison
Pages 10 and 13 report the best test accuracies over the plotted runs:

| Model | Rotation augmentation | Best test accuracy |
|---|---|---:|
| Ordinary CNN | No | 68.62% |
| Ordinary CNN | Yes | 77.13% |
| Equivariant CNN | No | 80.73% |
| Equivariant CNN | Yes | 79.61% |

Without rotation augmentation, the equivariant model outperforms the augmented ordinary CNN by 3.60 percentage points (and slightly edges out its own augmented run in this comparison). Page 13 also shows a validation confusion matrix and notes that the models use matched feature fields.

## Hyperparameter tuning
Page 14 reports a Ray Tune search with ASHA early stopping over:
- Learning rate: `1e-4` to `1e-2` (log-uniform)
- Weight decay: `1e-5` to `1e-2`
- Batch size: `16 / 32 / 64`
- Maximum frequency: `2 / 3 / 4`

The best configuration shown on the slide is learning rate `3e-3`, weight decay `1e-4`, batch size `32`, and maximum frequency `3`, achieving **85.0% validation accuracy** (note that the slide plots show 30-epoch labels while the top x-axis extends to 40, and the raw trial logs are not archived here).
