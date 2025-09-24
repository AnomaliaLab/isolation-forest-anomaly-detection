# Isolation Forest Anomaly Detection

This project demonstrates the use of the Isolation Forest algorithm for anomaly detection, with a focus on air quality data. It explores the effects of normalization and contamination factor, and evaluates model performance using metrics such as AUC-ROC.

## Project Structure

```
.
├── auc.ipynb                   # AUC-ROC evaluation for Isolation Forest
├── contamination_factor.ipynb  # Impact of contamination parameter
├── isolation_forest_v01.ipynb  # Initial implementation and experiments
├── isolation_forest_v02.ipynb  # Extended experiments and visualizations
├── normalization.ipynb         # Effect of normalization on results
├── Isolation_Forest.pdf        # Reference material
├── data/
│   └── air_quality.csv         # Air quality dataset
└── image/
    ├── img1.png
    └── img2.png
```

## Notebooks Overview

- **[auc.ipynb](auc.ipynb)**: Explains and computes the AUC-ROC metric for Isolation Forest anomaly detection.
- **[contamination_factor.ipynb](contamination_factor.ipynb)**: Analyzes how the contamination parameter affects anomaly detection results.
- **[normalization.ipynb](normalization.ipynb)**: Compares model performance with and without feature normalization.
- **[isolation_forest_v01.ipynb](isolation_forest_v01.ipynb)**: Initial implementation using air quality data.
- **[isolation_forest_v02.ipynb](isolation_forest_v02.ipynb)**: Advanced experiments, parameter sweeps, and visualizations.

## Data

The main dataset is [`data/air_quality.csv`](data/air_quality.csv), which contains air quality measurements used for anomaly detection.

## Requirements



Install dependencies with:

```sh
pip install -r requirements.txt
```

## Usage

1. Clone this repository.
2. Start Jupyter Notebook:

    ```sh
    jupyter notebook
    ```

3. Open and run the notebooks in the order you prefer.

## References

- [Isolation Forest (scikit-learn documentation)](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.IsolationForest.html)
- [Isolation Forest Theory](https://www.datacamp.com/tutorial/isolation-forest)
- [What is Isolation Forest? (GeeksforGeeks)](https://www.geeksforgeeks.org/what-is-isolation-forest/)

---

 