# traffic-accident-data-mining
A comprehensive data mining project analyzing traffic accident data using Python, statistical analysis, visualization, and machine learning techniques.
# Traffic Accident Data Mining & Analysis

A data mining and exploratory data analysis project focused on understanding patterns in traffic accident data using Python, data preprocessing, visualization, and statistical analysis.

This project analyzes road traffic accident records to identify important patterns related to driver information, accident location, road conditions, vehicle characteristics, light conditions, weather conditions, and accident causes.

---

## Overview

Traffic accidents are influenced by many factors such as driver age, driving experience, road surface condition, junction type, vehicle type, light condition, weather, and accident location.

The goal of this project is to clean, transform, analyze, and visualize accident data in order to extract useful insights from the dataset.

The project includes:

* Data loading and initial exploration
* Missing value handling
* Feature renaming and normalization
* Categorical data preprocessing
* Age and driving experience transformation
* One-hot encoding for categorical variables
* Accident cause analysis
* Accident density visualization
* Driver and road-condition analysis
* Exploratory visualizations using Seaborn, Matplotlib, and Plotly

---

## Dataset

The project uses a Road Traffic Accident dataset stored as:

```text
RTA Dataset.csv
```

The dataset contains accident-related information such as:

* Time and day of accident
* Driver gender and age group
* Driving experience
* Vehicle type and ownership
* Accident area
* Junction type
* Road alignment
* Road surface type
* Light conditions
* Weather conditions
* Type of collision
* Cause of accident
* Accident severity

> Note: The dataset file is not included in this repository if it is large or not publicly redistributable.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Plotly
* Scikit-learn

---

## Main Steps

### 1. Data Exploration

Initial exploration was performed using:

* `df.info()`
* `df.describe()`
* Unique value analysis
* Pairplot visualization

This helped understand the structure, missing values, and distribution of the dataset.

---

### 2. Data Cleaning

Several preprocessing steps were applied:

* Renaming columns for cleaner access
* Converting selected text fields to lowercase
* Handling missing values
* Dropping rows with missing values in important columns
* Converting time values to datetime format
* Replacing invalid or unclear values

---

### 3. Feature Transformation

Some categorical and range-based values were converted into numerical features.

Examples:

* Driver age ranges were converted into approximate numerical ages
* Driving experience ranges were converted into numerical experience values
* Gender values were encoded numerically
* Selected categorical features were transformed using One-Hot Encoding

---

### 4. Data Visualization

The project includes multiple visual analyses, such as:

* Accident cause distribution
* Accident density by area
* Driver age and gender analysis
* Relationship between driving experience and road surface type
* Accident-related categorical feature analysis

Visualizations were created using:

* Seaborn
* Matplotlib
* Plotly Express

---

## Sample Visualizations

Recommended screenshots for this repository:

```text
screenshots/
├── accident_cause_distribution.png
├── accident_density_treemap.png
├── gender_age_analysis.png
└── road_surface_experience_analysis.png
```

---

## Project Structure

```text
traffic-accident-data-mining/
├── README.md
├── requirements.txt
├── notebooks/
│   └── traffic_accident_analysis.ipynb
├── screenshots/
│   ├── accident_cause_distribution.png
│   ├── accident_density_treemap.png
│   ├── gender_age_analysis.png
│   └── road_surface_experience_analysis.png
└── .gitignore
```

---

## Installation

Install the required dependencies:

```bash
pip install -r requirements.txt
```

---

## Requirements

```text
numpy
pandas
matplotlib
seaborn
plotly
scikit-learn
jupyter
```

---

## What I Learned

Through this project, I practiced:

* Real-world data cleaning
* Handling categorical and missing data
* Exploratory Data Analysis
* Data visualization
* Feature preprocessing
* Preparing data for machine learning workflows
* Working with accident-related structured datasets

---

## Future Improvements

Possible next steps for this project:

* Add classification models for accident severity prediction
* Compare multiple machine learning algorithms
* Add feature importance analysis
* Improve preprocessing pipeline
* Add model evaluation metrics
* Build a dashboard for accident analysis
* Deploy the analysis as an interactive web application

---

## Author

**Mohammad Rasoulian**

AI Developer focused on Python, Data Mining, Machine Learning, Deep Learning, and data-driven applications.
