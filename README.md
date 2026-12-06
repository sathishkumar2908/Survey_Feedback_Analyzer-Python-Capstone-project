# Survey Feedback Analyzer | Python Project

## Project Overview

The **Survey Feedback Analyzer** is a Python-based project designed to collect, clean, organize, and analyze customer survey feedback to generate meaningful insights about customer satisfaction and user experiences.

The project uses Python data structures and programming concepts to process written feedback, calculate average ratings, identify frequently used words, and extract useful information from customer comments.

## Problem Statement

Analyzing customer feedback is an important process for understanding user opinions, improving services, and identifying areas that need attention.

Manually reviewing written feedback can be time-consuming. This project aims to develop a simple Python-based tool that automates basic feedback processing and analysis using lists, dictionaries, loops, conditional statements, string operations, and user-defined functions.

## Objectives

- Collect and store customer feedback and ratings.
- Allow users to add new feedback entries.
- Clean text by removing punctuation and unnecessary spaces.
- Convert feedback into lowercase for consistent analysis.
- Count feedback entries containing specific words such as "good", "poor", and "excellent".
- Calculate the average customer rating.
- Identify the feedback with the longest comment.
- Extract unique words from all feedback entries.
- Sort feedback based on ratings from highest to lowest.

## Tools & Technologies

- **Programming Language:** Python
- **Platform:** Google Colab / Jupyter Notebook / VS Code
- **Concepts:** Lists, Dictionaries, Sets, Loops, Conditional Statements, Functions, String Manipulation
- **Python Functions and Methods:** `append()`, `replace()`, `split()`, `join()`, `lower()`, `sum()`, `len()`, `zip()`, `sorted()`

## Dataset Description

The project uses a predefined survey feedback dataset containing 10 customer feedback entries.

The dataset includes the following fields:

| Column | Description |
|---|---|
| S_No | Unique serial number |
| Name | Customer name |
| Feedback | Written customer feedback |
| Rating | Customer rating from 1 to 5 |

Users can also enter additional feedback, including customer name, written comments, and ratings.

## Project Methodology

### 1. Preloaded Feedback Data
Created a dictionary of lists containing 10 predefined customer feedback entries.

### 2. Add More Feedback
Collected additional customer information through user input and appended the new entries to the dictionary.

### 3. Text Cleaning
- Removed punctuation such as periods, commas, exclamation marks, and question marks.
- Removed unnecessary spaces.
- Converted all feedback into lowercase.

### 4. Word Count Analysis
Created a user-defined function called `count_word_in_feedbacks()` to count how many feedback entries contain specific words.

Analyzed the following words:
- Good
- Poor
- Excellent

### 5. Final Summary & Insights
- Displayed the cleaned feedback dataset.
- Calculated the average customer rating.
- Identified the longest feedback comment based on word count.
- Extracted unique words across all feedback entries.
- Optionally sorted feedback based on ratings in descending order.

## Key Features

- Customer feedback collection.
- Automated text cleaning.
- Keyword-based feedback analysis.
- Average rating calculation.
- Longest feedback identification.
- Unique word extraction.
- Feedback sorting by rating.

## Key Insights

The project helps identify positive and negative feedback patterns through keyword analysis.

It also provides an overview of customer satisfaction through average ratings and helps identify detailed customer comments that may require attention.

## Conclusion

The Survey Feedback Analyzer demonstrates how Python programming can be applied to basic text processing and survey data analysis.

Through this project, I gained practical experience in working with Python data structures, loops, conditional statements, string manipulation, and user-defined functions.

This project also helped me understand how raw customer feedback can be cleaned, organized, and transformed into meaningful information for improving service quality and customer satisfaction.

## Author

**Sathish Kumar**

**Project:** Survey Feedback Analyzer  
**Domain:** Aspiring Data Analyst skilled in Python, SQL, Excel, and Power BI.
