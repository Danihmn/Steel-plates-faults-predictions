# Steel Plates Faults

> 🚧 **Work in progress**: this project is still under development.

A simple machine learning project to classify surface faults in steel plates, built as a practice exercise.

## Dataset

The [Steel Plates Faults](https://archive.ics.uci.edu/dataset/198/steel+plates+faults) dataset from the UCI Machine Learning Repository has 1,941 plates. Each one is described by 27 numeric features (geometry, luminosity, steel type, thickness, and others) and labeled with one of 7 fault types:

- Pastry
- Z_Scratch
- K_Scatch
- Stains
- Dirtiness
- Bumps
- Other_Faults

The notebook downloads the data directly with [`ucimlrepo`](https://github.com/uci-ml-repo/ucimlrepo), so you don't need to download anything by hand.

## Progress

- [x] Load and inspect the data
- [x] Stratified train/test split
- [x] Feature correlation analysis
- [ ] Feature scaling and preprocessing pipeline
- [ ] Train and compare classification models
- [ ] Hyperparameter tuning
- [ ] Final evaluation on the test set

## Tech stack

- Python 3.14
- scikit-learn
- pandas, matplotlib, seaborn
- JupyterLab
- [uv](https://docs.astral.sh/uv/) for dependency management

## Getting started

```bash
git clone https://github.com/Danihmn/Steel-plates-faults-predictions.git
cd Steel-plates-faults-predictions
uv sync
uv run jupyter lab
```

Then open `steel_plates_faults.ipynb`.
