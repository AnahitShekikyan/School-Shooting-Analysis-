# School Shooting Analysis

## Overview
This project provides an **exploratory and predictive analysis** of U.S. school shooting incidents using clustering and time series models.  
The work aims to address a critical societal issue, generate public interest, promote interdisciplinary collaboration, and contribute to real-world awareness.

---
## Objectives
- Identify **patterns and similarities** among incidents.
- Detect **changes in frequency and distribution** over time.
- Provide **data visualizations** for public awareness and academic research.
- Experiment with **predictive modeling** approaches (clustering, time series).

---
## Data Source
**Dataset**: [School Shooting Data (Kaggle)](https://www.kaggle.com/)  
**Provider**: CNN (compiled from open-source databases, news reports, police records, school websites, and Northwestern Institute on Complex Systems (NICO) data 2009–2013)

- **Inclusion Criteria**: At least one person shot (excluding the shooter) on school property.  
- **Exclusions**: Incidents where the shooter was only law enforcement or security.  
- **Notes**:  
  - "Race" column = largest racial demographic in student body (not always majority).  
  - Missing values = unavailable or not estimable.  

**License**: MIT License  

---
## Methodology
1. **Exploratory Data Analysis (EDA)**  
   - Statistical summaries  
   - Incident frequency charts  
   - Geographic heatmaps and time trends  

2. **Modeling Approaches**  
   - **Clustering models** (e.g., KMeans, hierarchical) for grouping incidents  
   - **Time series models** (trend analysis across years)  
   - **Classification models** (optional, depending on data quality)  

3. **Visualization**  
   - Heatmaps of killed and injured per state and year  
   - Trend lines and bar charts for temporal patterns  
   - Cluster plots for insights  

---
## Tools and Libraries
- Python 3.x  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  
- Jupyter Notebook  

---
## Project Structure

| Folder / File                     | Description                                |
|-----------------------------------|--------------------------------------------|
| `data/school_shootings.csv`       | Dataset(s) used for analysis               |
| `notebooks/School_Shooting_Analysis.ipynb` | Jupyter notebook                     |
| `reports/School_Shooting_Analysis.pdf`     | Final PDF output                      |
| `visuals/school_shootings_map.html`        | Interactive visualization (map)       |
| `README.md`                       | Project documentation                      |

---
## Interactive Map
Explore the interactive map, that visualizes the geographic distribution of school shootings across the U.S.
[View the Interactive Map] (file:///C:/Users/annas/Downloads/School%20Shooting%20Dataset/notebooks/school_shootings_map.html)

