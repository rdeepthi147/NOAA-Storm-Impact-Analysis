# 🌪️ Bayesian Statistical Modelling of Human and Economic Impact Severity in Severe Weather Events

### A Regional and Seasonal Analysis Using NOAA Storm Events Data

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Status](https://img.shields.io/badge/Project-Academic%20Research-orange)
![Domain](https://img.shields.io/badge/Domain-Statistical%20Modelling-purple)
![Dataset](https://img.shields.io/badge/Data-NOAA-green)

---

## 📌 1. Project Overview

Severe weather events such as storms, floods, tornadoes, and hurricanes can cause significant human casualties and economic damage.

This project investigates the relationship between severe weather events and their associated human and economic impacts using statistical modelling and Bayesian probabilistic approaches.

The study focuses on identifying regional and seasonal patterns, understanding the factors associated with severe impacts, and estimating the probability of different levels of damage and casualties.

The objective is to use statistical evidence and probabilistic reasoning to understand how weather-event characteristics influence the severity of their consequences.

## 🎯 2. Research Objectives

- Analyse the distribution and characteristics of severe weather events.
- Investigate regional and seasonal variations in human and economic impacts.
- Study the relationship between event types, fatalities, injuries, and property damage.
- Identify statistical associations between weather-event characteristics and impact severity.
- Apply Bayesian probability modelling to estimate impact probabilities.
- Construct Bayesian Networks to represent probabilistic dependencies among selected variables.

## 🔍 3. Research Problem

Weather events differ significantly in their consequences depending on their type, location, timing, and magnitude.

Understanding these relationships is important for identifying high-impact weather conditions and supporting better disaster preparedness and risk assessment.

This project addresses the problem through statistical hypothesis testing and Bayesian modelling rather than relying only on descriptive analysis.

## 📊 4. Dataset Description

**Dataset:** NOAA Storm Events Database

**Source:** National Oceanic and Atmospheric Administration (NOAA)

**Dataset period:** 2018–2025 (based on the dataset currently included in this repository).

**Official Dataset Source:**

https://www.ncei.noaa.gov/pub/data/swdi/stormevents/csvfiles/

The dataset contains information about recorded severe weather events, including:

| Feature | Description |
|---|---|
| EVENT_ID | Unique weather event identifier |
| STATE | State where the event occurred |
| EVENT_TYPE | Type of weather event |
| BEGIN_DATE_TIME | Event starting time |
| END_DATE_TIME | Event ending time |
| INJURIES_DIRECT | Direct injuries |
| DEATHS_DIRECT | Direct fatalities |
| INJURIES_INDIRECT | Indirect injuries |
| DEATHS_INDIRECT | Indirect fatalities |
| DAMAGE_PROPERTY | Estimated property damage |
| DAMAGE_CROPS | Estimated crop damage |
| MAGNITUDE | Event magnitude, where applicable |

### Derived Features

Additional variables can be created during preprocessing:

- Total Injuries
- Total Deaths
- Human Impact
- Seasonal Category
- Event Duration
- Economic Damage Categories
- Impact Severity Categories

## ⚙️ 5. Methodology

The project follows a systematic statistical modelling workflow.

### Step 1: Data Collection and Preprocessing

- Load NOAA storm event records.
- Inspect dataset dimensions and data types.
- Identify missing and inconsistent values.
- Convert date and time variables.
- Clean and transform economic damage values.
- Create derived features for statistical analysis.

### Step 2: Exploratory Data Analysis (EDA)

- Analyse event-type distributions.
- Examine regional and seasonal patterns.
- Study casualty distributions.
- Visualize property and crop damage.
- Identify unusual observations and extreme-impact events.

### Step 3: Missing Value Analysis

- Calculate missing-value percentages.
- Identify variables with substantial missingness.
- Examine missingness patterns across event categories.
- Apply appropriate preprocessing decisions.

### Step 4: Statistical Hypothesis Testing

**Chi-Square Test of Independence**

Used to investigate whether categorical variables, such as event type and impact category, are statistically associated.

**Cramér's V**

Used to measure the strength of association between categorical variables.

**Kruskal-Wallis Test**

Used to determine whether the distributions of impact measurements differ significantly across multiple independent event groups.

### Step 5: Bayesian Statistical Modelling

Bayesian probability modelling is used to estimate the probability of different impact categories based on observed event characteristics.

Bayesian reasoning updates prior beliefs using observed evidence to obtain posterior probabilities.

Bayes' theorem:

P(A|B) = [P(B|A) × P(A)] / P(B)

### Step 6: Bayesian Network Modelling

A Bayesian Network is used to represent probabilistic relationships between selected weather-event variables.

The network consists of:
- Nodes representing random variables.
- Directed edges representing conditional dependencies.
- Conditional Probability Distributions (CPDs).
- Probabilistic inference to estimate outcomes.

The model helps investigate how event characteristics relate to human and economic impact severity.

## 🛠️ 6. Technologies and Libraries

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Development environment |
| Pandas | Data manipulation |
| NumPy | Numerical computations |
| SciPy | Statistical hypothesis testing |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Statsmodels | Statistical analysis |
| pgmpy | Bayesian Network modelling |

## 📈 7. Expected Analysis and Outcomes

The project aims to:

- Identify weather-event categories associated with higher impact.
- Examine geographical differences in severe weather consequences.
- Understand seasonal variations in casualties and economic losses.
- Determine statistically significant associations between event and impact variables.
- Estimate probabilities of different impact levels using Bayesian approaches.
- Represent conditional dependencies through Bayesian Networks.

**Note:** Actual numerical findings, statistical significance values, and model evaluation results will be added after final validation of the implementation.

## 📁 8. Repository Structure

```text
NOAA-Storm-Impact-Analysis/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── data/
│   └── NOAA_Storm_Events_Dataset.csv
│
├── notebooks/
│   └── NOAA_Storm_Events_Statistical_Modelling.ipynb
│
├── results/
│   ├── figures/
│   └── tables/
│
├── reports/
│   └── Project_Report.pdf
│
└── requirements.txt
```

## 🚀 9. How to Run the Project

**Step 1:** Clone the repository.

```bash
git clone https://github.com/rdeepthi147/NOAA-Storm-Impact-Analysis.git
```

**Step 2:** Navigate to the project directory.

```bash
cd NOAA-Storm-Impact-Analysis
```

**Step 3:** Install the required libraries.

```bash
pip install -r requirements.txt
```

**Step 4:** Open the Jupyter Notebook or upload it to Google Colab.

**Step 5:** Configure the dataset path and execute the notebook cells sequentially.

## 🌍 10. Real-World Applications

The findings can contribute to:

- Disaster risk assessment.
- Emergency response planning.
- Weather-related impact analysis.
- Regional disaster preparedness.
- Human casualty risk assessment.
- Economic damage assessment.

## 📚 11. References

1. National Oceanic and Atmospheric Administration (NOAA), Storm Events Database.
   https://www.ncei.noaa.gov/products/storm-events-database

2. Scipy Statistical Documentation.
   https://docs.scipy.org/doc/scipy/

3. pgmpy Documentation.
   https://pgmpy.org/

4. Pandas Documentation.
   https://pandas.pydata.org/docs/

## 👩‍💻 12. Project Information

**Project Domain:** Statistical Modelling and Probabilistic Graphical Models

**Programme:** M.Tech – Computer Data Science

**Institution:** Amrita Vishwa Vidyapeetham

**Author:** Deepthi R

---

⭐ If you find this project interesting, feel free to explore the repository and its implementation.

