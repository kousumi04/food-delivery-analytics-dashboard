# Food Delivery Analytics Dashboard

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-Business%20Intelligence-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/DAX-Analytics%20%26%20Modelling-0078D4?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Power%20Query-ETL-217346?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Excel-Data%20Processing-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" />
</p>

<p align="center">
  An end-to-end Business Intelligence project analysing revenue performance, customer retention, restaurant performance, and delivery operations through an interactive four-page Power BI dashboard.
</p>

<p align="center">
  <a href="#project-overview">Overview</a> •
  <a href="#dashboard-preview">Dashboard Preview</a> •
  <a href="#data-architecture">Data Architecture</a> •
  <a href="#key-performance-indicators">KPIs</a> •
  <a href="#business-insights">Insights</a>
</p>

---

## 1. Project Overview

The **Food Delivery Analytics Dashboard** is a multi-dimensional Business Intelligence solution designed to evaluate the commercial and operational performance of a food delivery platform.

The project transforms structured food delivery datasets into an interactive analytical environment, enabling stakeholders to investigate business performance across four major domains:

- Revenue generation and order performance.
- Customer acquisition, purchasing behaviour, and retention.
- Restaurant performance and cuisine-level trends.
- Delivery efficiency, delays, and cancellations.

The solution brings together multiple business domains through a unified analytical data model and four interconnected Power BI report pages.

### Project Objectives

1. Develop a consolidated view of business performance through executive-level KPIs.
2. Analyse customer behaviour and identify patterns in repeat purchasing.
3. Evaluate restaurant performance based on revenue, order volume, ratings, and cuisine.
4. Monitor delivery operations and identify geographical variations in delivery efficiency.
5. Develop reusable DAX measures and interactive visualizations for business reporting.

### Project Highlights

| Dimension | Implementation |
|---|---|
| Reporting Platform | Microsoft Power BI |
| Data Transformation | Power Query |
| Analytical Calculations | DAX |
| Data Modelling | Star Schema |
| Dashboard Pages | 4 |
| Analytical Focus | Revenue, Customers, Restaurants, Delivery |
| Interactive Functionality | Slicers, cross-filtering, interactive visuals |
| Data Sources | Excel / CSV |

---

## 2. Technology Stack

<p align="center">
  <img src="https://img.shields.io/badge/Microsoft-Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/Power%20Query-Data%20Transformation-217346?style=for-the-badge&logo=microsoft&logoColor=white" />
  <img src="https://img.shields.io/badge/DAX-Analytical%20Expressions-0078D4?style=for-the-badge&logo=microsoft&logoColor=white" />
  <img src="https://img.shields.io/badge/Microsoft-Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" />
  <img src="https://img.shields.io/badge/CSV-Structured%20Data-6C757D?style=for-the-badge" />
</p>

| Technology | Role in the Project |
|---|---|
| Power BI Desktop | Dashboard development, reporting, and interactive visualization |
| Power Query | Data extraction, cleaning, transformation, and preparation |
| DAX | KPI calculations, aggregations, analytical measures, and time-based analysis |
| Data Modelling | Relationship management and dimensional modelling |
| Microsoft Excel | Structured data storage and source data preparation |
| CSV | Input format for structured datasets |

---

## 3. Dashboard Architecture

The solution follows a layered analytical workflow, transforming raw datasets into business-ready reports.

```mermaid
flowchart TD
    A["Source Data<br/>Excel / CSV"] --> B["Power Query<br/>Data Extraction"]
    B --> C["Data Cleaning<br/>Transformation"]
    C --> D["Data Modelling<br/>Star Schema"]
    D --> E["DAX Measures<br/>KPI Calculations"]
    E --> F["Power BI Semantic Model"]
    F --> G["Executive Overview"]
    F --> H["Customer Analytics"]
    F --> I["Restaurant Analytics"]
    F --> J["Delivery Analytics"]
```

### Data Processing Workflow

**1. Data Ingestion**

Structured datasets are imported from Excel and CSV sources into Power BI.

**2. Data Transformation**

Power Query is used to prepare the datasets for analysis, including data cleaning, transformation, and structuring.

**3. Data Modelling**

Related business entities are organized into a dimensional model, with fact and dimension tables supporting analytical queries.

**4. Analytical Calculations**

DAX measures are used to calculate business KPIs, aggregate metrics, and support reporting requirements.

**5. Visualization and Reporting**

The resulting semantic model powers four interactive dashboards, each designed around a specific business function.

---

## 4. Data Architecture

The dashboard uses a **Star Schema** approach to organize the analytical data model.

The model separates transactional information from descriptive business entities, supporting consistent aggregation and analysis across multiple dimensions.

### Core Data Tables

| Table | Analytical Purpose |
|---|---|
| Orders | Transaction-level order and revenue analysis |
| Customers | Customer acquisition and purchasing behaviour |
| Restaurants | Restaurant performance and ratings |
| Delivery | Delivery duration and operational status |
| Date | Time-based analysis and trend reporting |
| Supporting Lookup Tables | Additional descriptive attributes and classifications |

### Conceptual Data Model

```mermaid
flowchart TB
    Orders["Orders<br/>Fact Table"]
    Delivery["Delivery<br/>Operational Data"]

    Customer["Customers<br/>Dimension"]
    Restaurant["Restaurants<br/>Dimension"]
    Date["Date<br/>Dimension"]
    Location["Location<br/>Lookup"]
    Cuisine["Cuisine<br/>Lookup"]

    Customer --> Orders
    Restaurant --> Orders
    Date --> Orders
    Location --> Orders
    Cuisine --> Restaurant
    Orders --> Delivery
```

*Note: This diagram represents the conceptual analytical structure. Actual relationship cardinalities and filter directions should be verified in the Power BI model.*

### Benefits of the Modelling Approach

- Reduces unnecessary duplication of descriptive attributes.
- Supports consistent KPI calculations across report pages.
- Improves analytical flexibility through dimensional filtering.
- Enables analysis across customer, restaurant, location, and time dimensions.
- Provides a reusable foundation for additional business reporting.

---

## 5. Dashboard Preview

The report consists of four analytical pages, each targeting a distinct business domain.

### 5.1 Executive Overview

**Objective:** Provide a consolidated view of the platform's overall business performance.

<p align="center">
  <img src="screenshots/Screenshot%202026-07-31%20005145.png" width="100%" alt="Executive Overview Dashboard" />
</p>

**Key Performance Indicators**

| KPI | Reported Value |
|---|---:|
| Total Revenue | 165M |
| Total Orders | 200K |
| Average Order Value | 824.57 |
| Average Delivery Time | 44.55 |

**Visualizations**

- **Top 10 Restaurants:** Compares restaurant-level revenue, order volume, and average ratings.
- **Revenue by City:** Identifies geographical revenue contribution.
- **Order Status Breakdown:** Examines the distribution of delivered, cancelled, and delayed orders.
- **Revenue Trend:** Tracks revenue performance over time.
- **Order Trend:** Evaluates order-volume fluctuations.

**Business Applications**

- Identify high-revenue locations.
- Monitor overall business performance.
- Evaluate order fulfilment patterns.
- Compare revenue and order trends over time.

### 5.2 Customer Analytics

**Objective:** Understand customer acquisition, purchasing behaviour, and repeat-customer patterns.

<p align="center">
  <img src="screenshots/Screenshot%202026-07-31%20005239.png" width="100%" alt="Customer Analytics Dashboard" />
</p>

**Key Performance Indicators**

| KPI | Reported Value |
|---|---:|
| Total Customers | 20K |
| Repeat Customers | 10K |
| Repeat Customer % | 50.28% |
| Orders per Customer | 10 |

**Visualizations**

- **Customer Summary Table:** Provides customer-level analytical metrics.
- **Orders by Customer Type:** Compares New, Returning, and Premium customer segments.
- **New vs Repeat Customers:** Visualizes the distribution of customer categories.
- **Signup Trend:** Tracks customer acquisition over time.

**Business Applications**

- Measure customer retention performance.
- Understand the contribution of returning customers.
- Examine customer acquisition patterns.
- Compare purchasing behaviour across customer segments.

### 5.3 Restaurant Analytics

**Objective:** Evaluate restaurant performance and identify relationships between cuisine, ratings, pricing, and revenue.

<p align="center">
  <img src="screenshots/Screenshot%202026-07-31%20005255.png" width="100%" alt="Restaurant Analytics Dashboard" />
</p>

**Key Performance Indicators**

| KPI | Reported Value |
|---|---:|
| Total Restaurants | 56K |
| Average Rating | 3.70 |
| Average Votes | 261 |
| Revenue per Restaurant | 2.93K |

**Visualizations**

- **Revenue by Restaurant:** Identifies restaurants contributing the highest revenue.
- **Orders by Cuisine:** Compares demand across cuisine categories.
- **Average Rating by Cuisine:** Evaluates customer ratings across cuisine types.
- **Restaurants by Rating:** Examines the relationship between restaurant ratings and revenue.
- **Orders by Cost Bucket:** Analyses order distribution across Budget, Mid Range, and Premium segments.

**Business Applications**

- Identify high-performing restaurant categories.
- Understand cuisine-level demand.
- Compare restaurant ratings and revenue.
- Evaluate the distribution of orders across pricing segments.

### 5.4 Delivery Analytics

**Objective:** Monitor delivery efficiency and identify operational performance variations across locations.

<p align="center">
  <img src="screenshots/Screenshot%202026-07-31%20005304.png" width="100%" alt="Delivery Analytics Dashboard" />
</p>

**Key Performance Indicators**

| KPI | Reported Value |
|---|---:|
| Average Delivery Time | 44.55 |
| Late Orders | 96K |
| Late Delivery % | 48.12% |
| Cancelled Orders | 20K |

**Visualizations**

- **Cancellation by City:** Identifies locations with higher cancellation volumes.
- **Average Delivery Time by City:** Compares delivery efficiency across locations.
- **Delivery Status Breakdown:** Compares on-time and late deliveries.
- **Delivery Trend:** Tracks average delivery duration over time.
- **City-wise Delivery Summary:** Provides a detailed breakdown of cancelled, delayed, delivered, and total orders.

**Business Applications**

- Identify locations with operational inefficiencies.
- Monitor late-delivery performance.
- Evaluate cancellation patterns.
- Compare delivery performance across geographical segments.

---

## 6. Key Performance Indicators

The dashboard incorporates KPIs across four major business domains.

| Business Domain | KPI | Analytical Definition |
|---|---|---|
| Revenue | Total Revenue | Total revenue generated from orders |
| Revenue | Total Orders | Total number of orders |
| Revenue | Average Order Value | Total Revenue / Total Orders |
| Delivery | Average Delivery Time | Average recorded delivery duration |
| Customers | Total Customers | Distinct customer count |
| Customers | Repeat Customers | Customers identified as repeat purchasers |
| Customers | Repeat Customer % | Repeat Customers / Total Customers × 100 |
| Customers | Orders per Customer | Total Orders / Total Customers |
| Restaurants | Total Restaurants | Distinct restaurant count |
| Restaurants | Average Rating | Average restaurant rating |
| Restaurants | Average Votes | Average recorded restaurant votes |
| Restaurants | Revenue per Restaurant | Total Revenue / Total Restaurants |
| Delivery | Late Orders | Orders classified as late |
| Delivery | Late Delivery % | Late Orders / Total Orders × 100 |
| Delivery | Cancelled Orders | Orders classified as cancelled |

*The calculations above describe the KPI logic. Actual DAX implementations and filter-context behaviour depend on the underlying data model.*

---

## 7. Analytical Capabilities

### Time-Series Analysis

Time-based visualizations are used to examine revenue, order volume, customer acquisition, and delivery performance.

This helps identify changes in business activity and compare performance across reporting periods.

### Customer Segmentation

Customer analytics separates purchasing patterns into New, Returning, and Premium categories.

This supports comparative analysis of customer segments and their contribution to overall order activity.

### Geographical Analysis

City-level visualizations enable comparison of revenue, cancellations, and delivery performance.

This helps identify geographical variations in business performance.

### Restaurant Performance Analysis

Restaurant-level analysis combines revenue, order volume, cuisine, ratings, and pricing categories.

This allows different performance dimensions to be examined together rather than in isolation.

---

## 8. Business Insights

The dashboard provides a foundation for answering several important business questions.

| Analytical Area | Business Question |
|---|---|
| Revenue | Which cities contribute the highest revenue? |
| Revenue | How does revenue change over time? |
| Customer Retention | What proportion of customers place repeat orders? |
| Customer Behaviour | How do New and Returning customers differ in order contribution? |
| Restaurants | Which restaurants generate the highest revenue? |
| Cuisine | Which cuisine categories receive the highest order volume? |
| Pricing | How are orders distributed across pricing categories? |
| Delivery | What percentage of orders are delivered late? |
| Operations | Which cities experience higher cancellation volumes? |
| Performance | How do delivery times change over time? |

### Observations from the Dashboard

- Revenue and order performance can be evaluated at aggregate and city levels.
- Repeat customers account for approximately half of the reported customer base.
- North Indian cuisine leads the displayed cuisine-level order comparison.
- The delivery report indicates a late-delivery percentage of approximately 48%.
- Restaurant ratings and revenue can be explored together to examine performance patterns.

These observations reflect the displayed dashboard metrics and should be interpreted in the context of the selected filters and underlying dataset.

---

## 9. Interactivity and Reporting Features

The dashboard is designed to support interactive business exploration rather than static reporting.

| Feature | Purpose |
|---|---|
| Cross-filtering | Explore relationships between visualizations |
| Interactive Slicers | Filter report data by available dimensions |
| Time-Series Visualizations | Investigate performance across reporting periods |
| Summary Tables | Examine detailed business-level records |
| Comparative Charts | Compare cities, restaurants, cuisines, and customer segments |

---

## 10. Repository Structure

```text
food-delivery-analytics-dashboard/
│
├── screenshots/
│   ├── Screenshot 2026-07-31 005145.png
│   ├── Screenshot 2026-07-31 005239.png
│   ├── Screenshot 2026-07-31 005255.png
│   └── Screenshot 2026-07-31 005304.png
│
├── Food_delivery_app_analysis.pbix
├── dataset.xlsx
└── README.md
```

### Repository Contents

| File / Directory | Description |
|---|---|
| `Food_delivery_app_analysis.pbix` | Complete Power BI report and data model |
| `dataset.xlsx` | Source dataset |
| `screenshots/` | Four dashboard screenshots for documentation |
| `README.md` | Project documentation |

---

## 11. Skills Demonstrated

**Business Intelligence**
- Business performance monitoring
- KPI development
- Executive reporting
- Business requirement analysis
- Data storytelling

**Data Analytics**
- Exploratory data analysis
- Customer behaviour analysis
- Revenue analysis
- Restaurant performance analysis
- Operational analytics
- Time-series analysis

**Data Engineering and Modelling**
- Data ingestion
- ETL using Power Query
- Data cleaning and transformation
- Dimensional modelling
- Star Schema design
- Analytical data preparation

**Power BI**
- DAX measures
- Power Query
- Interactive dashboards
- Cross-filtering
- Data visualization
- Time intelligence

---

## 12. Future Enhancements

Potential extensions to the project include:

- **Automated Data Refresh:** Integrate scheduled refresh workflows for updated business reporting.
- **Advanced Customer Segmentation:** Apply clustering techniques to identify customer groups based on purchasing behaviour.
- **Predictive Analytics:** Develop forecasting models for order demand and revenue.
- **Delivery Performance Prediction:** Investigate machine learning approaches for estimating delivery delays.
- **Customer Churn Analysis:** Identify behavioural patterns associated with declining customer activity.
- **Cloud Integration:** Explore cloud-based data storage and automated reporting pipelines.

---

## 13. Getting Started

### Prerequisites

- Microsoft Power BI Desktop
- Access to the repository and source dataset

### Setup Instructions

**Step 1: Clone the repository**

```bash
git clone https://github.com/kousumi04/food-delivery-analytics-dashboard.git
```

**Step 2: Navigate to the project directory**

```bash
cd food-delivery-analytics-dashboard
```

**Step 3: Open the Power BI report**

Open:

```text
Food_delivery_app_analysis.pbix
```

using Power BI Desktop.

**Step 4: Configure the data source**

If prompted, update the source file location to point to the downloaded `dataset.xlsx`.

**Step 5: Refresh the report**

Refresh the dataset in Power BI Desktop to load the data and explore the interactive dashboards.

---

## 14. Author

**Kousumi Mondal**

Machine Learning Engineer | Data Analytics | Business Intelligence

Interested in building data-driven solutions through analytics, machine learning, and intelligent systems.

<p>
  <a href="https://github.com/kousumi04">
    <img src="https://img.shields.io/badge/GitHub-kousumi04-181717?style=for-the-badge&logo=github" />
  </a>
</p>

---

<p align="center">
  <b>Turning structured data into actionable business intelligence.</b>
</p>
