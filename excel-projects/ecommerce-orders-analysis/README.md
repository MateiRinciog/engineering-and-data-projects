# Ecommerce Orders Analysis - Excel

## Overview

This Excel project focuses on cleaning, standardizing, and analyzing an e-commerce orders dataset.

The workbook starts from a raw orders table and transforms it into a cleaner and more structured dataset suitable for analysis. The project also documents the data quality issues found and the cleaning steps applied.

## Project Objective

The main objective of this project was to practice practical data cleaning and preparation in Microsoft Excel.

The project focuses on:

- identifying data quality problems;
- cleaning and standardizing order data;
- correcting inconsistent values;
- handling missing or incorrect information;
- documenting all cleaning steps;
- preparing the dataset for further analysis.

## Workbook Structure

The workbook contains the following sheets:

- `Comenzi_clean` - cleaned and standardized orders dataset
- `Analiza` - analysis based on the cleaned data
- `Change_log` - documentation of the cleaning steps applied
- `Probleme_identificate` - list of data quality issues identified in the original dataset

## Data Cleaning Process

The cleaning process included several operations, such as:

- trimming extra spaces from text fields;
- standardizing text values;
- correcting city names and diacritics;
- converting text dates into valid Excel dates;
- checking and removing duplicate rows;
- identifying missing values;
- filling missing unit prices using average or median values;
- checking missing quantities;
- identifying outliers in quantity and price columns;
- correcting inconsistent product categories;
- documenting each transformation in a change log.

## Data Quality Issues Identified

The original dataset contained multiple data quality issues, including:

- inconsistent customer names;
- cities written in different formats;
- extra spaces at the beginning or end of text values;
- missing payment methods;
- duplicate records;
- missing unit prices;
- missing quantities;
- incorrect product categories;
- outlier values in quantity and price columns;
- dates stored as text instead of real Excel dates.

## Analysis Performed

After cleaning the dataset, the workbook was used to perform basic analysis on the e-commerce orders data.

The analysis includes:

- checking cleaned order records;
- summarizing order information;
- preparing the dataset for future reporting;
- validating the impact of the cleaning process;
- documenting problems and corrections clearly.

## Excel Features Used

- Data cleaning
- Find and Replace
- Remove Duplicates
- Sorting and filtering
- Date conversion
- Text standardization
- Average and median calculations
- Missing value checks
- Outlier identification
- Change log documentation

## Preview

### Cleaned Orders Table

![Cleaned Orders Table](screenshots/cleaned-orders-table.png)

### Change Log

![Change Log](screenshots/change-log.png)

### Data Quality Issues

![Data Quality Issues](screenshots/data-quality-issues.png)

## Files

- `ecommerce-orders-analysis.xlsx` - Excel workbook
- `screenshots/` - preview images from the workbook

## Notes

This project was created as part of my Excel and data analysis learning portfolio. It demonstrates practical data cleaning, data quality control, and documentation of transformation steps in Microsoft Excel.
