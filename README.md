

# Cafe Sales Analysis | Excel

## Project Overview
This project analyzes cafe sales data using Microsoft Excel. The goal is to explore sales patterns, identify popular coffee products, understand customer payment preferences, and present the findings through an interactive dashboard.

## Business Problem
A cafe needs to understand its sales performance and customer purchasing patterns to support better operational and business decisions.

This analysis focuses on questions such as:
- Which coffee products are the most and least popular?
- Which months have the highest sales activity?
- What are the busiest days and time shifts?
- Which payment method is used most frequently?

## Project Objectives
- Analyze cafe transaction records.
- Identify the most and least frequently recorded coffee products.
- Explore transaction patterns by month, day, and time shift.
- Compare cash and card payment methods.
- Build an Excel dashboard to communicate the findings.

## Dataset
The dataset contains 1,313 records and originally includes the following columns:

| Column | Description |
|---|---|
| Date | Transaction date |
| Time | Transaction time |
| Cash Type | Payment method |
| Card Num | Card identifier field |
| Money | Transaction amount |
| Coffee Name | Coffee product name |

The `Card Num` column was excluded from the analysis because it was not needed for the business questions.

The analysis covers the months from March to August, as shown in the workbook.

## Tools & Techniques
- Microsoft Excel
- Pivot Tables
- Excel Data Model
- DAX Measures:
  - `COUNTROWS()`
  - `DISTINCTCOUNT()`
  - `SUM()`
- Excel Charts and Dashboard

## Analysis & Key Findings

### 1. Transaction Records
- Total records analyzed: 1,313

### 2. Total Sales
- Total recorded sales amount: 42,627.58
- The currency is not specified in the available dataset.

### 3. Coffee Product Popularity

| Coffee Product | Records |
|---|---:|
| Americano With Milk | 319 |
| Latte | 282 |
| Cappuccino | 222 |
| Americano | 185 |
| Cortado | 123 |
| Hot Chocolate | 79 |
| Espresso | 59 |
| Cocoa | 44 |

- Americano With Milk was the most frequently recorded product.
- Cocoa was the least frequently recorded product.

### 4. Records by Month

| Month | Records |
|---|---:|
| March | 206 |
| April | 196 |
| May | 267 |
| June | 227 |
| July | 237 |
| August | 180 |

- May had the highest number of records.
- August had the lowest number of records in the analyzed period.

### 5. Records by Day
- Tuesday: 206
- Thursday: 200
- Saturday: 189
- Wednesday: 188
- Friday: 181
- Monday: 177
- Sunday: 172

Tuesday had the highest number of records, while Sunday had the lowest.

### 6. Records by Time Shift
- Morning: 510
- Afternoon: 420
- Evening: 383

Morning had the highest transaction activity.

### 7. Payment Methods
- Card: 93.2%
- Cash: 6.8%

Card payments represented the majority of recorded transactions.

## Dashboard
The Excel dashboard presents the main findings through charts and visual summaries, making the results easier to understand.

Dashboard screenshot:
![Cafe Sales Dashboard](Screenshots/Dashboard.png)

Analysis screenshot:

![Sales Analysis](Screenshots/Analysis.png)

## Business Recommendations
Based on the observed patterns:
- Review the performance of less frequently recorded products before planning promotions.
- Consider product demand patterns when planning inventory.
- Review staffing schedules in relation to the higher activity observed during the morning shift.
- Consider the strong preference for card payments when evaluating payment options.

These are initial observations, not final decisions. Further information such as product costs, profit margins, inventory levels, and staffing costs would be needed before making operational decisions.

## Project Limitations
- The dataset does not provide a separate order ID, so the analysis uses transaction records rather than verified unique orders.
- The dataset does not include product quantities or costs.
- The currency of the `Money` column is not specified.
- The available analysis covers March through August only.
- The results describe the available dataset and should not automatically be generalized to other periods.

## What I Learned
Through this project, I practiced:
- Organizing and analyzing sales data in Excel.
- Using Pivot Tables to summarize data.
- Working with the Excel Data Model.
- Creating basic DAX measures.
- Building charts and a dashboard.
- Translating data observations into business questions and recommendations.

## Repository Structure
- `Excel/`: Excel analysis workbook.
- `Screenshots/`: Project dashboard screenshots.
- `Dataset/`: index file .
---
**Project Category:** Data Analysis  
**Tools:** Microsoft Excel, Pivot Tables, Data Model, DAX
