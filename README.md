 #Nitin's 6-Month Personal Expense & Category Drill-Down Analysis

An end-to-end Microsoft Excel data analytics project evaluating six months (January–June) of personal household expenditures totaling *₹84,390* across seven spending categories and granular sub-items. Built using multi-sheet Pivot Tables, cross-tabulation matrices, dynamic charts, and conditional formatting data bars.

---

## Project Overview

The objective of this analysis is to track monthly spending stability, identify dominant expense categories, isolate seasonal spending spikes, and drill down into sub-category cost drivers to support personal budget optimization.

### Dataset Summary
* *Time Period:* 6 Months (January – June)
* *Total Expenditure:* ₹84,390
* *Expense Categories (7):* Grocery, Ticket and Bills, Entertainment, Shopping, Miscellaneous, Food, and Doctor and Medicine
* *Workbook Structure:* Sheet 1 (Raw Transaction Log), Member 1 (Monthly Trend), Member 2 (Category Share), Member 3 (6-Month Cross-Tab Matrix), and Member 4 (Sub-Category Drill-Down)

---

## Key Analytical Insights

### 1. Monthly Expense Trend (Member 1)
* *January:* ₹13,900
* *February:* ₹15,620 (Peak spending month)
* *March:* ₹13,140 (Lowest spending month)
* *April:* ₹14,800
* *May:* ₹13,370
* *June:* ₹13,560
* *Grand Total:* *₹84,390* (Average monthly spend: *₹14,065*)

### 2. Category-Wise Breakdown (Member 2 & Member 3)
| Category | Jan (₹) | Feb (₹) | Mar (₹) | Apr (₹) | May (₹) | Jun (₹) | 6-Month Total (₹) | Share (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| *Grocery* | 4,500 | 4,300 | 6,090 | 5,460 | 5,950 | 4,690 | *30,990* | *36.72%* |
| *Ticket and Bills* | 2,650 | 2,650 | 2,750 | 2,750 | 2,670 | 2,570 | *16,040* | *19.01%* |
| *Entertainment* | 250 | 7,500 | 500 | 1,250 | 1,500 | 1,000 | *12,000* | *14.22%* |
| *Shopping* | 2,000 | 0 | 1,700 | 0 | 1,500 | 3,500 | *8,700* | *10.31%* |
| *Miscellaneous* | 850 | 720 | 850 | 3,500 | 1,300 | 500 | *7,720* | *9.15%* |
| *Food* | 1,900 | 0 | 800 | 1,390 | 0 | 850 | *4,940* | *5.85%* |
| *Doctor and Medicine* | 1,750 | 450 | 450 | 450 | 450 | 450 | *4,000* | *4.74%* |
| *Grand Total* | *13,900* | *15,620* | *13,140* | *14,800* | *13,370* | *13,560* | *84,390* | *100.00%* |

### 3. Top-2 High-Expense Categories per Month (Member 3)
* *January:* Grocery (₹4,500) & Ticket and Bills (₹2,650)
* *February:* Entertainment (₹7,500) & Grocery (₹4,300)
* *March:* Grocery (₹6,090) & Ticket and Bills (₹2,750)
* *April:* Grocery (₹5,460) & Miscellaneous (₹3,500)
* *May:* Grocery (₹5,950) & Ticket and Bills (₹2,670)
* *June:* Grocery (₹4,690) & Shopping (₹3,500)

### 4. Sub-Category Drill-Down Analysis (Member 4)
Drilling down into June's top two categories (*₹8,190* combined) using hierarchical Pivot Tables and Conditional Formatting Data Bars revealed:
* *Grocery (₹4,690):* Vegetables (₹1,690), Foodgrains & Cereals (₹1,050), Fruit (₹650), Oil & Spices (₹550), Bread & Bakery (₹500), and Beverages (₹250).
* *Shopping (₹3,500):* Tshirt and Jeans (₹2,500) and Shoes (₹1,000).

---

## Excel Tools & Techniques Applied
* *Pivot Tables & Multi-Level Grouping:* Built dynamic row/column cross-tabulation matrices and hierarchical category-to-item drill-downs.
* *Data Visualization:* Created Month-Wise Line Trend Charts and Category-Wise Percentage Pie Charts.
* *Conditional Formatting:* Applied Gradient Data Bars on sub-category totals for instant visual comparison.
* *Data Hygiene & Aggregation:* Standardized category labels and validated monthly grand totals across worksheets.

---

## Recommendations
1. *Cap Discretionary Spikes:* Entertainment (₹7,500 spike in February) and Shopping (₹3,500 in June) create the sharpest monthly fluctuations; setting a fixed monthly discretionary cap can stabilize cash flow.
2. *Optimize Grocery Staples:* Vegetables and Foodgrains account for over 58% of monthly grocery spend—bulk purchasing staples can reduce recurring household costs.

---

## Author
*Garima Magarde*  
B.Tech in Computer Science & Engineering | Data Analytics Portfolio  
GitHub: [@garima250605](https://github.com/garima250605)
