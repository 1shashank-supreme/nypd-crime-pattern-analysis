# NYPD Crime Pattern Analysis

A data-mining project that explores New York City arrest patterns and identifies geographic crime hotspots using unsupervised clustering.

The analysis uses the NYPD Arrest Data - Year-to-Date dataset, cleans and reduces the source fields, explores demographic and spatial distributions, and compares three clustering approaches:

- **K-Means**
- **Hierarchical Clustering**
- **DBSCAN**

## Project contents

- `Project_Final_Code.ipynb` - exploratory analysis, preprocessing, clustering models, visualizations, demographic crime profiling, and cluster evaluation
- `NYPD_Arrest_Data__Year_to_Date.csv` - original NYPD arrest dataset used in the project
- `modified_dataset.csv` - cleaned subset used for modeling
- `IS-733 Final Project Report – Group 11.pdf` - complete written report
- `Group 11- IS733 Poster.pdf` - project poster

## Dataset

The source dataset contains 260,503 arrest records with location, offense, legal category, borough, precinct, age, sex, and race fields.

The modeling workflow removes identifiers and unrelated administrative fields, handles missing values, scales geographic coordinates, and builds spatial clusters.

## Methods

1. Perform exploratory data analysis and distribution plots.
2. Clean and prepare demographic and geospatial fields.
3. Apply K-Means, Hierarchical Clustering, and DBSCAN.
4. Visualize arrest locations and estimated cluster centers.
5. Compare cluster quality using silhouette analysis.
6. Build demographic crime profiles and a geospatial hotspot map.

## Analysis tools

- Python
- pandas
- NumPy
- seaborn
- matplotlib
- scikit-learn
- SciPy
- Folium
- ydata-profiling
- GeoPy

## Running the notebook

```bash
python -m pip install pandas numpy seaborn matplotlib scikit-learn scipy folium geopy ydata-profiling
jupyter notebook
```

Open `Project_Final_Code.ipynb` and run the cells from top to bottom. The first notebook section may load the source dataset from a remote GitHub URL; the repository copy is also included for offline use.

## Key caveat

This project identifies patterns in arrest records. Arrest records indicate police activity and enforcement, not necessarily the incidence or perpetrators of crime. Clusters should not be interpreted as proof of criminal behavior by a neighborhood or demographic group.
