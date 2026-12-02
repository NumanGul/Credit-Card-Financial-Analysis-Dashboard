# 💳 Credit Card Portfolio & Risk Analysis — Power BI Dashboard

An end-to-end, 3-page interactive Power BI dashboard analyzing **10,000 credit card customers**, **667.23K transactions**, and **$45.53M in total transaction volume** across portfolio performance, credit risk exposure, and customer behavior.

---

## 📊 Dashboard Pages & Coverage

1. **Overview — Credit Card Portfolio Performance:**
   - Tracks core volume and acquisition KPIs: **667.23K** total transactions, **10K** customers, **$45.53M** total spend, and a **2.18%** Customer Acquisition Cost (CAC) ratio to transaction volume.
   - Visualizes weekly spending trends alongside a running cumulative total (`Jan–Nov 2023`), top high-spending accounts (led by Client `920819113` at **$79,463**), and expense category share (**Bills 24.52%**, **Entertainment 17.18%**, **Fuel 16.92%**, **Grocery 15.44%**, **Food 14.95%**, **Travel 10.98%**).
2. **Credit Risk — Portfolio Exposure, Default Rates & High-Risk Accounts:**
   - Monitors portfolio health with a **6.06%** delinquency rate, **$12M** total revolving balance, **467** clients exceeding **80%** credit utilization (**4.54%** of accounts), and **112** flagged high-risk accounts.
   - Breaks down delinquent accounts across card tiers (**Blue**, **Silver**, **Gold**, **Platinum**) and provides an actionable watchlist of high-risk clients (`91%–92%` utilization and elevated risk scores).
3. **Customer Insights — Behavioral & Demographic Analysis:**
   - Evaluates the relationship between customer income and assigned credit limits (**0.13** correlation), compares credit limit exposure between personal loan holders (**$8.56K**) and non-holders (**$8.65K**), and benchmarks customer satisfaction scores across tiers (**Silver: 3.22**, **Blue: 3.20**, **Gold: 3.05**, **Platinum: 2.72**).

---

## 🗂️ Data Model & Architecture

- **Schema:** Star Schema connecting `Fact_CreditCard` with dimension tables (`Dim_Customer`, `Dim_Date`) and a dedicated `_Measures` table for centralized DAX calculations.
- **Risk Segmentation:** Engineered utilization status flags (`<=80%` Normal vs. `>80%` Over-Utilized) and composite credit risk scoring to isolate high-exposure accounts.

---

## 💡 Key Business Takeaways

- **Essential Spend Dominance:** Essential household and mobility categories (**Bills, Fuel, Grocery, Food**) drive **71.83%** of total card spend (`$45.53M`), signaling strong everyday card utility.
- **Concentrated Default Risk:** Delinquency (**6.06%**) is heavily concentrated in the **Blue** card segment, while **467** accounts operate above the **80%** utilization threshold and require proactive credit monitoring.
- **Satisfaction Gap in Premium Tiers:** Despite higher credit limits, **Platinum** cardholders report the lowest average satisfaction score (**2.72** vs. **3.22** for **Silver**), pointing to an opportunity to improve premium tier perks or fee-to-value perception.
- **Underwriting Opportunity:** A weak **0.13** correlation between income and credit limit suggests room to refine income-based credit line assignment.

---

## 📸 Dashboard Preview

![Overview](page1.jpg.jpg)
![Credit Risk](page2.jpg.jpg)
![Customer Insights](page3.jpg.jpg)
![Data Model](data_model.png.png)
