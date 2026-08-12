# Italian Wine Quality & Variety Segmentation via Hierarchical Clustering

## Project Overview
This project uses unsupervised machine learning—specifically **Agglomerative Hierarchical Clustering**—to segment wines cultivated in Italy based on 13 chemical properties (e.g., alcohol content, flavonoids, phenols, color intensity).

## Dataset Summary
- **Source:** Italian Wine Chemical Dataset
- **Features (13):** Alcohol, Malic Acid, Ash, Alcalinity of Ash, Magnesium, Total Phenols, Flavanoids, Nonflavanoid Phenols, Proanthocyanins, Color Intensity, Hue, OD280/OD315 of diluted wines, Proline.

## Workflow & Methodology
1. **Data pre-processing - Exploratory Data Analysis (EDA):** Feature distribution checks and correlation matrices.
2. **Preprocessing:** Standardizing features using `StandardScaler` to ensure uniform scale across measurements.
3. **Distance Matrix & Linkage Comparison:** Feature scaling, Evaluating Single, Complete, Average, and Ward's linkage methods.
4. **Hierarchical clustering and dendrogram visualisation:** Analyzing tree heights to select the optimal cut threshold.
5. **Agglomerative clustering:** Mapping identified chemical clusters back to physical wine characteristics.

## Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, Scikit-Learn, SciPy, Matplotlib, Seaborn
