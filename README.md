# Car Pricing Trends w/ Power Bi

![alt text](/images/Car%20Pricing%20Trends.png)
*Car Pricing Trends*
## Introduction
This Power BI dashboard provides an insightful overview of the car market using the Car Price Prediction Dataset from Kaggle.
The report analyzes pricing patterns, mileage trends, vehicle conditions, and brand performance **over 23 years.**

The goal of this project is to *transform raw automotive data into clear, actionable insights using effective data cleaning, modeling, and visualization.*

## 📁 Dataset Source
Kaggle:
🔗 https://www.kaggle.com/datasets/rehan497/car-price-prediction-dataset

The dataset includes information on:
- Car brand & Model
- Condition (New, Used, Like New)
- Price & Mileage
- Fuel type & Transmission
- Engine size & Manufacturing Year

## 🛠️ Data Preparation

The dataset was cleaned and transformed in Power Query:

### Cleaning Steps
- Removed duplicate records
- Standardized price and mileage columns
- Fixed inconsistent casing in brand names
- Removed null or incomplete entries
- Converted text fields to proper data types
- Extracted year *for better slicer filtering*

### Data Modelling
- Fact table created for car listings
- Dimensions built for Brand, Year, and Condition
- Measures created using DAX:
Average Price, Median Price, Average Mileage, Total Listings, *Price by Condition*, and, Price by Body Type.

## Dashboard Features

![First Draft](/images/First%20draft.png)
*First Draft*


**1. Key Metrics**

Average Price, Median Price, Average Mileage, Total Car Listings, Condition Count.

These KPIs give a quick snapshot of the overall car market.

**2. Pricing By Condition**

A clean stacked bar chart comparing:
New
Used
Like New
across brands such as *Toyota, BMW, Audi, Honda, Tesla, Mercedes, etc.*

**3. Brand Mileage & Price Comparison**

A dual-metric bar chart to compare mileage vs. price at a brand level.

**4. Mileage Distribution**

Shows how median mileage varies by manufacturer.

**5. Slicers for Interactivity**

- Brand
- Year
- Condition
- Pricing Statistics

Users can explore vehicle pricing trends across time and categories.

![*readme file creation*](/images/creating%20the%20readme.png)
*Creating the README file*


## 💡 Skills Demonstrated

- Power Query data cleaning
- Data modeling & DAX
- Dashboard UI/UX design
- Visual storytelling
- KPI creation
- Theming and layout structure
- Business insights communication

![Final Draft](/images/Car%20Pricing%20Trends.png)
*Final Dashboard Outcome*


### 📬 Contact
If you'd like to collaborate or have questions:

**Iyanu Adebara**

🔗 LinkedIn: https://www.linkedin.com/in/iyanu-adebara-5a62a0103