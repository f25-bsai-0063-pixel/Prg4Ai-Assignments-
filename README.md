# 🤖 Programming for AI — Assignment Portfolio

Welcome to my central hub for the **Programming for AI** course! This repository houses my algorithmic solutions, data engineering scripts, and AI-foundational programming tasks, all engineered using Python.

---

## ⚡ Quick Navigation

* 📂 **[Assignment 01](./Assignment%2001)** — Core Logic & Data Handling Pipelines
* 📂 **[Assignment 02](./Assignment%20no%202)** — Sales Data Exploratory Analysis (Sample Superstore)

---

## 🛠️ Tech Stack & Workspace

* **Language Engine:** Python 3.10+
* **Libraries:** pandas, matplotlib, seaborn, Jupyter (Assignment 2)
* **Development Environment:** Visual Studio Code (VS Code)
* **Dependency Isolation:** Managed locally via `.venv`

---

## 🎯 Portfolio Blueprint

### 📦 Assignment 1: Logic, Pipelines & Processing

This section covers foundational problem-solving tasks, automated file I/O operations, and structured text manipulation routines aligned with the specific assignment requirements.

#### 🧠 Algorithmic Solutions

* **`Question 1.py`** ── Calculates student results including total marks, percentages, and letter grades. It evaluates the highest-scoring student and writes the compiled academic records to a text file.

* **`Question 2.py`** ── Analyzes string inputs to count total words, characters, and vowels. It extracts the longest and shortest words, isolates unique words to sort them alphabetically, and exports these metrics.

* **`Question 3.py`** ── Processes product billing by calculating subtotals and applying a 10% discount if the total exceeds 10,000. It identifies the most expensive item in the cart and generates a formatted receipt.

* **`Question 4.py`** ── Functions as an interactive, continuous calculator supporting addition, subtraction, multiplication, division, and modulus operations.

* **`Question 5.py`** ── Implements a restaurant menu ordering system for items like burgers, pizza, fries, and drinks. It calculates the subtotal based on user-defined quantities and appends the order histories to a persistent log.

#### 📊 Data & Execution Assets

* 📄 **`results.txt`** ── Stores the processed student grades, calculated percentages, and the name of the top scorer.

* 📄 **`word_analysis.txt`** ── Contains the exported sentence metrics, vowel counts, and alphabetically sorted list of unique words.

* 📄 **`bill.txt`** ── Logs the individual product calculations, applied discounts, final checkout totals, and the highest-priced item.

* 📄 **`orders.txt`** ── Acts as a continuous ledger that appends newly selected menu items, their quantities, and the financial totals.

---

### 📦 Assignment 2: Sales Data Exploratory Analysis

An exploratory data analysis (EDA) of the **Sample Superstore** retail dataset (9,994 order records, 21 columns, 2014–2017). Acting as a junior data analyst, the goal is to find what drives sales and profit, where the business performs well, and where it loses money.

**Key question:** *What is driving sales and profit, where is the business performing well, and where is it losing money?*

#### 🧠 Analysis Workflow

* **Inspect & clean** ── Checked row/column counts, data types, missing values, duplicates, and date logic. Converted dates, treated Postal Code as text, trimmed spaces, and added `Year`, `Month`, `Year_Month`, `Profit_Margin_Pct`, and `Discount_Band` columns. Loss-making rows (18.7%) were kept because they are real losses.
* **Explore** ── Summary statistics, distributions, outliers, and comparisons by region, category, sub-category, customer segment, and time.
* **Insights, unexpected result & recommendations** ── Three evidence-based insights, one deep dive into an unexpected pattern, and two business recommendations.

#### 💡 Key Findings

1. **High sales ≠ high profit:** Furniture has about $742K in sales but only a 2.5% margin, and Tables lose about $17.7K. Technology (17.4%) and Office Supplies (17.0%) are far healthier.
2. **Discounts above 20% destroy profit:** Those rows make up 15.8% of sales but lose about $135K in total (correlation between discount and profit: -0.22).
3. **Sales are growing and seasonal:** Yearly sales rose from about $484K (2014) to about $733K (2017), with September, November, and December making up 42.9% of sales. The margin has stayed near 13% since 2015.
4. **Unexpected result:** The Central region has only a 7.9% margin because Texas and Illinois lose money through heavy discounting. Without them, Central's margin would be 31.1%.

#### ✅ Recommendations

1. Cap discounts at 20% and review Tables, Bookcases, and Machines first.
2. Audit pricing and discount approval in Texas and Illinois.

> ⚠️ Patterns shown are associations in observational data, not proof of cause.

#### 📊 Files in `Assignment no 2`

* 📓 **`Superstore_Analysis-v2.ipynb`** ── Full analysis notebook with all calculations and charts.
* 📄 **`Sample_Superstore.csv`** ── Original dataset.
* 📄 **`Superstore_Cleaned.csv`** ── Cleaned dataset with the added columns.
* 📝 **`Superstore_Business_Report-v2.docx`** ── Business report with insights, recommendations, limitations, and reflection.
* 🖼️ **`charts/`** ── All generated visualizations (distributions, region, category, sub-category, discounts, monthly trend, seasonality, segments, correlation, Central region states).

---

## 🚀 How to Run locally

### 1. Replicate the Workspace

Clone the repository to your local machine:

```bash
git clone https://github.com/f25-bsai-0063-pixel/Prg4Ai-Assignments.git
cd Prg4Ai-Assignments
```

### 2. Set Up the Environment

Initialize a clean virtual environment and activate it:

```bash
# Windows
python -m venv .venv
.venv\Scripts\activate

# macOS/Linux
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Run Assignment 2

Install the required libraries, create the `charts` folder, and open the notebook:

```bash
pip install pandas matplotlib seaborn jupyter
cd "Assignment no 2"
mkdir charts
jupyter notebook Superstore_Analysis-v2.ipynb
```

Run all cells from top to bottom. Charts are saved into `charts/` and the cleaned dataset is saved as `Superstore_Cleaned.csv`.

---

## 📝 Configuration Note

> 🔒 **Security Notice:** The `.venv/` directory is explicitly hidden from production commits via `.gitignore` to maintain an optimized, dependency-agnostic source tree.

---

**👨‍💻 Developed by [f25-bsai-0063-pixel](https://github.com/f25-bsai-0063-pixel)** — *Building the building blocks of intelligent systems.*
