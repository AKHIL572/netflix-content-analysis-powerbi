# Netflix Content Strategy Analytics & Power BI Dashboard

## Project Overview

This project analyzes Netflix's content catalog to uncover insights about content growth, genre distribution, ratings, countries, and content types. The analysis combines Python for data analysis and Power BI for interactive dashboarding.

The objective is to help understand Netflix's content strategy and support business decisions related to content acquisition and audience preferences.

---

## Business Problem

Netflix wants to understand its content catalog to identify:

* Content growth trends
* Popular content types
* Country-wise distribution
* Genre preferences
* Rating distribution
* Content addition patterns

These insights can help support content acquisition and strategic business decisions.

---

## Dataset Information

* **Dataset:** Netflix Movies and TV Shows
* **Source:** Kaggle
* **Records:** 8,807
* **Features:** 12
* **Project Type:** Data Analytics
* **Tools:** Python, Pandas, Power BI

---

## Project Workflow

```text
Business Understanding
        ↓
Data Quality Assessment
        ↓
Exploratory Data Analysis
        ↓
Business Insights
        ↓
Dashboard Data Preparation
        ↓
Power BI Dashboard
```

---

## Project Structure

```text
netflix-content-analysis-powerbi/
│
├── data/
│   ├── raw/
│   │   └── netflix_titles.csv
│   │
│   └── processed/
│       ├── netflix_eda.csv
│       ├── netflix_dashboard.csv
│       ├── country_table.csv
│       └── genre_table.csv
│
├── notebooks/
│   ├── 01_business_and_data_understanding.ipynb
│   ├── 02_data_quality_assessment.ipynb
│   ├── 03_exploratory_data_analysis.ipynb
│   ├── 04_business_insights.ipynb
│   └── 05_dashboard_data_preparation.ipynb
│
├── dashboard/
│   └── netflix_dashboard.pbix
│
├── reports/
│   └── netflix_dashboard.pdf
│
└── README.md
```

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Power BI
* DAX

---

## Data Quality Assessment

The dataset was evaluated for:

* Missing values
* Duplicate records
* Data consistency issues
* Multi-value columns
* Duration inconsistencies
* Country and genre formatting issues

---

## Exploratory Data Analysis

The analysis explored:

* Movies vs TV Shows
* Content ratings
* Release year distribution
* Content additions over time
* Country analysis
* Genre analysis
* Movie duration distribution
* TV show seasons distribution

---

## Dashboard Features

### Executive Overview

* Total Titles
* Movies
* TV Shows
* Countries
* Genres
* Content Type Distribution
* Rating Distribution
* Content Growth Trend
* Top Countries

### Content Insights

* Average Movie Duration
* Average TV Seasons
* Most Common Rating
* Top Genres
* Movie Duration Distribution
* TV Seasons Distribution
* Country Contribution
* Rating Analysis

---

## Key Business Insights

* Movies dominate the Netflix catalog.
* Content additions increased significantly after 2015.
* The United States contributes the highest number of titles.
* TV-MA is the most common content rating.
* Drama and International Movies are highly represented.
* Most movies have durations between 80 and 120 minutes.
* Most TV shows consist of a single season.

---

## Power BI Data Model

Relationships:

* `netflix_dashboard → country_table`
* `netflix_dashboard → genre_table`

The project uses a star schema design for efficient filtering and analysis.

---

## Dashboard Preview

### Executive Overview

* KPI Cards
* Content Growth Trends
* Ratings Analysis
* Country Distribution

### Content Insights

* Genre Analysis
* Duration Analysis
* Country Contribution
* Rating by Content Type

---

## Skills Demonstrated

* Data Cleaning
* Data Quality Assessment
* Exploratory Data Analysis
* Data Visualization
* Business Insight Generation
* Data Modeling
* DAX Measures
* Power BI Dashboard Design

---

## Results

This project demonstrates an end-to-end data analytics workflow, from business understanding to dashboard development, providing actionable insights into Netflix's content catalog.

---

## Author

**Akhil T V**

* Aspiring Data Analyst
* Python | SQL | Power BI | Data Analytics

---
