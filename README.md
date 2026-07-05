# Indonesia Population Geospatial Analysis

A geospatial data analysis project that visualizes population distribution across Indonesian provinces using GeoPandas.

## Overview

This project demonstrates how Geographic Information Systems (GIS) and Python can be used to analyze and visualize population data. It includes basic exploratory data analysis and choropleth mapping of Indonesian provinces.

The notebook covers:

- Loading geospatial datasets
- Reading GeoJSON files with GeoPandas
- Exploring geographic boundaries
- Visualizing administrative regions
- Creating choropleth maps based on population
- Performing basic descriptive statistics

---

## Technologies Used

- Python
- GeoPandas
- Pandas
- NumPy
- Matplotlib

---

## Dataset

The project uses Indonesian provincial boundary data in GeoJSON format containing population information for each province.

Dataset format:

- GeoJSON

Main attributes include:

- Province Name
- Population
- Geometry

---

## Project Structure

```
.
├── notebook.ipynb
├── data/
│   └── indonesia-province-jml-penduduk.json
├── images/
├── requirements.txt
└── README.md
```

---

## Installation

Clone this repository:

```bash
git clone https://github.com/yourusername/indonesia-population-geospatial-analysis.git
```

Install dependencies:

```bash
pip install geopandas pandas matplotlib numpy
```

---

## Running the Project

Open the notebook:

```bash
jupyter notebook notebook.ipynb
```

Run each cell sequentially.

---

## Results

The project generates:

- Indonesia administrative boundary map
- Province boundary visualization
- Population choropleth map
- Basic descriptive statistics

---

## Learning Objectives

This project demonstrates practical skills in:

- Geospatial data processing
- GIS visualization
- Data exploration
- Choropleth mapping
- GeoJSON handling using Python

---

## License

This project is intended for educational and portfolio purposes.
