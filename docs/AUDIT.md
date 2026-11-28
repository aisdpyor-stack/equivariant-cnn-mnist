# Source and documentation audit — 28 November 2026

All Python code cells in the three project-specific original notebooks were read with their saved text outputs and version differences. The initial five-epoch baseline is distinct from the longer notebooks. Upstream library files are retained as third-party code and are not attributed to Yu Zhou; this is not an audit of every e2cnn library implementation.

Corrections:
- Expanded three selected rotated-test results into the four-way architecture/training comparison with both test conditions.
- Described per-epoch histories, learning curves, comparison plots, checkpoints and separate 6/9 retraining.
- Specified restriction before block 6 and the pairwise-confusion denominator.
- Made ordinary channels versus regular fields, masking, pooling and parameter budgets explicit.
- Distinguished numerical evidence across initial baseline, version (1) and version (2).
- Avoided inferring completed cyclic-group sweeps or theory/library authorship.
- Retained AI assistance/team credit and the earlier missing-history-guard curation note.

Verification: source inspection and Python AST parsing. Training, environment compatibility, numerical reproduction and scanned report-page content were not revalidated.

## Supplied team materials
The subsequently supplied contribution summary and 15-slide PDF were read/rendered and reviewed. Team roles now name Jane Kukler and Mark Volin and include Yu Zhou's literature-review/internal-talk contribution. Galaxy metrics are sourced to slides rather than treated as independently inspected model outputs. Public source copies omit student identifiers; the original contribution PDF is not republished. See [SOURCE_EVIDENCE.md](SOURCE_EVIDENCE.md).
