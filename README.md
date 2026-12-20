# Netflix Content Analytics: Exploring Trends Using Python and Google Sheets

## Project Overview

This project explores Netflix's movie and TV show catalogue through **Exploratory Data Analysis (EDA)** using Python and Google Sheets.

The objective is to understand content distribution, release-year trends, popular catalogue categories, and the representation of Indian content in the dataset.

## Tools & Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Sheets

## Dataset

**Source:** [Netflix Movies and TV Shows Dataset – Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows)

The dataset contains 8,807 records and 12 original columns describing Netflix titles, including their type, title, director, cast, country, release year, rating, duration and categories.

## Data Cleaning and Preparation

The following preprocessing steps were performed:

- Created a separate cleaned DataFrame.
- Handled missing values in director, cast and country columns using "Unknown".
- Removed duplicate records.
- Converted the date_added column into a datetime format.
- Extracted year_added and month_added for further analysis.
- Inspected remaining missing values.

## Exploratory Data Analysis

The project explores:

1. **Content Type Distribution:** Comparison of movies and TV shows.
2. **Release-Year Trends:** Analysis of movie and TV show release-year distributions.
3. **Content Categories:** Identification of the most frequently listed categories.
4. **Indian Content Analysis:** Exploration of titles associated with India and their category distribution.

## Key Findings

- The dataset contains 8,807 titles: 6,131 movies and 2,676 TV shows.
- 1,046 titles are associated with India in the country field.
- Indian-associated content includes 963 movies and 84 TV shows.
- International Movies and Dramas are among the most frequently listed categories for Indian-associated titles.

## Google Sheets Dashboard

The analysis was further organised into a Google Sheets dashboard using pivot tables and charts.

**[View the Netflix Content Analytics Dashboard](https://docs.google.com/spreadsheets/d/1edJ4HtzvMjbt3brbcdSwK7nyBgIP9rhryvT725OQnSk/edit?usp=sharing)**

## Limitations

- The dataset represents a historical catalogue snapshot and should not be interpreted as Netflix's current catalogue.
- The analysis focuses on catalogue metadata, not viewership, popularity, revenue or subscriber behaviour.
- A title may belong to multiple categories.
- Indian-associated titles are identified using the country field, which can include international co-productions.

## Conclusion

This project provided practical experience in data cleaning, exploratory data analysis, data visualisation and communicating findings through a spreadsheet dashboard.

It demonstrates the use of Python and Google Sheets to explore a real-world dataset and derive descriptive insights.

---

**Author:** Delwin Binu Luke

**Project Type:** Beginner Data Analytics / Exploratory Data Analysis
