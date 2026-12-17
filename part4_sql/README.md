# CryptoWatch – Part 4: SQL Analysis

## Project Overview

This project uses SQLite and SQL to analyse
cryptocurrency prices and social media sentiment.

## Tools Used

- Python
- SQLite
- SQL
- Pandas
- Google Colab

## Database Tables

| Table | Rows |
|---|---:|
| coins | 8 |
| prices_daily | 4,300 |
| daily_sentiment | 4,245 |
| posts_scored | 28,094 |

## SQL Techniques

- SELECT and WHERE
- GROUP BY and aggregate functions
- INNER JOIN and LEFT JOIN
- Common Table Expressions
- Window functions
- Sentiment quintile analysis

More than 20 SQL queries were executed.

## Validation

SQL and Pandas quintile results were compared.

All four validation checks passed:
- Observation counts
- Average sentiment
- Average next-day returns
- Positive return percentage

## Files

- cryptowatch.db: SQLite database
- management_summary.md: Management findings
- CryptoWatch_Part4.ipynb: Complete SQL analysis

## Limitations

The dataset is synthetic and results should not
be interpreted as real cryptocurrency predictions.

## Notebook Execution

The Part 4 notebook runs using SQLite and Python.

All four input CSV files are included in the data folder.

The project demonstrates:
- Basic SQL queries
- Aggregate functions
- INNER JOIN and LEFT JOIN
- Common Table Expressions
- Window functions
- Sentiment quintile analysis
- SQL and Pandas cross-validation

All four SQL and Pandas validation checks passed.
