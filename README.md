📊 Strategic Profit Simulator: Price-Cost-Volume "What-If" Analysis
📌 Executive Summary
In high-inflation environments, business leaders must understand the sensitivity of their margins to external shocks. This project features a Strategic Profit Simulator that allows stakeholders to model the impact of three critical business levers: Cost Inflation, Price Adjustments, and Volume Shifts. By shifting from historical reporting to dynamic scenario modeling, this tool identifies profit gaps and enables data-driven margin protection strategies.

📈 Simulator Preview
<p align="center">
<img src="profit_simulator_preview.png" alt="Strategic Profit Simulator Dashboard" width="800">
</p>

Core Capabilities:
Dynamic Sensitivity Analysis: Real-time simulation of net profit variance using parameter sliders.

Variance Tracking: Automated calculation of Profit Gaps—visualizing the difference between current actuals ($32.57M) and simulated economic scenarios.

Product Performance Matrix: A categorical breakdown (Tools, Toys, Garden, etc.) that highlights which business segments are most resilient to cost increases.

💡 Strategic Business Value
1. Margin Protection & Inflation Mitigation
Management can instantly simulate how a 5% increase in cost inflation impacts the bottom line and determine the exact Price Adjustment required to maintain a neutral or positive margin.

2. Operational Scenario Planning
The 24-month trend analysis (2023–2024) allows leadership to visualize how seasonal peaks are affected by simulated volume changes, facilitating better resource allocation and inventory planning.

3. Category-Level Risk Assessment
The color-coded Profit Gap table identifies high-risk categories (e.g., "Unknown" or low-margin segments) that require immediate strategic intervention or pricing reconsiderations.

🛠️ Technical Architecture
Data Pipeline: Developed getting_data.ipynb for ETL (Extract, Transform, Load) to merge Sales_Actuals.csv and Product_Catalog.csv.

DAX Modeling: Engineered complex Measures and "What-If" Parameters to drive the non-linear simulation logic.

UI/UX Design: Prioritized an executive-level dashboard interface with a "Reset Icon" for rapid scenario iteration.

📂 Project Structure
Sales_Actuals.csv: Transactional sales data.

Product_Catalog.csv: Master data for product categorization.

getting_data.ipynb: Python-based data preparation and cleaning.

Strategic Profit Simulator.pbix: The core interactive Power BI application.

profit_simulator_preview.png: Dashboard visual for the README.

🚀 How to Replicate
Dependencies: Ensure both CSV files are located in the source directory.

Launch: Open the .pbix file using Power BI Desktop.

Simulation: Use the "Cost Inflation," "Price Adjustment," and "Volume Change" sliders to model custom business scenarios.
