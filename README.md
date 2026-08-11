# 📊 Anime Feature Extraction & Analysis

A beginner-friendly **Data Science / Pandas feature extraction project** that cleans and transforms anime ranking data into useful numerical features and answers analytical questions about anime ratings, episode counts, and running duration.

The project uses a Kaggle-style anime dataset containing ranking information and a Jupyter Notebook to perform feature extraction and analysis.

## 🎯 Project Objective

The main goal of this project is to practice **feature extraction from semi-structured text data** using Python and Pandas.

The notebook takes an anime title field containing information such as:

- Anime type
- Episode count
- Start/end dates
- Additional scraped text

and extracts useful structured features from it.

The resulting dataset contains:

| Feature | Description |
|---|---|
| `Rank` | Anime ranking |
| `Title` | Original scraped title/details field |
| `Score` | Anime score |
| `Episodes` | Number of episodes extracted from the title |
| `Time Stamp` | Anime start and end period |
| `Months` | Approximate running duration in months |

## 🧠 What This Project Demonstrates

- Reading CSV data with Pandas
- Working with DataFrames
- Extracting numerical information from strings
- String processing and parsing
- Date parsing with Python
- Calculating time differences
- Creating custom Pandas functions
- Adding derived features to a DataFrame
- Sorting and filtering DataFrames
- Finding maximum values
- Selecting top-N records with `nlargest()`

## 📁 Repository Structure

```text
Feature-Extraction/
│
├── 📓 FeatureExtractation.ipynb   # Main analysis notebook
├── 📄 anime.csv                   # Anime dataset
├── 📄 .gitignore                  # Git ignored files
└── 📄 README.md                   # Project documentation
```

The repository currently contains the notebook and dataset used for the analysis.

## 🛠️ Technologies Used

- 🐍 Python
- 🐼 Pandas
- 🔢 NumPy
- 📅 Python `datetime`
- 📆 `dateutil.relativedelta`
- 📓 Jupyter Notebook


## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/ravikishan45z/Feature-Extraction.git
cd Feature-Extraction
```

### 2. Install dependencies

```bash
pip install numpy pandas python-dateutil jupyter
```

### 3. Start Jupyter Notebook

```bash
jupyter notebook
```

### 4. Open the notebook

Open:

```text
FeatureExtractation.ipynb
```

Make sure `anime.csv` is in the same directory as the notebook.

These fields turn unstructured information embedded in the original title column into features that can be analyzed with Pandas. citeturn3view0

## 🔍 Key Learning Outcomes

This project is useful for learning how to move from:

```text
Raw / Semi-Structured Data
        ↓
String Extraction
        ↓
Feature Engineering
        ↓
Structured DataFrame
        ↓
Data Analysis
        ↓
Insights
```

It demonstrates an important Data Science workflow: **extracting meaningful features before performing analysis**.


## 📚 Concepts Covered

> **Feature Extraction** is the process of transforming raw data into structured variables that are useful for analysis or machine learning.

In this project, information embedded inside text is transformed into numerical and date-related features such as:

```text
Episodes
Months
Time Stamp
```

This makes the dataset easier to query, compare, visualize, and eventually use for machine-learning tasks.

## 👨‍💻 Author

**Ravi Kishan Gaur**

GitHub: [@ravikishan45z](https://github.com/ravikishan45z)

## ⭐ Acknowledgement

This project was created as a practical exercise for learning **Python, Pandas, feature extraction, feature engineering, and exploratory data analysis**.

If you find the project useful, consider giving the repository a ⭐.

---

### 🔗 Repository

https://github.com/ravikishan45z/Feature-Extraction
