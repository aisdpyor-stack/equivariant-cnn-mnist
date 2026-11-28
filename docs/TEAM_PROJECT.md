# Team project: theory, benchmarks, and galaxy morphology

**University of Amsterdam · ML Course 2026 · Yu Zhou, Jane Kukler, and Mark Volin**

The team combined representation-theoretic background, controlled MNIST experiments, and galaxy-morphology classification. The supplied [contribution summary](../reports/team_contributions_public.pdf) is dated 22 May 2026; the [15-page presentation](../reports/team_presentation.pdf) documents the project and reported results. The public contribution copy omits student identifiers.

## Team roles
| Team member | Documented contribution |
|---|---|
| **Yu Zhou** | Read and summarized the first two chapters of Weiler & Cesa's paper and gave an internal presentation; trained ordinary/C4 CNNs under upright and rotated conditions, evaluated all four on both test conditions, adapted selected settings to Jane's C8 reference architecture, and studied 6/9 ambiguity using group restriction |
| **Jane Kukler** | Worked through e2cnn tutorials and trained a C8 MNIST reference model; implemented/trained ordinary and equivariant CNNs on galaxy-morphology data under rotated/unrotated conditions; ran Ray Tune searches; produced confusion matrices, learning curves and epoch/test-accuracy plots; recorded meeting notes |
| **Mark Volin** | Developed the project's theoretical exposition of group representations, Schur's lemma, SO(2) irreps, equivariant layers and kernel constraints, and the Clebsch-Gordan/Wigner-Eckart connection; performed NumPy intertwining checks; built the final interactive HTML presentation and its visualizations |

The table summarizes the supplied team document. Yu Zhou also describes contributing ideas in discussions of the galaxy application. That conceptual collaboration is distinguished from Jane's documented lead implementation and training role.

Yu Zhou's technical/presentation files in the archive are his own supporting materials. The team's final interactive slideshow is credited to Mark; it is not presented as Yu Zhou's sole creation.

## Galaxy-classification application
The presentation (pages 10 and 13) compares ordinary CNNs and a C8-equivariant network on galaxy morphology, with and without rotation augmentation. It includes test-accuracy curves and a per-class confusion matrix. Page 14 documents Ray Tune with ASHA early stopping and a search over learning rate, weight decay, batch size and maximum frequency.

The galaxy branch provides an astronomical image-analysis application alongside the controlled MNIST benchmarks. Detailed reported metrics and source limitations are in [GALAXY_RESULTS.md](GALAXY_RESULTS.md).

## Available evidence
- [MNIST code](../notebooks/) and [original commit evidence](../CONTRIBUTIONS.md).
- [Team presentation PDF](../reports/team_presentation.pdf): source for the reported galaxy results.
- [Contribution summary, public transcription](../reports/team_contributions_public.pdf): source for named team roles.
- [Source-evidence notes](SOURCE_EVIDENCE.md): slide-page mapping and differences from notebook results.

The galaxy training code, checkpoints and full training configuration have not been recovered. This portfolio presents that branch as a documented team experiment, not as a newly reproduced code release. Presentation charts support descriptions of the reported experiment; they do not replace an executable implementation.
