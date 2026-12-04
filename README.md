# E-Commerce-Sales-Performance-Profitability-Dashboard-Using-PowerBI
An interactive Power BI report that analyzes e-commerce order data. It uses a star-schema data model, custom **DAX measures**, and a set of visuals covering sales, profit, targets and regional performance across India.
## 📌 Overview

The report helps answer questions such as:

- How are sales and profit trending over time (YTD, by month)?
- Which categories and sub-categories drive the most revenue and profit?
- Which states and cities perform best?
- Are we meeting the monthly sales targets by category?

## 🗂️ Report Pages

| Page | Purpose |
|------|---------|
| **Measures** | KPI cards that showcase the core DAX measures: `Order Count`, `YTD Sales`, `Average Profit in Delhi` |
| **Visuals** | A gallery of the chart types used: treemap, funnel, scatter, map, donut, line, combo and pivot table |
| **Dashboard** | The final interactive dashboard with slicers (State, Category), KPI cards, trends and a navigation button |

## 🧱 Data Model

| Table | Description |
|-------|-------------|
| `List of Orders` | Order-level data (order ID, date, city, state) |
| `Order Details` | Line items (amount, profit, quantity, category, sub-category) |
| `Sales target` | Monthly sales targets by category |
| `Calendar` | Date dimension with a date hierarchy for time intelligence |

## 🧮 DAX Measures

| Measure | Description |
|---------|-------------|
| `Total Sales` | Sum of order amounts |
| `Order Count` | Number of orders |
| `YTD Sales` | Year-to-date sales (time intelligence) |
| `Profit Margin` | Profit ÷ Sales |
| `Average Profit in Delhi` | Average profit filtered to the city of Delhi |
| `Minimum Target` | Lowest sales target per category |

Example patterns (adjust to your model):

```DAX
Total Sales = SUM ( 'Order Details'[Amount] )

Order Count = DISTINCTCOUNT ( 'List of Orders'[Order ID] )

YTD Sales = TOTALYTD ( [Total Sales], 'Calendar'[Date] )

Profit Margin = DIVIDE ( SUM ( 'Order Details'[Profit] ), [Total Sales] )

Average Profit in Delhi =
CALCULATE (
    AVERAGE ( 'Order Details'[Profit] ),
    'List of Orders'[City] = "Delhi"
)
```

## 📊 Visualizations Used

- **KPI Cards:** total sales, target, order count, YTD sales
- **Line chart:** sales trend over time (date hierarchy)
- **Combo chart (line + clustered column):** actual sales vs. target by category
- **Treemaps:** sales by sub-category, minimum target by category
- **Donut chart:** profit margin by sub-category
- **Funnel chart:** order count by state
- **Scatter chart:** profit vs. quantity by sub-category
- **Map:** sales by city
- **Pivot table (matrix):** amount, profit and target by city
- **Slicers:** State and Category filters

## 🚀 Getting Started

1. Clone or download this repository.
2. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
3. Open `Powerbi_Dax_And_Data_Visualizations.pbix`.
4. Explore the three pages and use the slicers to filter the data.

## 🛠️ Tools & Skills Demonstrated

- Power BI Desktop
- DAX (measures, time intelligence, `CALCULATE`, filter context)
- Data modeling (star schema, relationships, date table)
- Data visualization & dashboard design
- Interactive filtering with slicers and navigation buttons

## 📁 Repository Structure

```
├── Powerbi_Dax_And_Data_Visualizations.pbix
├── README.md
└── screenshots/ 
```                     
Dashboard 

<img width="940" height="528" alt="image" src="https://github.com/user-attachments/assets/674029d8-b7da-489e-8117-8ea0c174282e" />
 
Author
V. Dhanapriya 
Aspiring Data analyst 

Linkedin : www.linkedin.com/in/dhanapriya-v-2b31b0226
Github :  https://github.com/Dhanapriya6?tab=repositories
