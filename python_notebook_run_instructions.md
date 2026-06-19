# Run Instructions

Notebook:

`/Users/rgopikrishna/Documents/Codex/2026-06-19/i-qwn/outputs/python_builtin_data_structures_refresher.ipynb`

## What is already installed

This machine already has:

- Anaconda at `/opt/anaconda3`
- conda `24.1.2`
- Anaconda Python `3.11.7`
- JupyterLab `4.0.11`
- a registered `python3` Jupyter kernel

You do not need to install anything else to run this notebook.

## Recommended: use existing Anaconda base environment

From Terminal:

```bash
cd /Users/rgopikrishna/Documents/Codex/2026-06-19/i-qwn/outputs
conda activate base
jupyter lab
```

When JupyterLab opens, click:

`python_builtin_data_structures_refresher.ipynb`

Then run cells in order with `Shift + Enter`.

## Optional: create a fresh learning environment

This is not required, but it keeps practice notebooks separate from your base environment.

```bash
conda create -n python-refresh python=3.11 jupyterlab ipykernel
conda activate python-refresh
python -m ipykernel install --user --name python-refresh --display-name "Python Refresh"
cd /Users/rgopikrishna/Documents/Codex/2026-06-19/i-qwn/outputs
jupyter lab
```

In JupyterLab, open the notebook and choose kernel `Python Refresh` if prompted.
