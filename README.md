# 🏅 Nobel Prize Laureates: Exploratory Data Analysis (1901–2023)

![Nobel Prize](Nobel_Prize.png)

An exploratory data analysis of more than 120 years of Nobel Prize history. The project uses **Python, pandas and seaborn** to look at who wins the prize, where laureates come from, and how gender and national representation have changed from decade to decade.

---

## 📌 Project Overview

The Nobel Prize has been one of the world's most prestigious international awards since 1901. It is given in **Physics, Chemistry, Physiology or Medicine, Literature, Peace and Economic Sciences**. The Nobel Foundation publishes a record of every laureate through its public API.

This project takes that raw record and turns it into clear, data-driven answers to specific questions about diversity, geography and repeat winners. It follows a typical analytics workflow: loading the data, profiling it, engineering features, aggregating and visualizing.

## ❓ Business Questions Answered

| # | Question | Answer |
|---|----------|--------|
| 1 | What is the most commonly awarded gender? | **Male**: 905 laureates vs. 65 women |
| 2 | What is the most common birth country of laureates? | **United States of America**: 291 laureates |
| 3 | Which decade had the highest share of US-born winners? | **2000s** |
| 4 | Which decade and category had the highest share of female laureates? | **Literature, 2020s** |
| 5 | Who was the first woman to win a Nobel Prize, and in which category? | **Marie Curie (née Skłodowska)**, Physics (1903) |
| 6 | Who has won more than one Nobel Prize? | Marie Curie, Linus Pauling, John Bardeen, Frederick Sanger, the International Committee of the Red Cross, and UNHCR |

## 🔍 Key Insights

- **Gender imbalance:** Women make up only about 7% of individual laureates. Representation is rising, though: more than half of all female laureates (35 of 65) received their prizes from 2000 onwards. Peace (19) and Literature (17) are the categories with the most women.
- **US dominance:** The USA leads by a wide margin, followed by the United Kingdom, Germany, France and Sweden. The share of US-born winners peaked in the 2000s.
- **Repeat laureates are rare:** Only 6 individuals or organizations appear more than once in the dataset. Marie Curie is the only person to win in two different sciences (Physics and Chemistry).
- **Organizations as laureates:** 34 prizes went to organizations, all of them in the Peace category.

## 🗂️ Dataset

**Source:** Nobel Prize API (Nobel Foundation)
**File:** `nobel.csv`: 1,000 records × 18 columns, covering 1901–2023

| Column group | Fields |
|--------------|--------|
| Prize | `year`, `category`, `prize`, `motivation`, `prize_share` |
| Laureate | `laureate_id`, `laureate_type`, `full_name`, `sex` |
| Birth | `birth_date`, `birth_city`, `birth_country` |
| Affiliation | `organization_name`, `organization_city`, `organization_country` |
| Death | `death_date`, `death_city`, `death_country` |

Records by category: Medicine 227 · Physics 225 · Chemistry 194 · Peace 141 · Literature 120 · Economics 93

## 🛠️ Methodology

1. **Data loading and profiling:** checked the dataset's shape, data types and missing values with `pandas` (for example, `sex` and `birth_country` are blank for organizations).
2. **Feature engineering:** created a `decade` column, plus boolean flags such as `us_born` and `is_female` for ratio analysis.
3. **Aggregation:** used `groupby` and named aggregations to calculate winner counts and proportions by decade and by decade × category.
4. **Visualization:** built count plots, a time-series line chart and a multi-panel `FacetGrid` with `seaborn` and `matplotlib`.
5. **Answer extraction:** used `idxmax`, `value_counts` and sorting to produce exact, reproducible answers to each question.

## 🧰 Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## 📁 Repository Structure

```
nobel-prize/
├── nobel_prize.ipynb         # Full analysis notebook (code, charts, answers)
├── nobel.csv                 # Nobel laureates dataset (1901–2023)
├── Nobel Prize Winners.pdf   # Exported report of the analysis
├── Nobel_Prize.png           # Project header image
└── README.md
```

## ▶️ How to Run

```bash
git clone https://github.com/konporeba/nobel-prize.git
cd nobel-prize
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook nobel_prize.ipynb
```

To view the results without running any code, open **`Nobel Prize Winners.pdf`**.

## 💡 Skills Demonstrated

- Exploratory data analysis (EDA) and data quality assessment
- Feature engineering for time-based and ratio analysis
- Multi-level aggregation with pandas `groupby`
- Data visualization and storytelling with seaborn and matplotlib
- Turning open-ended questions into precise, reproducible answers

## 👤 Author

**Konrad Poręba**: Factory Digitalization & Automation Leader · BI & Data Analytics
🔗 [GitHub](https://github.com/konporeba)
