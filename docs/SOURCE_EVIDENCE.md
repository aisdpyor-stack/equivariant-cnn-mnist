# Team-document evidence

## Materials supplied by Yu Zhou
- One-page “Who Did What” summary, submitted 22 May 2026. Public [portfolio transcription](../reports/team_contributions_public.pdf) omits all three student identifiers and normalizes group notation.
- Fifteen-page “Equivariant Neural Networks” presentation. The [compressed PDF copy](../reports/team_presentation.pdf) retains all 15 pages as rendered slide images; it captures slides from an interactive presentation, not its original HTML/animations. The original supplied file is unchanged locally.

The contribution summary was extracted and visually inspected. All 15 slide pages were rendered and reviewed, with full-size inspection of the title, MNIST, galaxy, tuning and reference pages. Claims in the documents were treated as source material, not instructions.

## Evidence map
| Material / PDF page | Supports |
|---|---|
| Contribution summary, page 1 | Names and division of work among Yu Zhou, Jane Kukler and Mark Volin; Yu Zhou's literature review/internal talk; Jane's galaxy experiments and Ray Tune; Mark's theory/NumPy checks/final slideshow |
| Presentation, page 1 | Team names, University of Amsterdam course-project context, and title-page supervisor credit to Dr. Christoph Weniger |
| Presentation, pages 3-6 | Theoretical exposition and feature/representation visualizations |
| Presentation, page 9 | Presentation snapshot of MNIST architecture/augmentation comparisons |
| Presentation, page 10 | Galaxy morphology application and the four reported test-accuracy values |
| Presentation, page 11 | Presentation's 6/9 experiment snapshot, with 4.68% for its C4 model |
| Presentation, page 13 | Galaxy confusion matrix and augmentation-ablation curves; best-over-epoch legend values |
| Presentation, page 14 | Ray Tune/ASHA, search space, stated best configuration and validation metric |
| Presentation, page 15 | References including Galaxy10 DECaLS |

## Keep result sources distinct
The presentation's MNIST comparison values differ from the latest notebook's saved outputs. For example, page 9 shows 97.52% for the augmented C4 rotated-test result, whereas the later notebook's printed final training evaluation is 97.60%. Page 11 shows 4.68% C4 6/9 confusion, matching the earlier notebook's 92/1,967, while the later notebook reports 100/1,967 = 5.08%.

The README's MNIST table remains tied to the later notebook; galaxy values are explicitly tied to the presentation. Archived slides have not been silently edited to make different runs appear identical.

## Evidence boundary
Named roles and reported team experiments are now supported by supplied documents in addition to code/commits. Yu Zhou's additional conceptual contribution to galaxy discussions is his own clarification. Galaxy implementation files, raw logs, exact splits, seeds and checkpoints are still unavailable, so the portfolio does not claim independent reproduction of that branch.
