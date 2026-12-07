# Hidden in Plain Features

## Requirements

- Python 3.10 or newer
- pip

## Installation

### 1. Create and activate a virtual environment

**Windows (PowerShell)**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 2. Upgrade pip

```bash
python -m pip install --upgrade pip
```

### 3. Install PyTorch

PyTorch has different builds for CPU and GPU (CUDA). For a CPU-only install:

```bash
pip install torch
```

For a GPU build, pick the command for your OS and CUDA version at
<https://pytorch.org/get-started/locally/>.

### 4. Install the other packages

```bash
pip install scikit-learn xgboost shap fairlearn matplotlib pandas
```

### 5. Check the installation

```bash
python -c "import torch, sklearn, xgboost, shap, fairlearn, matplotlib, pandas; print('torch', torch.__version__); print('All packages imported successfully')"
```

## Packages

| Package | Purpose |
|---|---|
| [PyTorch](https://pytorch.org/) | Deep learning |
| [scikit-learn](https://scikit-learn.org/) | Classical machine learning, preprocessing, metrics |
| [XGBoost](https://xgboost.readthedocs.io/) | Gradient-boosted trees |
| [SHAP](https://shap.readthedocs.io/) | Model explanations (feature attributions) |
| [Fairlearn](https://fairlearn.org/) | Fairness assessment and bias mitigation |
| [Matplotlib](https://matplotlib.org/) | Plotting |
| [pandas](https://pandas.pydata.org/) | Data loading and manipulation |
