# Running the experiments

## Environment
The notebooks use Python, PyTorch/torchvision, `e2cnn`, NumPy, pandas, Pillow, matplotlib, and tqdm. Since the original project did not pin exact package versions, `requirements.txt` serves as a starting point.

From the repository root:
```bash
python -m venv .venv
# Activate .venv using your operating system's command.
python -m pip install -r requirements.txt
cd notebooks
jupyter lab
```

Open `mnist_equivariance.ipynb` and run the cells in order in a fresh kernel. A GPU is recommended for the 31-epoch runs. MNIST downloads automatically through `torchvision` on first run. `cnn_baseline.ipynb` is a standalone 5-epoch baseline.

Note that `e2cnn` is an older package and may need minor compatibility adjustments with recent PyTorch/NumPy versions.

## Notes on reproducibility
- Original notebooks with saved outputs are preserved under `archive/source/`.
- Outputs in `notebooks/` are cleared for clean re-runs.
- Test rotations and model initialization are not fully seeded in the original code, so re-runs will vary slightly around the saved numbers.
