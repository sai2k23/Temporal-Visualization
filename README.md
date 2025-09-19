 # ⏳ Temporal Data Visualization

This project demonstrates **Temporal Data Visualization** (time-based charts) using **Chart.js**. It shows how to build multiple charts with data across time using different data sources.

---

## 📖 Overview

Temporal visualization shows how data changes across **time** (hours, days, months, years).  

Examples include:

- Website visits per day  
- Sales trends over weeks  
- Stock price movements  

Common chart types for temporal visualization are:

- Line Chart  
- Bar Chart  
- Stacked Bar Chart  
- Area Chart  
- Timeline (scatter)  

---

## 🚀 Features

- Implemented **five chart types**:  
  - **Line Chart** → Inline data array  
  - **Bar Chart** → Data loaded from JSON file  
  - **Stacked Bar Chart** → Data loaded from CSV using PapaParse  
  - **Area Chart** → Data fetched from a mock API (json-server)  
  - **Timeline (Scatter)** → Live updating events with time scale  
- Built navigation bar to switch between visualizations  
- Explored multiple **data loading techniques**: Inline, JSON, CSV, API fetch, and live updates  

---

## 📂 Project Structure

- **Linechart.html** → Inline dataset with Chart.js line chart  
- **Barchart.html** → Loads data from `data.json`  
- **Stackedbar.html** → Loads data from `data.csv` using PapaParse  
- **Areachart.html** → Fetches from mock API served by `json-server`  
- **Timeline.html** → Timeline scatter chart with live updating  
- **data.json** → Sample JSON dataset  
- **data.csv** → Sample CSV dataset  
- **db.json** → Mock API data source for json-server  

---

## ⚙️ Setup and Installation

### 1. Clone Repository

```bash
git clone https://github.com/sai2k23/Temporal-Visualization.git
cd Temporal-Visualization
```

### 2. Run Charts Locally

Simply open any HTML file (`Linechart.html`, `Barchart.html`, etc.) in your browser.

### 3. Run Mock API for Area Chart

Install `json-server` globally (only once):

```bash
npm install -g json-server
```

Start mock API server:

```bash
json-server --watch db.json --port 3000
```

The area chart will now fetch data from:

```
http://localhost:3000/visits
```

---

## 📊 Example Data

### JSON (`data.json`)
```json
[
  { "date": "2025-09-10", "category": "Blog", "visits": 120 },
  { "date": "2025-09-10", "category": "Shop", "visits": 80 },
  { "date": "2025-09-11", "category": "Blog", "visits": 150 },
  { "date": "2025-09-11", "category": "Shop", "visits": 100 },
  { "date": "2025-09-12", "category": "Blog", "visits": 200 },
  { "date": "2025-09-12", "category": "Shop", "visits": 90 }
]
```

### CSV (`data.csv`)
```csv
date,category,visits
2025-09-10,Blog,120
2025-09-10,Shop,80
2025-09-11,Blog,150
2025-09-11,Shop,100
2025-09-12,Blog,200
2025-09-12,Shop,90
```

---

## 📸 Output

- **Line Chart** → Trend of website visits  
- **Bar Chart** → Visits grouped by category  
- **Stacked Bar Chart** → Cumulative totals across time  
- **Area Chart** → Time-series area with API fetch  
- **Timeline (Scatter)** → Events plotted on time axis with categories  

*(Insert screenshots here)*  

---

## 📝 Learnings

- Chart.js usage for multiple temporal chart types.  
- How to load data from **Inline arrays, JSON, CSV, API, and live updates**.  
- Difference between visualizing **raw vs stacked** data.  
- Chart.js plugins like `chartjs-adapter-date-fns` for time scales.  
