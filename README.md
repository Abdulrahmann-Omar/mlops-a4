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

**Run summary — green check, Status: Success**
![Run Summary](image.png)

**All steps passed**
![Steps Detail](image%20copy.png)

---

## Appendix — CLI Commands Used

I used GitHub CLI instead of the GUI to practice git properly.

```bash
git config --global user.email "my-email@example.com"
git config --global user.name "Abdulrahman Omar"
git checkout -b dev
git add .
git commit -m "add CI pipeline to make the env be ready"
gh repo create mlops-a4 --public --source=. --remote=origin --push
```
