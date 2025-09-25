# 📊 Sales & Profit Performance Dashboard (Tableau Project)

## 📌 Objective
This project focuses on designing an *interactive Tableau dashboard* to help business stakeholders track and analyze *Sales, Profit, and Growth KPIs*.  
The goal is to enable *data-driven decision-making* by providing visibility into revenue trends, product line performance, and geographical distribution of sales.

---

## 🛠 Tools & Deliverables
- *Tools Used:* Tableau, PowerPoint, CSV Dataset (Kaggle)
- *Deliverables:*
  - Tableau Dashboard (.twbx)
  - PowerPoint Summary Presentation (.pptx)
  - Dataset (CSV file)
  - Screenshots of Dashboard & Key Sheets

---

## 📊 Dashboard Overview
The dashboard consolidates *key business metrics* into a single view with *interactive filters and parameters*.  
It allows stakeholders to drill down into *time periods, product categories, and geographies*, while also testing profit margin assumptions.

### 🔹 Visualizations Included:
1. *KPI Cards*
   - Total Sales → SUM([Sales])
   - Estimated Profit → SUM([Estimated Profit (Row)])
   - Profit Margin % → (SUM([Estimated Profit (Row)]) / SUM([Sales]))
   - Orders → COUNTD([OrderNumber])
   - Average Order Value (AOV) → SUM([Sales]) / COUNTD([OrderNumber])

2. *Sales Over Time (Time Series)*
   - Order Date (Month) vs SUM([Sales])
   - Dual-axis with SUM([Estimated Profit (Row)]) (Line + Area)
   - Trend line + Forecast for predictive insights

3. *Sales by Product Line (Bar Chart)*
   - Horizontal bars: Product Line vs SUM([Sales])
   - Colored by Profit Margin % (gradient scale)

4. *Geographical Sales Map*
   - Country/City-level breakdown
   - Bubble size = SUM([Sales])
   - Bubble color = Profit Margin % / Estimated Profit

---

## 🎛 Dashboard Interactivity
- *Filters / Slicers*: Order Year, Product Line, Country, Deal Size, Status  
- *Parameter Controls*:
  - Cost % of MSRP → Adjust profit assumptions
  - Top N Products → Show top-selling products  
- *Actions*:
  - *Use as Filter* → Drill down into details
  - *Highlight on Hover* → Emphasize related values
  - *Cross-filtering* → Linked visualizations

---

## 🖼 Screenshots
- Dashboard Overview → ![alt text](<Screenshot 2025-09-25 163303.png>)
- Sales Over Time → ![Sales Over Time](<Screenshot 2025-09-25 163320.png>)
- Sales by Product Line → ![Sales by Product Line](<Screenshot 2025-09-25 163332.png>) 
- Geo Map → ![Geo Map](<Screenshot 2025-09-25 163346.png>)

---

## 🔑 Key Insights
- *Seasonality:* Sales peak in *mid-2004*, highlighting seasonal demand.  
- *Top Performer:* Product Line *Classic Cars* contributes the highest revenue.  
- *Profit Distribution:* Lower margins observed in *Planes, while **Europe* shows stronger profitability compared to the USA.  
- *AOV Growth:* Average Order Value increased steadily YoY, signaling a trend towards *higher-value orders*.  

---

## 🚀 Outcomes & Learnings
- Built a *professional, interactive Tableau dashboard*.  
- Applied *KPIs, time-series trends, bar charts, and geo maps* effectively.  
- Enhanced dashboard usability with *filters, parameters, and actions*.  
- Delivered insights through a *summary presentation for stakeholders*.  

---