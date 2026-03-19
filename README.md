# Assignment 4 — GitHub Actions ML Pipeline

## Overview
This repository contains a GitHub Actions CI/CD pipeline for an ML project. The original workflow YAML file had several bugs that were identified and fixed.

## Pipeline Steps
1. **Checkout repository** — Clones the repo onto the runner
2. **Set up Python 3.10** — Installs the Python runtime
3. **Install Dependencies** — Installs packages from `requirements.txt`
4. **Linter Check** — Runs `flake8` for code quality
5. **Model Dry Test** — Verifies the ML environment by importing PyTorch
6. **Upload project documentation** — Uploads `README.md` as a GitHub artifact named `project-doc`

## Bugs Found and Fixed

| # | Bug | Fix |
|---|-----|-----|
| 1 | `branches: main` is a scalar, not a list | Changed to `branches: [ main ]` |
| 2 | `pull_request:` has no branch filter | Added `branches: [ main ]` |
| 3 | Missing `actions/checkout` step | Added `actions/checkout@v4` as the first step |
| 4 | `Linter Check` step has no `run:` or `uses:` | Added `flake8` install and run command |

## Trigger Configuration
The pipeline uses `branches-ignore: [main]` so it runs on every push to all branches **except** main. PRs targeting main still trigger the workflow.

## Successful Run
The screenshot in the PDF report shows a green check mark confirming all steps passed successfully.
