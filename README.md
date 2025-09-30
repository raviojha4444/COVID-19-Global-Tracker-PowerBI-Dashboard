# COVID-19-Global-Tracker-PowerBI-Dashboard
Interactive Power BI dashboard tracking global COVID-19 trends (2020-2023). Visualizes cases, deaths, recovery rates across 289+ countries with dynamic filters and comprehensive analytics.
# 🌍 COVID-19 Global Tracker Dashboard

An interactive Power BI dashboard providing comprehensive analysis and visualization of COVID-19 pandemic data across 289+ countries from 2020 to 2023.

![Dashboard Preview](screenshot.png)

## 📋 Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Data Source](#data-source)
- [Technologies Used](#technologies-used)
- [Dashboard Components](#dashboard-components)
- [Key Insights](#key-insights)
- [Installation & Setup](#installation--setup)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Data Processing](#data-processing)
- [Future Enhancements](#future-enhancements)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

---

## 🎯 Overview

This project presents a comprehensive COVID-19 Global Tracker Dashboard developed using Microsoft Power BI. The dashboard transforms raw pandemic data into actionable insights through interactive visualizations, enabling stakeholders to monitor trends, compare countries, and understand the pandemic's global impact.

### Project Objectives
- Track global COVID-19 spread and impact (2020-2023)
- Compare death rates and recovery rates across countries
- Identify temporal trends and patterns
- Support data-driven decision-making for public health responses
- Provide geographical insights into pandemic distribution

---

## ✨ Features

### Interactive Filters
- **Year Slicer**: Filter data by specific years (2020-2025)
- **Country/Region Slicer**: Multi-select dropdown with search functionality
- **Date Range Slicer**: Custom date range selection with slider

### Key Performance Indicators (KPIs)
- **Total Confirmed Cases**: 317 Billion globally
- **Total Deaths**: 4 Billion
- **Total Recovered**: 23 Billion
- **Active Cases**: 289 Billion
- **Death Rate**: 1.39%
- **Recovery Rate**: 7.42%

### Visualizations
1. **Daily New Cases Trend**: Line chart showing pandemic curve (2020-2023)
2. **Geographic Heat Map**: World map with color-coded impact intensity
3. **Death Rate vs Recovery Rate**: Clustered bar chart for top 10 countries
4. **Country-wise Comparison**: Horizontal bar chart ranking by confirmed cases

### Dashboard Capabilities
- Cross-filtering across all visuals
- Drill-through functionality
- Responsive design
- Real-time data updates
- Export capabilities

---

## 📊 Data Source

**Primary Source**: Johns Hopkins University COVID-19 Dataset via GitHub

**Datasets Used**:
- `confirmed_global.csv` - Global confirmed cases
- `deaths_global.csv` - Global death counts
- `recovered_global.csv` - Global recovery data

**Data Coverage**:
- **Time Period**: January 2020 - December 2023
- **Geographic Coverage**: 289 countries/regions
- **Data Points**: 331,283+ records per dataset
- **Update Frequency**: Daily (historical data)

**Dataset Characteristics**:
- 289 rows (countries/regions)
- 1,147 columns (date-wise tracking)
- Includes: Country, Latitude, Longitude, Time-series data

---

## 🛠️ Technologies Used

- **Power BI Desktop** - Dashboard development and visualization
- **Power Query** - Data extraction and transformation (ETL)
- **DAX (Data Analysis Expressions)** - Calculated measures and KPIs
- **Microsoft Excel** - Initial data exploration
- **GitHub** - Version control and data source

### Power BI Components
- Line Charts
- Area Charts
- Bar Charts (Clustered & Horizontal)
- Filled Map Visualization
- Card Visuals
- Slicers (Dropdown, Tile, Range)

---

## 📈 Dashboard Components

### 1. Header Section
- Dashboard title with globe icon
- Last updated timestamp

### 2. Filter Panel

### 3. KPI Cards (6 metrics)
- Prominent display of key statistics
- Color-coded for quick interpretation

### 4. Main Visualizations
- **Left Panel**: Temporal trends and country rankings
- **Right Panel**: Geographic distribution and comparative analysis

### 5. Navigation
- Multi-page report structure
- Page-level filters
- Bookmark navigation

---

## 💡 Key Insights

### Temporal Analysis
- **2020**: Pandemic emergence (~1M daily cases)
- **2021**: Peak infections (1.5M daily cases maximum)
- **2022**: Sharp decline initiated
- **2023**: Near-baseline levels (<0.5M daily)

### Geographic Patterns
- **Highest Impact**: United States (60bn+ cases)
- **Second**: India (40bn cases)
- **Third**: Brazil (35bn cases)
- Clear concentration in developed nations with robust reporting

### Mortality & Recovery
- **Global Death Rate**: 1.39%
- **Global Recovery Rate**: 7.42%
- Significant variation by country (40-280 death rate range)
- Recovery rates inversely correlated with death rates

### Pandemic Lifecycle
- Clear bell curve pattern observed
- Three distinct phases: Emergence → Peak → Decline
- Successful global response evident in 2022-2023 decline

---

## 🚀 Installation & Setup

### Prerequisites
- Windows 10/11 (64-bit)
- Microsoft Power BI Desktop (latest version)
- Minimum 4GB RAM (8GB recommended)
- 2GB free disk space

### Installation Steps

1. **Clone the Repository**
```bash
git clone https://github.com/yourusername/COVID-19-Global-Tracker-PowerBI-Dashboard.git
cd COVID-19-Global-Tracker-PowerBI-Dashboard

# Data files are included in the /data folder
# Or download fresh data from Johns Hopkins GitHub
- Navigate to /dashboard folder
- Double-click project.pbix
- Power BI Desktop will open the dashboard

COVID-19-Global-Tracker-PowerBI-Dashboard/
│
├── data/
│   ├── confirmed_global.csv
│   ├── deaths_global.csv
│   └── recovered_global.csv
│
├── dashboard/
│   └── project.pbix
│
├── images/
│   ├── dashboard_screenshot.png
│   └── logo.png
│
├── documentation/
│   ├── data_dictionary.md
│   └── methodology.md
│
├── README.md
├── LICENSE
└── .gitignore

💻 Usage
For Analysts

Open project.pbix in Power BI Desktop
Use slicers to filter data by year, country, or date range
Hover over visualizations for detailed tooltips
Click on data points for cross-filtering
Export visuals or data as needed

For Developers

Clone repository
Explore data model in Model View
Review DAX measures in Data View
Modify visualizations in Report View
Customize as per requirements

For End Users

Published dashboard link: [Your Published Link]
Use filters on the right panel
Click on visuals for interactive filtering
Download reports using export options


📁 Project Structure
Data Model (Star Schema)
Fact Tables:

Confirmed_Global - Confirmed cases data
Deaths_Global - Death counts data
Recovered_Global - Recovery data

Dimension Tables:

Dim_Date - Custom calendar (Year, Quarter, Month, Day)
Dim_Country - Unique country/region master

Relationships:

One-to-Many from Dim_Date to all fact tables
One-to-Many from Dim_Country to all fact tables

DAX Measures
Total Confirmed Cases = SUM(Confirmed_Global[Cases])

Total Deaths = SUM(Deaths_Global[Deaths])

Total Recovered = SUM(Recovered_Global[Recovered])

Active Cases = 
    [Total Confirmed Cases] - [Total Deaths] - [Total Recovered]

Death Rate = 
    DIVIDE([Total Deaths], [Total Confirmed Cases], 0) * 100

Recovery Rate = 
    DIVIDE([Total Recovered], [Total Confirmed Cases], 0) * 100

Daily New Cases = 
    [Total Confirmed Cases] - 
    CALCULATE(
        [Total Confirmed Cases], 
        DATEADD(Dim_Date[Date], -1, DAY)
    )

🔄 Data Processing
ETL Pipeline
1. Extract

Downloaded three CSV files from Johns Hopkins GitHub
Imported into Power BI using folder connector

2. Transform (Power Query)
Data Quality Issues Identified:

Province/State: 198-199 nulls (70%+ missing)
Latitude: 1-2 nulls
Longitude: 1-2 nulls

Transformations Applied:

Removed Province/State column (excessive missing data)
Handled remaining nulls
Verified no duplicates
Unpivoted 1,147 date columns into single Date column
Changed data types appropriately
Renamed columns for clarity

3. Load

Loaded cleaned data into data model
Established relationships
Created dimension tables

Data Cleaning Steps
1. Remove unnecessary columns
2. Handle null values
3. Remove duplicates
4. Unpivot date columns
5. Format date columns
6. Validate data types
7. Create calculated columns
8. Establish relationships

🔮 Future Enhancements
Planned Features

 Add vaccination data integration
 Include demographic analysis (age, gender)
 Integrate hospitalization rates
 Add predictive modeling (forecasting)
 Include economic impact metrics
 Add mobility data correlation
 Create mobile-optimized version
 Implement real-time data refresh
 Add variant tracking
 Include testing rates analysis

Technical Improvements

 Automate data refresh pipeline
 Add data quality monitoring
 Implement incremental refresh
 Add drill-through pages
 Create custom tooltips
 Add bookmarks for different views
 Optimize DAX performance
 Add row-level security


🤝 Contributing
Contributions are welcome! Please follow these steps:

Fork the repository

bashClick the 'Fork' button at the top right

Create a feature branch

bashgit checkout -b feature/AmazingFeature

Commit your changes

bashgit commit -m 'Add some AmazingFeature'

Push to the branch

bashgit push origin feature/AmazingFeature

Open a Pull Request

Contribution Guidelines

Follow existing code style
Add comments to complex DAX measures
Update documentation for new features
Test thoroughly before submitting PR
Include screenshots for visual changes


📝 License
This project is licensed under the MIT License - see the LICENSE file for details.
MIT License

Copyright (c) 2025 [Your Name]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

📧 Contact
Your Name - Ravi Ojha
