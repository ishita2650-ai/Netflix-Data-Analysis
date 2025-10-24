# Netflix Data Analysis

This project performs exploratory data analysis (EDA) on a Netflix dataset to uncover insights into content trends, regional distributions, and data quality. Based on a dataset of 7,789 Netflix titles from 2008 to 2021.

## Table of Contents
- [Overview](#overview)
- [Dataset](#dataset)
- [Analysis](#analysis)
- [Findings](#findings)
- [Setup](#setup)
- [Usage](#usage)
- [Contributing](#contributing)

## Overview
- **Objective**: Analyze Netflix's content library for patterns in movies vs. TV shows, countries, and release trends.
- **Tools**: Python (Pandas, Matplotlib, Seaborn), Jupyter Notebook.
- **Key Insights**: Movies dominate (69.1%), US leads production, significant missing data in Director/Cast.

## Dataset
- Source: Netflix public listings.
- Shape: 7,789 rows, 11 columns (e.g., Category, Country, Release_Date).
- Columns: Show_Id, Category, Title, Director, Cast, Country, Release_Date, Rating, Duration, Type, Description.
- Time Range: 2008–2021.

## Analysis
- Data Cleaning: Handled missing values (e.g., filled Country with "Unknown").
- EDA: Category distribution, top countries, release trends, visualizations.
- Visualizations: Bar charts, choropleth maps, line plots.

## Findings
- Movies: 5,379 (69.1%); TV Shows: 2,410 (30.9%).
- Top Countries: US (2,556), India (923), Unknown (507).
- Growth: Accelerated post-2015.
- Gaps: High missing data in Director (30.6%) and Cast (9.2%).

## Setup
1. Clone the repo: `git clone https://github.com/yourusername/Netflix-Data-Analysis.git`
2. Install dependencies: `pip install -r requirements.txt`
3. Run the notebook: Open `Netflix_Analysis.ipynb` in Jupyter.

## Usage
- Run the notebook for step-by-step analysis.
- View visualizations and insights.
- Modify code for further exploration.

## Contributing
Feel free to fork and contribute. For issues, open a GitHub issue.

**Author**: [Your Name]  
**License**: MIT