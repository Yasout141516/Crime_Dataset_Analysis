# Crime Incidents Data Analysis

An end-to-end data cleaning and exploratory analysis project built in Python using a real-world messy crime dataset from Kaggle.

---

## Overview

This project takes a deliberately messy 5,000-row crime incidents dataset and walks through the full data analyst workflow: understanding the raw data, cleaning it systematically, validating each step, and extracting insights through visualisation.

The notebook is structured around three concrete analysis questions rather than just producing charts for the sake of it:

1. Which crime types and districts have the highest incident rates?
2. Does crime follow a temporal pattern — by hour, month, or day of week?
3. What is the relationship between crime severity, property loss, and case resolution?

---

## Dataset

**Source:** [Messy Crime Dataset for Data Cleaning Practice](https://www.kaggle.com/datasets/sananshaikh/messy-crime-dataset-for-data-cleaning-practice) — Kaggle

**Size:** 5,250 rows × 33 columns (before deduplication)

**Key issues present in the raw data:**
- 100+ inconsistent categorical variants (e.g. `asslt`, `ASSAULT`, `Assault & Battery` all meaning the same thing)
- Mixed date formats across a single column
- Out-of-range numeric values (negative ages, impossible coordinates)
- 12–27% missingness across several columns
- ~200 duplicate rows

---

## Project Structure

```
├── Crime_Dataset_Improved.ipynb   # Main notebook
├── crime_incidents_cleaned.csv    # Output: cleaned dataset
└── README.md
```

---

## Notebook Walkthrough

### 1. Setup & Data Loading
Imports and loads the raw dataset via the Kaggle API in Google Colab.

### 2. Initial Exploratory Summary
A reusable `summ_and_report()` function prints shape, duplicate count, data types, descriptive statistics, and null counts — giving a full picture of data quality before any changes are made.

### 3. Data Cleaning

Each step is followed by a validation check to confirm it worked.

| Column | Issue | Fix |
|---|---|---|
| `crime_type` | 100+ spelling/case variants | Strip whitespace → lowercase → map to canonical labels |
| `district` | Mixed case, abbreviations | Same normalisation approach |
| `incident_datetime` | Mixed date formats | Custom parser trying multiple format strings |
| `suspect_age` / `victim_age` | Negatives, values > 120, 12–21% missing | Nullify out-of-range values; **retain NaN** (not median-filled) |
| `latitude` / `longitude` | Values outside valid geographic range | Nullify; **not filled** to avoid false map hotspots |
| `severity` | Numeric codes mixed with text labels | Map both to consistent text labels |
| `case_status` | Spelling variants, mixed case | Normalise and fill unknown |
| `reported_online` | Mixed boolean representations | Map to True/False |

**Design decision — missing ages:** With 20%+ missingness in `suspect_age`, filling with the median would inject hundreds of identical values and create an artificial spike in any age distribution chart. NaN values are retained and noted in analysis.

### 4. Analysis & Visualisation

Each chart includes a printed insight summarising what the data shows, not just what it looks like.

- Top 10 crime types by frequency
- Incidents by district
- Crime count by hour of day
- Crime count by month
- Crime count by day of week
- Severity distribution (pie chart)
- Property loss by severity level (box plot)
- Case status distribution

---

## Key Findings

| Question | Finding |
|---|---|
| Crime type / district | Theft, Assault, and Burglary account for the majority of incidents; one district has a disproportionately high count |
| Temporal patterns | Crime concentrates in specific hours and months, with meaningful variation across days of the week |
| Severity & resolution | Higher-severity crimes tend to have larger property losses; a significant share of cases remain unresolved or open |

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Python 3 | Core language |
| pandas | Data cleaning and manipulation |
| NumPy | Numeric operations and outlier handling |
| matplotlib | Base visualisation |
| seaborn | Statistical plots (box plots) |
| Google Colab | Runtime environment |
| Kaggle API | Programmatic dataset download |

---

## How to Run

1. Open the notebook in Google Colab
2. Add your Kaggle API key (`kaggle.json`) to the Colab environment
3. Run all cells top to bottom — the dataset is downloaded and unzipped automatically

---


