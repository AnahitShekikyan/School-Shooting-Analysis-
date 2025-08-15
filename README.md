# School Shooting Analysis

## Overview
An exploratory and predictive analysis of U.S. school shooting incidents using clustering and time series models.  
The project aims to address a critical societal issue, generate public interest, promote interdisciplinary collaboration, and contribute to real-world impact.

## Objective
The analysis focuses on:
- Identifying patterns and similarities among incidents.
- Detecting changes in frequency and distribution over time.
- Providing visualizations for public awareness and academic research.

## Data Source
**Source**: [School Shooting Data on Kaggle](https://www.kaggle.com/)  
**Provider**: CNN, with data compiled from:
- Open-source databases
- News reports
- Police records
- School websites
- Northwestern Institute on Complex Systems (NICO) data (2009–2013)

**Inclusion Criteria**:
- At least one person shot (excluding the shooter) on school property.
- Locations include buildings, athletic fields, parking lots, stadiums, and buses.
- Accidental discharges and BB gun injuries included if criteria are met.

**Exclusions**:
- Incidents where the sole shooter was law enforcement or a security officer.

**Notes**:
- Race column represents the largest racial demographic in the student body; may not indicate a majority.
- Missing values indicate that an estimate could not be determined.

**License**: MIT License

## Methodology
1. **Exploratory Data Analysis (EDA)**:
   - Statistical summaries
   - Incident frequency charts
   - Geospatial mapping

2. **Modeling**:
   - **Clustering models** to group incidents by characteristics.
   - **Time series models** to analyze trends over time.
   - **Optional classification models** based on data quality and requirements.

3. **Visualization**:
   - Heatmaps for geographic concentration
   - Trend lines for temporal analysis
   - Cluster plots for grouping insights

## Tools and Libraries
- Python 3.x
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Structure
