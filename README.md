# Daikibo Factory Downtime Analysis | Deloitte Data Analytics Project

## Project Overview
This project focuses on analyzing machine telemetry data for Daikibo, a manufacturing company operating across four factories. The objective is to identify which factory experienced the highest machine downtime and determine which machine types contributed most to the downtime.

The analysis was performed using **Tableau** to create interactive visualizations and a dashboard.

## Business Objectives
The project aims to answer two key business questions:

1. Which factory experienced the highest machine downtime?
2. Which machine types had the highest downtime in that factory?

## Dataset Description
The dataset contains machine telemetry information collected during May 2021 from four Daikibo factories.

| Factory | Location |
|---|---|
| Daikibo Factory Meiyo | Tokyo, Japan |
| Daikibo Factory Seiko | Osaka, Japan |
| Daikibo Berlin | Berlin, Germany |
| Daikibo Shenzhen | Shenzhen, China |

- Data format: JSON
- Data collection period: May 2021
- Telemetry frequency: Every 10 minutes
- Machine types: 9 types per factory

## Tools & Technologies
- Tableau Desktop
- JSON Dataset
- Data Visualization
- Calculated Fields
- Interactive Dashboards

## Data Preparation & Analysis

### 1. Data Import
Imported the JSON telemetry dataset into Tableau and selected all available schema levels.

### 2. Calculated Field – Unhealthy
Created a calculated measure named `Unhealthy` to calculate potential downtime.

**Calculation:**

```sql
IF [Status] = "unhealthy" THEN
    10
ELSE
    0
END
```

Each unhealthy telemetry record represents 10 minutes of potential downtime.

### 3. Visualizations Created

**Down Time per Factory**
- Created a bar chart comparing total downtime across all four factories.
- Identified the factory with the highest downtime.

**Down Time per Device Type**
- Created a bar chart showing downtime by machine type.
- Analyzed which machine types contributed most to downtime.

### 4. Interactive Dashboard
Combined both visualizations into an interactive Tableau dashboard.

- Configured the factory chart as a filter.
- Selecting a factory dynamically updates the device-type chart.
- Identified the factory with the highest downtime and its most affected machine types.

## Key Findings
The analysis helps identify:
- The factory with the highest machine downtime.
- The machine types experiencing the most downtime within that factory.
- Potential areas where maintenance efforts should be prioritized.

*Note: Add the actual factory name and machine types after verifying your Tableau results.*

## Project Deliverables
- Tableau Dashboard (`.twbx`)
- Dashboard Screenshot (`.png`)
- Project Documentation (`README.md`)

## Conclusion
This project demonstrates how Tableau can be used to analyze industrial telemetry data, measure potential machine downtime, identify operational issues, and support data-driven maintenance decisions.

Add A new analysis file.

