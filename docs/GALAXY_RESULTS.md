# Galaxy morphology: results reported in the team presentation

## Source and implementation status
Source: [team presentation](../reports/team_presentation.pdf), especially pages 10, 13 and 14. The [contribution summary](../reports/team_contributions_public.pdf) credits Jane Kukler with the galaxy experiments, Ray Tune search, and their plots. Yu Zhou's contribution to this branch was conceptual discussion, as described by him.

The galaxy source code/checkpoints have not been recovered, and these results were not rerun during portfolio preparation.

## Data and models
Page 10 describes galaxy images from GalaxyZoo and a comparison with a C8-equivariant network. Page 15 cites the Galaxy10 DECaLS dataset. The specific dataset file/version, split, preprocessing and random seeds are not established by the available documents. No missing configuration is reconstructed as fact.

C8 is a discrete eightfold rotation group; it should not be equated with exact continuous SO(2) invariance. The presentation motivates rotation-aware processing for astronomical images, where orientation can be a nuisance variable.

## Reported comparison
Pages 10 and 13 show these values; page 13 labels the legend values as best test accuracies over the plotted runs:

| Model | Rotation augmentation | Reported best test accuracy |
|---|---|---:|
| Ordinary CNN | No | 68.62% |
| Ordinary CNN | Yes | 77.13% |
| Equivariant CNN | No | 80.73% |
| Equivariant CNN | Yes | 79.61% |

The reported equivariant/no-augmentation run exceeds the augmented ordinary CNN by 3.60 percentage points. It also exceeds the augmented equivariant run in this comparison. These are presentation-reported single-run/best-over-epoch values, not confidence-bounded or independently reproduced estimates.

Page 13 provides a class-confusion matrix, titled as a validation-set figure, and describes the augmentation comparison as matched feature fields. Without code, this does not establish matched parameter counts or compute budgets.

## Hyperparameter tuning
Page 14 reports Ray Tune with ASHA early stopping. Its stated search variables are:
- Learning rate, 1e-4 to 1e-2 (log-uniform).
- Weight decay, 1e-5 to 1e-2.
- Batch size, 16/32/64.
- Maximum frequency, 2/3/4.

The slide's best-configuration box gives learning rate 3e-3, weight decay 1e-4, batch size 32 and maximum frequency 3, with **85.0% validation accuracy**. This validation result is not the same metric as the 80.73% test-comparison figure, and the available material does not establish that the table and tuning box describe the same model checkpoint.

The slide labels both plots as 30-epoch experiments, while the top plot's horizontal axis extends to 40. The nearby highlighted-curve narrative is insufficient to recover an exact training schedule. Therefore no exact epoch budget or raw-trial history is asserted from this slide.

## Limits on interpretation
The slides illustrate a team application of equivariant networks to galaxy morphology, including augmentation comparisons, tuning and error analysis. They do not establish production deployment, a new equivariant architecture, a general sample-efficiency law, or an across-seed significance result. The presentation's roughly 40x parameter-reduction statement concerns an illustrative layer comparison; it is not verified as the full models' parameter ratio here.
