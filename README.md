# Project Template

This repository provides a structured template for Python-based data science
and machine learning projects, with an emphasis on reproducibility, clear
separation of concerns, and minimal tooling.

## Getting started (Windows)

This project template uses a Python virtual environment together with pip-tools to ensure reproducible dependency management.

### 1. Create a virtual environment
```powershell
py -m venv .venv
```

### 2. Enable local PowerShell script (one-time per user)
```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

### 3. Activate the virtual environment
```powershell
.\.venv\Scripts\Activate.ps1
```

### 4. Install pip-tools
```powershell
python -m pip install -U pip pip-tools
```

### 5. Define project dependencies 
Add project dependencies in requirements/requirements.in

### 6. Generate a locked requirements file
```powershell
pip-compile --generate-hashes --output-file requirements/requirements.txt requirements/requirements.in
```

### 7. Install locked dependencies
```powershell
pip-sync requirements/requirements.txt
```

## Project Structure
```text
project-root/
├── data/
│   ├── processed/
│   └── raw/
├── docs/
├── models/
├── notebooks/
├── references/
├── reports/
│   └── figures/
├── requirements/
│   ├── requirements.in
│   └── requirements.txt
├── src/
│   ├── modeling/
│   │   ├── __init__.py
│   │   ├── predict.py
│   │   └── train.py
│   ├── __init__.py
│   ├── config.py
│   ├── dataset.py
│   ├── features.py
│   └── plots.py
├── tests/
│   ├── modeling/
│   │   ├── test_predict.py
│   │   └── test_train.py
│   ├── __init__.py
│   ├── test_dataset.py
│   ├── test_features.py
│   └── test_plots.py
├── .gitignore
├── LICENSE
├── pyproject.toml
└── README.md
```