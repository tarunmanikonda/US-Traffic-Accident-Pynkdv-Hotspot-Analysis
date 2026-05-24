# 🚦 Nationwide Traffic Accident Trend & Hotspot Analysis (2016–2023)

## 📌 Project Overview
This project analyzes nationwide traffic accident patterns across the United States using the **US Accidents (2016–2023)** dataset. The study combines **exploratory data visualization**, **network-based hotspot analysis**, and **geospatial mapping** to understand accident frequency, severity, weather influence, COVID-period changes, and high-risk road corridors.

The project uses **Plotly**, **PyNKDV**, **QGIS**, and **DuckDB** to analyze accident behavior and generate road-network-based hotspot visualizations for selected U.S. cities.

---

## 🎯 Project Objectives
- Analyze nationwide accident trends from **2016–2023**
- Study accident patterns by:
  - Year
  - Month
  - Severity
  - Weather conditions
  - Day vs Night
  - COVID vs Non-COVID periods
- Generate **Network Kernel Density Visualization (NKDV)** hotspot maps
- Identify **high-risk road corridors**
- Compare accident hotspot patterns across major U.S. cities

---

## 🛠️ Technologies Used

| Category | Tools / Libraries |
|----------|------------------|
| Programming | Python |
| Data Processing | Pandas, DuckDB |
| Visualization | Plotly |
| Geospatial Analysis | GeoPandas, PyNKDV |
| Mapping | QGIS |
| Data Format | Parquet, Shapefiles |
| Basemap | OpenStreetMap |

---

## 📂 Project Structure

```text
US-Traffic-Accident-Hotspot-Analysis/
│── README.md
│── requirements.txt
│── .gitignore
│
├── data/
│   ├── sample_data/
│   └── data_description.md
│
├── notebooks/
│   ├── preprocessing.ipynb
│   ├── plotly_analysis.ipynb
│   └── hotspot_analysis.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── visualization.py
│   ├── hotspot_analysis.py
│
├── shapefiles/
│   └── sample_hotspots/
│
├── outputs/
│   ├── plots/
│   ├── hotspot_maps/
│   └── screenshots/
│
├── presentation/
│   └── Final_Project_Presentation.pptx
│
└── report/
    └── Final_Report.pdf
```

---

## 📊 Exploratory Data Analysis

The project explores nationwide traffic accident behavior through interactive visualizations:

### ✔ Year-wise Accident Trend
Analysis of accident frequency changes across years.

### ✔ Month-wise Distribution
Seasonal accident trends and monthly comparison.

### ✔ Severity Distribution
Understanding accident severity patterns.

### ✔ Top States Analysis
Comparison of accident concentration across U.S. states.

### ✔ Weather Impact
Impact of weather conditions on accidents.

### ✔ Day vs Night Analysis
Comparison of accidents occurring during daytime and nighttime.

### ✔ COVID vs Non-COVID Comparison
Study of accident trends during the pandemic period.

---

## 🗺️ Network Hotspot Analysis (PyNKDV + QGIS)

Unlike traditional point-based maps, this project uses **Network Kernel Density Visualization (NKDV)** to estimate accident density along actual road networks.

### Selected Cities for Hotspot Analysis
- Columbus, Ohio
- Houston, Texas
- Los Angeles, California
- Miami, Florida
- New York City, New York

### Key Findings
- Accident hotspots remain concentrated around **major urban corridors**
- **Downtown grids, freeway connectors, ramps, and intersections** show persistent risk
- COVID-period years (**2020–2021**) show increased hotspot intensity in several cities
- Hotspots are **network-driven and corridor-based**, not randomly distributed

---

## 📷 Sample Results

### Year-wise Accident Trend
![Year Trend](outputs/screenshots/year_trend.png)

### Severity Distribution
![Severity](outputs/screenshots/severity_distribution.png)

### Example Hotspot Map
![Hotspot](outputs/screenshots/columbus_hotspot.png)

> Add screenshots from your Plotly charts and QGIS maps here.

---

## 📈 Dataset Information

**Dataset:** US Accidents (2016–2023)

Due to dataset size limitations, the raw dataset is not included in this repository.

Download from Kaggle:

[US Accidents Dataset](https://www.kaggle.com/datasets/sobhanmoosavi/us-accidents)

---

## ⚙️ Installation & Setup

### 1. Clone Repository

```bash
git clone https://github.com/yourusername/US-Traffic-Accident-Hotspot-Analysis.git
cd US-Traffic-Accident-Hotspot-Analysis
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run Project

#### Data Preprocessing
```bash
python src/preprocessing.py
```

#### Exploratory Visualization
```bash
python src/visualization.py
```

#### Hotspot Analysis
```bash
python src/hotspot_analysis.py
```

---

## 📌 Key Skills Demonstrated

- Data Cleaning & Preprocessing
- Large Dataset Handling
- Exploratory Data Analysis (EDA)
- Interactive Visualization
- Geospatial Analysis
- Spatial Hotspot Detection
- GIS Mapping
- Data Interpretation & Reporting

---

## 🔮 Future Improvements
- Machine Learning for accident severity prediction
- Interactive dashboard deployment
- Real-time accident hotspot analysis
- Additional city-level comparison

---

## 📄 Final Report
The complete academic report is available here:

📁 `report/Final_Report.pdf`

---

## 👤 Author

**Tarun Manikonda**  
Graduate Student – Data Science  
Lewis University

GitHub: https://github.com/yourusername  
LinkedIn: https://linkedin.com/in/yourprofile

---

## ⭐ If you found this project useful, consider giving it a star!