# Olympics EDA — Exploratory Data Analysis
---
## PROJECT OVERVIEW:
An end-to-end Exploratory Data Analysis (EDA) of the Olympic Games dataset covering **120 years** of Olympic history (1896–2016), built with Python, Pandas, Matplotlib, and Seaborn.

![OLYMPICS EDA](./Olympic%20logo.jpeg)
---

## OBJECTIVES:
- Understand the structure and quality of the Olympic Games dataset
- Clean and preprocess raw data by handling duplicates and missing values
- Analyze athlete demographics including age, height, weight, and gender distribution
- Explore medal trends and participation growth across 120 years (1896–2016)
- Compare country performance by gold medals, participation, and average athlete age
- Identify sport-wise patterns such as unique events, median heights, and average weights
- Highlight standout athletes including the tallest, heaviest, and most decorated
- Visualize relationships between key variables such as height, weight, age, and medals

---
## DATASET:
THE DATASET CONTAINS 70,000 ROWS AND 15 COLUMNS
- `ID` — Unique athlete identifier
- `Name` — Full name of the athlete
- `Sex` — Gender of the athlete (M/F)
- `Age` — Age of the athlete
- `Height` — Athlete height in cm
- `Weight` — Athlete weight in kg
- `Team` — Team or country name
- `NOC` — National Olympic Committee country code
- `Games` — Year and season of the Games (e.g. 2016 Summer)
- `Year` — Year the Games were held (1896–2016)
- `Season` — Summer or Winter Olympics
- `City` — Host city of the Games
- `Sport` — Sport category
- `Event` — Specific event within the sport
- `Medal` — Medal won (Gold, Silver, Bronze, or NaN if none)

---
## Project Workflow:

```
1. Import Libraries
       ↓
2. Load Dataset
       ↓
3. Initial Exploration
       ↓
4. Data Cleaning
       ↓
5. Exploratory Data Analysis & Visualization
```

---
## 📋 Notebook Walkthrough

### Task 1 — Import Libraries
Imported NumPy, Pandas, Matplotlib, and Seaborn.

### Task 2 — Load Dataset
Loaded `dataset_olympics.csv` using Pandas with encoding error handling.

### Task 3 — Initial Exploration
- `df.head()` / `df.tail()` — preview data
- `df.shape` — dataset dimensions
- `df.dtypes` — column data types
- `df.info()` — structure and null counts
- `df.describe()` — statistical summary (numeric)
- `df.describe(include=['str','object'])` — categorical summary

### Task 4 — Data Cleaning
- Checked missing values with `df.isnull().sum()`
- Detected and removed duplicate rows with `df.drop_duplicates()`

### Task 5 — Exploratory Data Analysis

#### 📌 Distribution Analysis
- **Gender Distribution** — countplot of male vs female athletes
- **Age Distribution** — histogram with KDE
- **Height Distribution** — histogram with KDE
- **Weight Distribution** — histogram with KDE
- **Medal Distribution** — countplot of Gold, Silver, Bronze

#### 📌 Trends Over Time
- **Medal Distribution Over the Years** — countplot grouped by medal type per year
- **Average Athlete Age per Year** — groupby Year → mean Age
- **Number of Participants Over the Years** — unique athletes per year

#### 📌 Country Analysis
- **Gold Medals per Country** — grouped by NOC, counted medals
- **Most Decorated Country** — country with highest participation
- **Top 30 Countries by Highest Average Age**
- **Top 30 Countries by Lowest Average Age**
- **Participants by Country and Gender** — grouped by NOC and Sex

#### 📌 Sport Analysis
- **Median Height per Sport** — tallest and shortest sport identified
- **Number of Unique Events per Sport** — bar chart
- **Average Weight by Sport and Gender** — grouped by Sport and Sex

#### 📌 Athlete Highlights
- **Tallest Athlete** — filtered by max height
- **Heaviest Athlete** — filtered by max weight
- **Pakistan's Gold Medals** — filtered by NOC == 'PAK'

#### 📌 Advanced Visualizations
- **Scatter Plot** — Height vs Weight colored by Medal
- **Box Plot** — Age distribution by Season (Summer vs Winter)
- **Violin Plot** — Height distribution by Medal type
- **Heatmap** — Medal count by Country and Year (pivot table)

---

## 📈 Key Insights

- 🥇 **USA** dominates gold medals with 747 wins
- 🏊 **Athletics and Swimming** have the most unique events
- 📏 **Basketball players** are among the tallest athletes
- 📅 Athlete participation has grown **significantly** over the decades
- ⚖️ Male athletes are on average **heavier and taller** than female athletes
- 🏔️ **Winter Olympics** athletes tend to be older than Summer athletes

---

## ▶️ How to Run

1. Clone the repository
```bash
git clone https://github.com/huzaifawaheed10/OLYMPICS_DATA-ANALYSIS_EDA
```

2. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn
```

3. Launch the notebook
```bash
jupyter notebook OLYMPICS_EDA.ipynb
```

---

## Contact:
For any queries, feel free to reach out at:


GitHub: https://github.com/huzaifawaheed10/NEW-YORK-AIRBNB-EDA

LinkedIn: www.linkedin.com/in/malak-huzaifa-waheed-5654a2384
---

## ⭐ If you found this project helpful, please give it a star!