# Student Performance Analysis

## 1. Project Overview

This project focuses on analysing student performance in three subjects: Mathematics, Reading and Writing.

The aim is to explore the dataset, perform data cleaning, calculate descriptive statistics and visualise student performance using Python libraries.

## 2. Dataset

The project uses the Students Performance Dataset, which contains information about 1,000 students.

The dataset includes the following attributes:

- Gender
- Race/Ethnicity
- Parental Level of Education
- Lunch
- Test Preparation Course
- Math Score
- Reading Score
- Writing Score

## 3. Technologies and Libraries Used

The following Python libraries are used:

- **NumPy:** For numerical operations and calculations.
- **Pandas:** For loading, exploring and manipulating the dataset.
- **Matplotlib:** For creating graphs and visualisations.
- **Seaborn:** For creating statistical visualisations and correlation heatmaps.

## 4. Project Workflow

The project consists of the following steps:

1. Importing the required Python libraries.
2. Loading the CSV dataset using Pandas.
3. Exploring the dataset using `head()`, `info()` and `describe()`.
4. Checking for missing values and duplicate records.
5. Performing data cleaning.
6. Calculating descriptive statistics such as mean, median and standard deviation.
7. Creating visualisations to understand student performance.
8. Creating a correlation matrix and heatmap.
9. Writing observations based on the analysis.

## 5. Visualisations

The following visualisations are included:

- Histogram: Distribution of scores in all three subjects.
- Bar Chart: Comparison of student scores across subjects.
- Pie Chart: Gender distribution of students.
- Line Plot: Compares Mathematics, Reading and Writing scores across all students, showing variations in their performance and similarities in subject-wise score patterns.
- Correlation Heatmap: Relationship between numerical variables.

## 6. Key Findings

- Reading has the highest average score among the three subjects.
- Mathematics has the lowest average score.
- Reading and Writing have the strongest positive correlation.
- Students who completed the test preparation course have higher average scores in all three subjects.
- Female and male students show differences in average performance across subjects.

## 7. How to Run the Project

1. Open Google Colab.
2. Upload the project notebook (`.ipynb`).
3. Upload the `StudentsPerformance.csv` dataset.
4. Run the notebook cells sequentially.
5. View the generated graphs and analysis.

## 8. Conclusion

This project shows how Python libraries such as NumPy, Pandas, Matplotlib and Seaborn can be used for data analysis and visualisation. It helps identify patterns, compare academic performance and understand relationships between different subjects.
