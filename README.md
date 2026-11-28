# ✈️ Airline Passenger Analysis | Excel & Power BI

## 📌 Project Overview

The **Airline Passenger Analysis** project is an end-to-end data analytics project developed using Microsoft Excel and Power BI. The objective is to analyze airline passenger records, understand flight status distribution, explore passenger demographics, and identify airport-related patterns through interactive dashboards and visual reports.

The project involves data preparation, data cleaning, exploratory analysis, KPI development, and data visualization to transform raw airline data into meaningful business insights.

The dataset contains approximately **98,619 passenger records** covering passenger demographics, airport information, departure dates, and flight statuses.

## 🎯 Project Objectives

- Analyze airline passenger records and identify meaningful patterns.
- Examine flight status distribution across On Time, Delayed, and Cancelled categories.
- Understand passenger demographics based on age, gender, and nationality.
- Analyze departure patterns across different months and years.
- Explore passenger distribution across airport countries and continents.
- Develop interactive dashboards to communicate analytical findings.
- Apply Excel and Power BI techniques to solve practical data analysis problems.

## 🛠️ Tools & Technologies

| Technology | Purpose |
|---|---|
| Microsoft Excel | Data organization and initial analysis |
| Power Query | Data cleaning and transformation |
| Power BI Desktop | Dashboard development and visualization |
| DAX | Calculated measures and KPI development |
| Excel Formulas | Formula-based calculations and summaries |
| Data Visualization | Presenting analytical findings |
| GitHub | Project documentation and version management |

## 📂 Project Structure

```text
Airline-Passenger-Analysis/
│
├── Data/
│   ├── Airline Dataset Updated-v2.csv
│   ├── Airline Dataset Updated.csv
│   └── Airline Dataset.csv
│
├── Excel/
│   └── Airline_Passenger_Analysis.xlsx
│
├── PowerBI/
│   └── Airline_Passenger_Analysis.pbix
│
├── Screenshots/
│   ├── Operations_Overview.png
│   ├── Passenger_Demographics.png
│   └── Airport_Analysis.png
│
└── README.md
```

## 📊 Project Modules

### 1. Microsoft Excel Analysis

Developed an Excel-based analytical workbook to organize and explore the airline passenger dataset.

**Features:**
- Structured data management using Excel Tables.
- Formula-based analysis using COUNTIF, COUNTA, AVERAGE, MIN, and MAX.
- Passenger age-group categorization.
- Departure month and year extraction.
- KPI calculations and summary reporting.
- Conditional formatting and data visualization.
- Dashboard development using charts and summary metrics.

### 2. Power BI Dashboard

Imported the structured airline dataset into Power BI Desktop and developed interactive reports using Power Query, DAX, and Power BI visualizations.

**Features:**
- Data cleaning and transformation using Power Query.
- Data type validation and column management.
- DAX measures for passenger and flight status analysis.
- KPI cards for key performance indicators.
- Interactive slicers and filters.
- Multi-page dashboard design.
- Charts for demographic, operational, and geographic analysis.

## 📈 Power BI Dashboard Pages

### Page 1: Airline Operations Overview

Provides a consolidated overview of airline passenger records and flight status distribution.

**Key KPIs:**
- Total Passengers
- Delayed Passengers
- On-Time Passengers
- Cancelled Passengers

**Visualizations:**
- Flight Status Distribution
- Monthly Passenger Distribution
- Passenger Distribution by Continent

**Filters:**
- Departure Year
- Flight Status
- Continent

![Airline Operations Overview](Screenshots/Operations_Overview.png)

### Page 2: Passenger Demographics

Focuses on understanding the demographic characteristics of airline passengers.

**Analysis Areas:**
- Passenger Distribution by Gender
- Passenger Distribution by Age Group
- Passenger Distribution by Nationality
- Average Passenger Age

**Filters:**
- Gender
- Age Group
- Nationality

![Passenger Demographics](Screenshots/Passenger_Demographics.png)

### Page 3: Airport & Geographic Analysis

Explores the geographic distribution of passenger records based on airport-related information.

**Analysis Areas:**
- Passenger Distribution by Continent
- Top 10 Airport Countries
- Airport-wise Passenger Distribution
- Country-wise Comparison

**Filters:**
- Continent
- Country Name
- Airport Name

![Airport Analysis](Screenshots/Airport_Analysis.png)

## 🧮 Key DAX Measures

The following measures are used for passenger and flight status analysis.

**Total Passengers**

```dax
Total Passengers =
DISTINCTCOUNT(AirlineData[Passenger ID])
```

**Delayed Passengers**

```dax
Delayed Passengers =
CALCULATE(
    DISTINCTCOUNT(AirlineData[Passenger ID]),
    AirlineData[Flight Status] = "Delayed"
)
```

**On-Time Passengers**

```dax
On-Time Passengers =
CALCULATE(
    DISTINCTCOUNT(AirlineData[Passenger ID]),
    AirlineData[Flight Status] = "On Time"
)
```

**Cancelled Passengers**

```dax
Cancelled Passengers =
CALCULATE(
    DISTINCTCOUNT(AirlineData[Passenger ID]),
    AirlineData[Flight Status] = "Cancelled"
)
```

**Delayed Percentage**

```dax
Delayed Percentage =
DIVIDE(
    [Delayed Passengers],
    [Total Passengers],
    0
)
```

*Note: These measures calculate distinct passenger counts by status, not the number of unique flights.*

## 💡 Business Questions Addressed

This project explores the following analytical questions:

1. What is the distribution of passengers across different flight statuses?
2. What percentage of passenger records belong to delayed flights?
3. How are passengers distributed across different age groups?
4. What is the gender distribution of passengers?
5. Which months have higher passenger record counts?
6. Which airport countries contribute the most passenger records?
7. How does passenger distribution vary across continents?
8. What patterns can be identified through demographic and geographic analysis?

## 📌 Key Skills Demonstrated

- Data Cleaning and Transformation
- Exploratory Data Analysis (EDA)
- Data Preparation using Power Query
- Data Analysis using Excel
- DAX Measures and KPI Development
- Data Visualization and Dashboard Design
- Business Reporting
- Analytical Thinking
- Data Interpretation

## ⚠️ Data Limitations

- The dataset contains passenger-level records and flight status categories but does not provide actual delay durations.
- The available data does not establish the operational reasons behind flight delays or cancellations.
- Passenger records should not automatically be treated as unique flight records.
- Business conclusions are limited to the information available in the dataset.

## 🚀 Future Improvements

- Develop a more detailed analytical data model.
- Add additional DAX measures and time-based comparisons.
- Incorporate scheduled and actual departure timestamps.
- Analyze delay duration and cancellation patterns when additional data becomes available.
- Automate data refresh and preparation workflows.
- Expand the dashboard with additional operational KPIs.

## 👨‍💻 Author

**Siddhesh Desai**

Aspiring Data Analyst | Excel | Power BI | SQL | Python

---

If you find this project useful, feel free to explore the dashboards and share your feedback.
