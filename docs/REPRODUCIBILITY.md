# Running the experiments

## Environment
The notebooks use Python, PyTorch/torchvision, e2cnn, NumPy, pandas, Pillow, matplotlib, and tqdm. The original code does not provide a complete pinned environment. The dependency list below is a starting point, not a verified lockfile.

From the repository root:
```bash
python -m venv .venv
# Activate .venv using your operating system's command.
python -m pip install -r requirements.txt
cd notebooks
jupyter lab
```

Open `mnist_equivariance.ipynb` and run cells in order in a fresh kernel. A GPU is recommended for the multiple 31-epoch runs. MNIST is downloaded through torchvision and needs network access on first use. The initial baseline notebook is independent and uses its own shorter configuration.

The upstream e2cnn version is older and may need compatibility work with recent PyTorch/NumPy. The historical optical notebook also records a uint8-indexing warning from e2cnn. No claim is made that arbitrary latest versions reproduce the saved outputs.

## Reproducibility status
- Original notebooks and saved outputs are preserved under `archive/source/`.
- Curated notebooks have cleared outputs to distinguish new execution from historical evidence.
- Curated code was checked for Python syntax and notebook structure; full training was not rerun.
- The curated history plot now requires real histories. Test rotations and model initialization are not fully fixed by the original code.
- For publication-quality reproduction, freeze a tested environment, fix and save test rotations, log all random seeds, separate validation from test, repeat runs, and compare parameter/compute budgets.
