# 🚦 US Traffic Accident Hotspot Analysis (2016–2023)

**Finding where accidents concentrate on real road corridors with Network Kernel Density Visualization (PyNKDV), QGIS, and Plotly**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-Data%20Processing-FFF000?logo=duckdb&logoColor=black)
![Plotly](https://img.shields.io/badge/Plotly-Visualization-3F4F75?logo=plotly&logoColor=white)
![QGIS](https://img.shields.io/badge/QGIS-GIS%20Mapping-589632?logo=qgis&logoColor=white)
![PyNKDV](https://img.shields.io/badge/PyNKDV-Network%20KDE-E34F26)
![Status](https://img.shields.io/badge/Status-Completed-success)

> M.S. Data Science capstone project, Lewis University (Spring 2026)

<p align="center">
  <img src="outputs/NewYork/NewYork_NY_2019.png" width="49%" alt="New York City PyNKDV hotspot map, 2019"/>
  <img src="outputs/Columbus/Columbus_OH_2019_street.png" width="49%" alt="Columbus 2019 street-level PyNKDV hotspot map"/>
</p>

---

## 📌 Table of Contents
- [Overview](#-overview)
- [Key Findings](#-key-findings)
- [Dataset](#-dataset)
- [Tech Stack](#-tech-stack)
- [Methodology](#-methodology)
- [Results: Exploratory Analysis](#-results-exploratory-analysis)
- [Results: Network Hotspot Analysis](#-results-network-hotspot-analysis)
- [City Hotspot Signatures](#-city-hotspot-signatures)
- [Project Structure](#-project-structure)
- [How to Run](#-how-to-run)
- [Data Ethics & Limitations](#-data-ethics--limitations)
- [Authors](#-authors)

---

## 🔍 Overview

Road traffic accidents are a persistent public safety and economic problem in the United States. Most studies look at regional data or a single factor such as weather. This project analyzes **7.7 million accident records** at national scale and then zooms in to the **road-segment level** in five major U.S. cities.

Standard hotspot maps spread density in circles across open space. Crashes happen on roads, so this project uses **Network Kernel Density Estimation (NKDE)** through **PyNKDV**, which spreads accident density *along the road network*. The output highlights continuous high-risk corridors, intersections, ramps, and bridge approaches instead of isolated points.

**Objectives**
1. Analyze nationwide accident trends by time, location, and conditions
2. Build interactive Plotly visualizations (year, month, severity, state, weather, day/night, COVID period)
3. Generate year-wise PyNKDV hotspot maps and compare **2019 → 2020–2021 (COVID) → 2022**
4. Identify persistent high-risk road corridors in **Columbus, Houston, Los Angeles, Miami, and New York City**
5. Produce QGIS maps at full-city and street level for corridor-level safety insights

---

## 💡 Key Findings

| Area | Finding |
|---|---|
| 📈 **Trend** | Accidents grew from **410,243 (2016)** to **1,761,887 (2022)**. Incomplete 2023 data (Jan–Mar only) was excluded from trend charts. |
| 📅 **Seasonality** | Accidents peak in **December (846K)**, November, and October. July is lowest. |
| ⚠️ **Severity** | **Severity 2 dominates** with 5.9M records. Severity 4 (most severe) has 197K. |
| 🗺️ **States** | **California (1.67M)**, Florida (858K), and Texas (569K) lead all states. |
| 🌤️ **Weather** | Most accidents happen in **Clear/Cloudy** weather, which reflects traffic exposure rather than higher risk. |
| 🌙 **Day vs Night** | **69.5% day / 30.5% night** |
| 🦠 **COVID** | 2020–2021 recorded **2.74M** accidents vs **1.84M** in 2018–2019, with a shift toward moderate-severity crashes. |
| 🛣️ **Hotspots** | Hotspots are **persistent and corridor-driven**. They intensified during 2020–2021 and stabilized in 2022 along the same high-risk roads. |

---

## 📊 Dataset

- **Source:** [US Accidents (2016–2023)](https://www.kaggle.com/datasets/sobhanmoosavi/us-accidents) on Kaggle
- **Scale:** 7,718,230 records after cleaning, nationwide
- **Key fields:** `Severity`, `Start_Time`, `Start_Lat`, `Start_Lng`, `State`, `City`, `Weather_Condition`, `Visibility`, `Sunrise_Sunset`
- **Road networks:** OpenStreetMap shapefiles for each study city

> ⚠️ The raw dataset is **not included** in this repository (size and Kaggle terms). Download it from Kaggle before running the notebooks.

---

## 🛠 Tech Stack

| Purpose | Tools |
|---|---|
| Data processing | **DuckDB**, Pandas, Parquet |
| Visualization | **Plotly** (Graph Objects & Express) |
| Network hotspot analysis | **PyNKDV** (Network Kernel Density Visualization) |
| GIS mapping | **QGIS**, OpenStreetMap basemaps |
| Language | Python |

---

## ⚙️ Methodology

```
Kaggle CSV (raw)
     │
     ▼
DuckDB preprocessing ─► cleaning, type conversion, feature engineering
     │
     ▼
us_accidents_cleaned.parquet ─► split into year-wise Parquet files (2016–2023)
     │
     ├──► Plotly EDA (trends, severity, states, weather, day/night, COVID)
     │
     └──► PyNKDV on OSM road networks (5 cities × 3 periods)
                │
                ▼
          Hotspot shapefiles ─► QGIS styling (0–50 scale) ─► full-city & street-level maps
```

### 1. Preprocessing with DuckDB
The raw CSV is too large to load comfortably in pandas, so **DuckDB** was used to:
- Select core columns and convert types (numeric, timestamp)
- Engineer features: `Year`, `Month`, `Hour`, `DayOfWeek`, `Season`, `Is_COVID`, `Weather_Group`, `Visibility_Group`
- Remove invalid rows: missing timestamps, out-of-US coordinates, missing state/severity, impossible temperature, visibility, or wind values
- Export to **compressed Parquet** and split by year so PyNKDV can run on local hardware

### 2. Exploratory Visualization with Plotly
Interactive charts covering yearly and monthly trends, severity distribution, top 10 states, severity mix by state and year, weather groups, day vs night, and COVID (2020–2021) vs non-COVID (2018–2019) comparisons. Both groups use two years so the comparison is fair.

### 3. Network Hotspot Analysis with PyNKDV
**How NKDE works:**
1. Each accident point is projected onto its nearest road segment
2. Its influence spreads **along connected roads**, not in a circle, within a set bandwidth
3. Each road segment receives a density value, producing continuous hotspot corridors

Run for **5 cities** across **2019, 2020–2021, and 2022**.

### 4. QGIS Mapping
Shapefiles were styled in QGIS with graduated color symbology (🟢 low → 🟡 moderate → 🔴 high) on a **consistent 0–50 intensity scale** for fair comparison, over OpenStreetMap basemaps. Each city has a full-city view and a street-level zoom.

---

## 📈 Results: Exploratory Analysis

The interactive Plotly charts are in the notebooks below. To explore them, download the `.html` file and open it in your browser, since GitHub doesn't run interactive charts.

| Notebook | What it covers | Interactive version |
|---|---|---|
| [PhaseA_preprocessing.ipynb](notebooks/PhaseA_preprocessing.ipynb) | DuckDB cleaning, feature engineering, Parquet export | [HTML](notebooks/PhaseA_preprocessing.html) |
| [PhaseB_Ploty.ipynb](notebooks/PhaseB_Ploty.ipynb) | Year, month, severity, top states, weather, day/night, COVID charts | [HTML](notebooks/PhaseB_Ploty.html) · [Updated HTML](notebooks/PhaseB_Ploty_Updated.html) |
| [PhaseB_PyNKDV_Year_Comparison.ipynb](notebooks/PhaseB_PyNKDV_Year_Comparison.ipynb) | Year-wise PyNKDV hotspot generation and comparison | [HTML](notebooks/PhaseB_PyNKDV_Year_Comparison.html) |

---

## 🗺️ Results: Network Hotspot Analysis

Maps use a consistent 0–50 intensity scale: 🟢 low → 🟡 moderate → 🔴 high.

<details open>
<summary><b>Columbus, OH</b></summary>

Core-centered: hotspots focus on the downtown grid, expand in 2020–2021, then settle onto the same corridors in 2022.

| | 2019 (Baseline) | 2020–2021 (COVID) | 2022 (Post-COVID) |
|:---:|:---:|:---:|:---:|
| **Full city** | ![Columbus, OH 2019](outputs/Columbus/Columbus_OH_2019.png) | ![Columbus, OH 2020_2021](outputs/Columbus/Columbus_OH_2020_2021.png) | ![Columbus, OH 2022](outputs/Columbus/Columbus_OH_2022.png) |
| **Street level** | ![Columbus, OH 2019 street](outputs/Columbus/Columbus_OH_2019_street.png) | ![Columbus, OH 2020_2021 street](outputs/Columbus/Columbus_OH_2020_2021_street.png) | ![Columbus, OH 2022 street](outputs/Columbus/Columbus_OH_2022_street.png) |

</details>

<details>
<summary><b>Houston, TX</b></summary>

Widest spread: high-density corridors cover a large connected road system.

| | 2019 (Baseline) | 2020–2021 (COVID) | 2022 (Post-COVID) |
|:---:|:---:|:---:|:---:|
| **Full city** | ![Houston, TX 2019](outputs/Houston/Houston_TX_2019.png) | ![Houston, TX 2020_2021](outputs/Houston/Houston_TX_2020_2021.png) | ![Houston, TX 2022](outputs/Houston/Houston_TX_2022.png) |
| **Street level** | ![Houston, TX 2019 street](outputs/Houston/Houston_TX_2019_street.png) | ![Houston, TX 2020_2021 street](outputs/Houston/Houston_TX_2020_2021_street.png) | ![Houston, TX 2022 street](outputs/Houston/Houston_TX_2022_street.png) |

</details>

<details>
<summary><b>Los Angeles, CA</b></summary>

Freeway-dominated: long linear corridors around interchanges, ramps and downtown connectors.

| | 2019 (Baseline) | 2020–2021 (COVID) | 2022 (Post-COVID) |
|:---:|:---:|:---:|:---:|
| **Full city** | ![Los Angeles, CA 2019](outputs/Los_Angeles/Los_Angeles_CA_2019.png) | ![Los Angeles, CA 2020_2021](outputs/Los_Angeles/Los_Angeles_CA_2020_2021.png) | ![Los Angeles, CA 2022](outputs/Los_Angeles/Los_Angeles_CA_2022.png) |
| **Street level** | ![Los Angeles, CA 2019 street](outputs/Los_Angeles/Los_Angeles_CA_2019_street.png) | ![Los Angeles, CA 2020_2021 street](outputs/Los_Angeles/Los_Angeles_CA_2020_2021_street.png) | ![Los Angeles, CA 2022 street](outputs/Los_Angeles/Los_Angeles_CA_2022_street.png) |

</details>

<details>
<summary><b>Miami, FL</b></summary>

Elongated north–south: shaped by coastal geography and bridge approaches.

| | 2019 (Baseline) | 2020–2021 (COVID) | 2022 (Post-COVID) |
|:---:|:---:|:---:|:---:|
| **Full city** | ![Miami, FL 2019](outputs/Miami/Miami_FL_2019.png) | ![Miami, FL 2020_2021](outputs/Miami/Miami_FL_2020_2021.png) | ![Miami, FL 2022](outputs/Miami/Miami_FL_2022.png) |
| **Street level** | ![Miami, FL 2019 street](outputs/Miami/Miami_FL_2019_street.png) | ![Miami, FL 2020_2021 street](outputs/Miami/Miami_FL_2020_2021_street.png) | ![Miami, FL 2022 street](outputs/Miami/Miami_FL_2022_street.png) |

</details>

<details>
<summary><b>New York City</b></summary>

Compact and dense: a persistent hotspot along Manhattan's street grid.

| | 2019 (Baseline) | 2020–2021 (COVID) | 2022 (Post-COVID) |
|:---:|:---:|:---:|:---:|
| **Full city** | ![New York City 2019](outputs/New_York/New_York_NY_2019.png) | ![New York City 2020_2021](outputs/New_York/New_York_NY_2020_2021.png) | ![New York City 2022](outputs/New_York/New_York_NY_2022.png) |
| **Street level** | ![New York City 2019 street](outputs/New_York/New_York_NY_2019_street.png) | ![New York City 2020_2021 street](outputs/New_York/New_York_NY_2020_2021_street.png) | ![New York City 2022 street](outputs/New_York/New_York_NY_2022_street.png) |

</details>

Street-level maps show that risk concentrates where roads connect: **downtown grids, freeway interchanges, ramps, bridge approaches, and major intersections**.

---

## 🏙️ City Hotspot Signatures

Each city has its own hotspot pattern, shaped by its road network and geography:

| City | Pattern | Driven by |
|---|---|---|
| **Columbus, OH** | Core-centered | Downtown grid, arterial roads, intersection-heavy zones |
| **Houston, TX** | Widest spread | Large connected road system, freeway connectors, multi-directional traffic |
| **Los Angeles, CA** | Linear, freeway-dominated | Freeway interchanges, ramps, downtown connectors |
| **Miami, FL** | Elongated north–south | Coastal geography, bridge approaches, limited corridors |
| **New York City** | Compact & dense | Manhattan grid, major avenues, bridge-access roads |

**Takeaway:** a one-size-fits-all safety strategy will not work. Interventions should target **entire corridors** (signal timing, intersection redesign, ramp/merge management, speed control, bridge-access improvements) rather than single crash points.

---

## 📁 Project Structure

```
├── notebooks/
│   ├── PhaseA_preprocessing.ipynb            # DuckDB cleaning & Parquet export
│   ├── PhaseA_preprocessing.html
│   ├── PhaseB_Ploty.ipynb                    # Plotly exploratory charts
│   ├── PhaseB_Ploty.html
│   ├── PhaseB_Ploty_Updated.html
│   ├── PhaseB_PyNKDV_Year_Comparison.ipynb   # PyNKDV year-wise hotspots
│   └── PhaseB_PyNKDV_Year_Comparison.html
├── outputs/                                  # QGIS hotspot maps per city
│   ├── Columbus/
│   ├── Houston/
│   ├── Los_Angeles/
│   ├── Miami/
│   └── New_York/
└── README.md
```

---

## ▶️ How to Run

```bash
# 1. Clone the repository
git clone https://github.com/tarunmanikonda/<repo-name>.git
cd <repo-name>

# 2. Install dependencies
pip install duckdb pandas pyarrow plotly
# PyNKDV: install per the official PyNKDV documentation (Chan et al., 2023)

# 3. Download the dataset from Kaggle and update the file path in PhaseA_preprocessing.ipynb

# 4. Run the notebooks in order:
#    PhaseA_preprocessing → PhaseB_Ploty → PhaseB_PyNKDV_Year_Comparison
```

Load the generated shapefiles into **QGIS**, apply graduated symbology on the density field (0–50 scale), and add an OpenStreetMap basemap.

---

## ⚖️ Data Ethics & Limitations

- **Privacy:** No individual crashes are analyzed. Results are aggregated at road-segment, corridor, city, and year level.
- **Reporting bias:** Areas with stronger monitoring may show more accidents. Underreported areas may look safer than they are.
- **Exposure:** High density in big cities partly reflects more traffic, not necessarily less safe roads.
- **Partial year:** 2023 contains only January–March, so it was excluded from full-year trends.
- **Use:** These maps are a **decision-support tool** for corridor safety review. They do not replace engineering judgment or community input.

---

## 👥 Authors

**Tarun Manikonda**
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/tarun-manikonda-8514541b8)
[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)](https://github.com/tarunmanikonda)

**Shivcharan Kamilla**

*M.S. Data Science, Lewis University (Spring 2026)*

---

## 🙏 Acknowledgments
- Sobhan Moosavi et al. for the [US Accidents dataset](https://www.kaggle.com/datasets/sobhanmoosavi/us-accidents)
- Chan T.N. et al. (2023), *PyNKDV: An Efficient Network Kernel Density Visualization Library*
- Xie Z. & Yan J. (2008), *Kernel Density Estimation of Traffic Accidents in a Network Space*
- OpenStreetMap contributors

⭐ If you found this project useful, consider giving it a star!
