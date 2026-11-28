# Team project: benchmarks and galaxy classification

## Shared project scope
Our team investigated equivariant neural networks through:
1. **Handwritten-digit benchmarking:** controlled comparisons of ordinary and C4-equivariant CNNs, rotation augmentation/generalization, and orientation-sensitive 6/9 ambiguity.
2. **Galaxy classification:** a teammate-led application of equivariant neural networks to astronomical images.

The two workstreams belong in the project introduction together. MNIST served as a controlled experimental setting for examining symmetry choices, while galaxy classification provided an astronomical application.

## Roles and collaboration
**Yu Zhou — benchmark workstream:** implemented and analyzed the digit experiments, recorded learning curves/checkpoints, investigated restriction before the final convolutional block, and prepared technical/presentation materials. These contributions are supported by the [notebooks](../notebooks/) and [commit evidence](../CONTRIBUTIONS.md).

**Teammate — galaxy workstream:** led implementation of the galaxy-classification application. This is credited as the teammate's work rather than presented as Yu Zhou's sole implementation.

**Shared discussion:** Yu Zhou also participated in conceptual discussions and contributed ideas for the galaxy-classification application. His role in that workstream is described as conceptual collaboration.

This division of work follows Yu Zhou's description of the collaboration. The original benchmark notes separately credit Jane's steerable-network implementation; they do not by themselves identify the galaxy lead by name.

## Implementation and evidence
The current personal repository contains curated MNIST experiments and their original source archive. The inspected original e2cnn repository's default branch contains the benchmark files and a teammate's MNIST model notebook.

The galaxy workstream and division of work are described from Yu Zhou's account of the collaboration. Its model-code link, exact teammate attribution and numerical results are not yet included here; the code and results currently linked in this portfolio document the MNIST workstream.

The MNIST results in [RESULTS.md](RESULTS.md) apply to the benchmark workstream only. The broader application is described as part of the team project, with the implementation lead and Yu Zhou's conceptual role stated separately.

## Application-ready summary
> Collaborative equivariant-neural-network project covering handwritten-digit benchmarks and galaxy classification. Yu Zhou led the controlled MNIST experiments and group-restriction analysis and contributed ideas to the teammate-led astronomical application.
