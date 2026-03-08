A fully reproducible data science capstone project performing end-to-end analysis on a Superstore-style retail dataset — including data generation, cleaning, exploratory data analysis (EDA), visualization, and actionable business insights.

📋 Table of Contents

Project Overview
Dataset
Project Structure
Getting Started
Notebook Walkthrough
Key Findings
Visualizations
Requirements
License


🔍 Project Overview
This capstone project demonstrates a complete data analysis workflow applied to retail sales data. It covers:

✅ Programmatic dataset generation (Kaggle Superstore-style)
✅ Data cleaning and feature engineering
✅ Exploratory Data Analysis (EDA)
✅ Two multi-panel visualizations
✅ Three actionable business insights backed by statistical evidence
✅ Fully reproducible Jupyter Notebook with markdown explanations


📦 Dataset
The dataset is generated programmatically within the notebook, mimicking the popular Kaggle Sample Superstore dataset. No external download is required.
PropertyValueRows10,000 ordersTime RangeJanuary 2021 – December 2024CategoriesFurniture, Office Supplies, TechnologyRegionsEast, West, Central, SouthSegmentsConsumer, Corporate, Home Office
Columns:
ColumnTypeDescriptionorder_idstringUnique order identifierorder_datedatetimeDate of purchaseship_modecategoricalShipping speed classsegmentcategoricalCustomer segmentregioncategoricalUS sales regioncategorycategoricalProduct categorysub_categorycategoricalProduct sub-categorysalesfloatOrder revenue ($)quantityintUnits ordereddiscountfloatDiscount rate (0.0 – 0.5)profitfloatOrder profit ($)profit_marginfloatDerived: profit / sales

📁 Project Structure
retail-sales-capstone/
│
├── retail_capstone.ipynb          # Main Jupyter Notebook
├── retail_capstone_clean.csv      # Exported clean dataset (auto-generated)
├── dashboard.png                  # Visualization 1 output
├── segment_discount_analysis.png  # Visualization 2 output
├── README.md                      # This file
└── requirements.txt               # Python dependencies

🚀 Getting Started
1. Clone the repository
bashgit clone https://github.com/your-username/retail-sales-capstone.git
cd retail-sales-capstone
2. Create a virtual environment (recommended)
bashpython -m venv venv
source venv/bin/activate        # macOS/Linux
venv\Scripts\activate           # Windows
3. Install dependencies
bashpip install -r requirements.txt
4. Launch Jupyter
bashjupyter notebook retail_capstone.ipynb
5. Run all cells
Go to Kernel → Restart & Run All to reproduce the full analysis end-to-end.

📓 Notebook Walkthrough
CellSectionDescription1SetupImport libraries, configure plot styles2Data GenerationCreate 10,000-row Superstore-style dataset3Data CleaningHandle nulls, duplicates, dtypes; engineer features; cap outliers4EDACategory, region, discount summary statistics5Visualization 14-panel sales performance dashboard6Visualization 2Discount impact scatter + segment stacked bar7Insights ReportExecutive summary + 3 actionable insights with validation8ExportSave clean dataset to CSV

💡 Key Findings
Insight 1 — Cap Discounts at 20%
Orders with discount rates ≥ 30% consistently produce negative profit margins. Statistical analysis shows a Pearson correlation of r ≈ −0.45 between discount rate and profit margin. Enforcing a 20% discount ceiling could recover an estimated 8–12% of lost profit annually.
Insight 2 — Invest More in the Technology Category
Technology products deliver the highest average sales value per order and the best profit margins (~18%). Reallocating even 5% of Furniture advertising spend toward Technology upsell campaigns could meaningfully improve the overall margin mix.
Insight 3 — Target Q4 for Corporate Segment Campaigns
The Corporate customer segment shows a consistent Q4 revenue spike driven by end-of-year budget spending. Launching targeted B2B promotions in October–November positions the business to capture an estimated 10–15% additional revenue lift during peak season.

📊 Visualizations
Dashboard — Sales & Profit Overview

dashboard.png

Four-panel dashboard showing:

Monthly sales trend lines by year (2021–2024)
Sales vs. profit comparison by product category
Average profit margin by region

Discount & Segment Deep Dive

segment_discount_analysis.png

Two-panel chart showing:

Scatter plot of discount rate vs. profit margin with trend line and correlation coefficient
Stacked bar chart of segment sales share across Q1–Q4


🧰 Requirements
numpy>=1.23
pandas>=1.5
matplotlib>=3.6
seaborn>=0.12
jupyter>=1.0
Install all at once:
bashpip install numpy pandas matplotlib seaborn jupyter

Python version: 3.8 or higher recommended.
