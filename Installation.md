# Installation

This page describes how to set up the software environment for RC2 analysis.

Prerequisites
- Git
- Conda (recommended) or Python virtualenv
- Python 3.10 (or the version used project-wide)
- R (if notebooks or scripts use R)
- System libraries (list here if needed, e.g., zlib, libxml2)

Conda environment (recommended)
1. Create environment:
   conda create -n rc2 python=3.10 -y
   conda activate rc2
2. Install Python requirements:
   pip install -r requirements.txt
   # or, if you provide conda env file:
   conda env create -f environment.yml

Docker (optional)
- If you prefer containers, build a Docker image from the repository Dockerfile:
  docker build -t rc2-analysis:latest .

Verifying installation
- Run a quick smoke test:
  python -c "import pandas, numpy; print('OK')"
- Run unit tests (if present):
  pytest -q

Notes
- Record exact package versions in requirements.txt or environment.yml for reproducibility.