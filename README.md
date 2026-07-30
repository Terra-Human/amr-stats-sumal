# Statistical modeling for supervised machine learning to infer the relationship between pathogenic and environmental antimicrobial-resistant bacterial taxa
Author: Bhagwan Rekadwad

Exploratory Python analyses of antimicrobial-resistant (AMR) bacterial taxa and microbial-diversity-related measurements. The code was exported from a Google Colab notebook and uses embedded example/baseline data for 19 bacterial taxa, including WHO priority pathogens.

> **Scope.** This repository is intended for exploratory analysis and visualisation. The supplied script is not a packaged, validated clinical diagnostic or production prediction system.

## Included analysis

`ml_microb_ecol_may_2024.py` demonstrates:

- Descriptive statistics for colony-size values: mean, median, mode, standard deviation, variance, and percentile.
- Distribution plots and scatter plots.
- Linear and polynomial regression for bacterial-taxon-specific measurements.
- Train/test-style regression illustrations.
- Logistic-regression examples using binary class labels.
- Hierarchical clustering using Ward linkage and Euclidean distance.
- K-means clustering with an elbow plot.
- K-nearest-neighbour (KNN) visualisations.

The bacterial genera/examples represented include *Acinetobacter*, *Bordetella*, *Brucella*, *Campylobacter*, *Escherichia coli*, *Edwardsiella*, *Enterococcus*, *Haemophilus*, *Helicobacter*, *Leptospira*, *Mycobacterium tuberculosis*, *Mycoplasma*, *Neisseria*, *Pasteurella*, *Pseudomonas*, *Salmonella*, *Shigella*, *Staphylococcus*, *Streptococcus*, and *Yersinia*.

## Requirements

- Python 3.9 or later
- NumPy
- SciPy
- Matplotlib
- scikit-learn

Install the dependencies with:

```bash
python -m pip install numpy scipy matplotlib scikit-learn
```

## Run

Place `ml_microb_ecol_may_2024.py` in the repository root, then run:

```bash
python ml_microb_ecol_may_2024.py
```

The script runs sequentially and opens figures using Matplotlib. Close each figure window to continue to the next result. It can also be opened in Google Colab or Jupyter for cell-by-cell execution.

## Data and reproducibility

The current script stores the numerical observations and binary labels directly in code; it does not load external files. Random distribution examples use NumPy's random-number generator and do not set a seed, so those particular plots vary between runs.

For a research-ready extension, consider moving input values to versioned CSV files, adding a data dictionary that defines all variables and class labels, fixing random seeds, and reporting held-out validation metrics.

## Repository layout

```text
.
├── README.md
└── ml_microb_ecol_may_2024.py
```

## Citation

---

## License

GPL v3.0
