
# CRM & Sales Performance Analysis | Excel & Power Query

## 1. Project Overview

This project involves cleaning, integrating, and structuring a CRM dataset containing 8,800 sales opportunities recorded in 2017, categorized as Prospecting, Engaging, Won, or Lost.

An interactive dashboard was developed using PivotTables, charts, and slicers to facilitate decision-making and evaluate sales performance across agents, teams, products, product series, and regions.

Designed for sales departments that handle large volumes of data, this solution enables the identification of key revenue-generating products and sales agents, the monitoring of commercial performance, and the identification of potential business opportunities.

## 2. Dashboard Preview

### Project At a Glance

| Sales Opportunities analyzed | Integrated Data Sources | Win Rate | Won Revenue | Business KPIs | Business Insights |
|---|---|---|---|---|---|
| 8,800| 4 | 63.15% | 10.01M | 8 | 6 |

Six business insights are documented in the Excel workbook, five of which are highlighted in this README.

### Overview

![Overview](images/dashboard.png)
General Dashboard View.

### Interactive Analysis

![Filtered view](images/dashboard_filtered.png)
Dashboard view with region filter applied.

## Table of Contents

- [Project Overview](#1-project-overview)
- [Dashboard Preview](#2-dashboard-preview)
- [Business Problem](#3-business-problem)
- [Business Objectives](#4-business-objectives)
- [Solution & Deliverables](#5-solution--deliverables)
- [Key Insights & Recommendations](#6-key-insights--recommendations)
- [Business Value](#7-business-value)
- [Dataset](#8-dataset)
- [Tools & Technologies](#9-tools--technologies)
- [Methodology](#10-methodology)
- [KPI Definitions](#11-kpi-definitions)
- [Limitations & Assumptions](#12-limitations--assumptions)
- [Repository Structure](#13-repository-structure)
- [How to Use](#14-how-to-use)
- [Future Improvements](#15-future-improvements)
- [About the Author & Contact](#16-about-the-author--contact)

## 3. Business Problem

When sales departments need to handle high volumes of opportunities across multiple regions and product lines, decentralized CRM data obscure actual sales performance.

Without a clear view into conversion performance issues, revenue concentration, and individual agent performance, managers face significant risks, for example, overreliance on a small number of top performers or products, misallocating coaching resources, and failing to spot declining win rates early.

## 4. Business Objectives

Applied to a live commercial operation, this dashboard solution aims to achieve the following objectives:

**Enhance Visibility & Decision-Making:** Help sales managers monitor performance and make informed decisions using interactive dashboards.

**Evaluate Multi-Dimensional Performance:** Assess revenue and win rate performance across granular segments including individual agents, teams, products, product series, and geographic regions to uncover hidden disparities and top-performing drivers.

**Standardize & Track Core KPIs:** Establish a centralized framework for monitoring critical metrics such as conversion rates and average deal size.

**Assess Sales Pipeline Performance:** Evaluate the distribution of opportunities across sales stages, identify potential areas for further investigation, and support sales pipeline management.

## 5. Solution & Deliverables

| Deliverable | Functionality | Business Application |
|---|---|---|
| **Consolidated Dataset** | Integrates, cleans and standardizes raw records from disconnected sources | Creates a single source file that provides a reliable foundation |
| **Data Quality Report** | Audits the raw database to detect and document anomalies, missing values, duplicates, detailing how each issue was addressed | Builds trust in the final metrics |
| **KPI Report** | Calculates and benchmarks core performance metrics, such as win rates, total revenue, average deal size, across standardized dimensions like agents, teams, and product series | Helps to evaluate performance and identify underperforming segments |
| **Interactive Dashboard** | Connects dynamic pivot tables, charts, and slicers to the consolidated dataset, allowing users to filter and examine results without altering underlying formulas | Empowers sales managers to find answers during pipeline reviews, comparing regions, products and spotting revenue concentration risks |
| **Business Insights Report** | Synthesizes information derived from the dashboard into actionable insights and recommendations | Bridges the gap between raw analytics and execution |

## 6. Key Insights & Recommendations

### Insight 01 — Product Revenue Concentration

- **Finding:** Revenue is concentrated in a small number of products.
- **Evidence:** The top three products account for 83.52% of won revenue.
- **Business Implication:** Revenue may be vulnerable to changes in demand for these products.
- **Recommendation:** Monitor product demand and evaluate diversification opportunities.

### Insight 02 — GTK 500 Geographic Expansion Opportunity

- **Finding:** Despite having the lowest sales volume, GTK 500 generates substantial revenue per won opportunity. All successful sales of this product occurred in the West region.
- **Evidence:** GTK 500 generated 400,612 from 15 won opportunities, compared with 499,263 from 915 won opportunities for GTX Basic. Only three opportunities were recorded outside the West region, none of which were won.
- **Business Implication:** The limited commercial activity outside the West region suggests a potential opportunity for geographic expansion.
- **Recommendation:** Investigate the factors limiting sales in other regions and conduct a targeted pilot campaign to assess demand for GTK 500.
- **Limitation:** The limited number of opportunities outside the West region prevents reliable conclusions about demand in other regions.

### Insight 03 — Sales Agent Performance

- **Finding:** The West region leads in both won revenue and win rate, although conversion rates are relatively similar across all three regions.
- **Evidence:**  West generated 3,568,647 in revenue with a win rate of 63.94%, compared with Central's 62.56% and East's 63.02%. However, East achieved the highest average deal value of 2,639.28.

- **Business Implication:** West demonstrates strong overall sales performance, while East's higher average deal value suggests potential differences in customer or product mix.

- **Recommendation:**  Compare regional sales practices, product portfolios, and opportunity allocation to identify potential improvements that can be replicated across regions.

### Insight 04 — Sales Agent Performance

- **Finding:** Sales agent with the highest win rates are not necessarily those who generate the most revenue.

- **Evidence:** The top revenue agent generated 1,153,214 with a win rate of 63.11% and 553 closed opportunities. The top win rate agent generated 272,111 with a win rate of 70.39% from 152 closed opportunities.

- **Business Implication:** Revenue performance depends on opportunity volume, conversion rates, and average deal value rather than conversion efficiency alone.

- **Recommendation:** Evaluate sales agents using a combination of won revenue, win rate, opportunity volume, and average deal value. Investigate differences in product mix and opportunity allocation.

### Insight 05 — Quarterly Revenue Patterns

- **Finding:** Monthly revenue increased progressively throughout Q2, Q3, and Q4 of 2017.
- **Evidence:** April, July, and October recorded the lowest revenue within their respective quarters, while June, September, and December recorded the highest.
- **Business Implication:** The observed pattern suggests a concentration of sales revenue toward the end of each quarter, which may contribute to fluctuations in revenue generation and operational workload.
- **Recommendation:** Investigate whether quarterly sales targets, incentive structures, or customer purchasing cycles contribute to this pattern.
- **Limitation:** The available data covers a single year, preventing confirmation of recurring seasonal patterns.

## 7. Business Value

**Faster, Evidence-Based Decisions:** Standardized KPIs and interactive visualizations provide managers with a clear view of sales performance, supporting timely and informed decision-making.

**Reduced Manual Reporting Effort:** Consolidating disconnected CRM, product, and sales team records reduces the need for repetitive manual data preparation and reporting.

**Improved Data Quality & Consistency:** Documented validation and transformation processes establish a more consistent and reliable analytical dataset.

**Commercial Opportunity Identification:** Performance analysis helps identify business segments, revenue patterns, and potential growth opportunities that warrant further investigation.

**Standardized Performance Measurement:** Consistent KPI definitions enable meaningful comparisons across products, sales agents, teams, and regions.

## 8. Dataset

- **Source:** [CRM Sales Opportunities — Maven Analytics](https://mavenanalytics.io/data-playground/crm-sales-opportunities)
- **Original Source:** data.world.
- **Description:** The dataset contains CRM records of sales opportunities for a company selling computer hardware, enabling sales performance analysis across regions, sales teams, products, and customer accounts.
- **Data Type:** Simulated data.
- **Time Period:** 2017 (based on recorded opportunity closing dates).
- **Records:** 8,800 opportunities analyzed.
- **Granularity:** Each row in the sales_pipeline table represents a single sales opportunity.
- **License:** Public Domain (as stated by Maven Analytics).

**Dataset Structure:**

| Table | Table Type | Description | Granularity | Records | Key |
|---|---|---|---|---|---|
| `sales_pipeline` | Fact | Contains sales opportunity records, including deal stages, engagement dates, closing dates, and deal values. | One sales opportunity | 8,800 | opportunity_id |
| `accounts` | Dimension | Provides information about customer accounts and company characteristics. | One company account | 85 | account |
| `products` | Dimension | Stores product information, including product series and sales prices. | One product | 7 | product |
| `sales_teams` | Dimension | Contains information about sales agents, managers, and regional offices. | One sales agent | 35 | sales_agent |
| `data_dictionary` | Metadata | Defines the fields used across the different data sources. | One field definition | 21 | N/A |

**Data Relationships:**

| Main Table |Related Table | Join Key | Logical Relationship |
|---|---|---|---|
`sales_pipeline` | `accounts` | account | Many-to-One |
`sales_pipeline` | `products` | product | Many-to-One |
`sales_pipeline` | `sales_teams` | sales_agent |Many-to-One |

The source tables follow logical many-to-one relationships. In the Excel implementation, these tables were consolidated into a single analytical dataset using Power Query.

## 9. Tools & Technologies

| Tool/Feature | Purpose | Techniques Applied |
|---|---|---|
| Microsoft Excel | Primary environment for data analysis, reporting, and dashboard development. | Excel tables, workbook organization, conditional and custom formatting, data analysis. |
| Power Query | Data extraction, cleaning, transformation, and integration. | CSV import, data profiling, data type conversion, value replacement, query referencing, Left Outer Joins, M expressions, data quality assessment, data integrity validation, data standardization. |
| PivotTables | Aggregation and multidimensional analysis. | `SUM`, `COUNT`, `AVERAGE`, grouping, sorting, value filters, performance comparison, top N filtering. |
| PivotCharts | Visualization of sales performance. | Line charts, bar charts, column charts, dynamic rankings, time-series visualization. |
| Excel Formulas | Dynamic KPI calculation and reporting. | `GETPIVOTDATA`, `IFERROR`, cell references, ratio calculations, dynamic KPI calculations. |
| Slicers | Interactive exploration of sales performance. | Multidimensional filtering, report connections, synchronized filtering across PivotTables. |
| Excel Shapes & Text Boxes | Dashboard design. | Cell-linked text boxes, dynamic KPI cards, object grouping, dashboard layout. |

## 10. Methodology

### 10.1. Business Understanding

#### Business Understanding

The initial stage focused on defining the analytical scope, business objectives, and key questions before working with the dataset.

The available CRM data provided an opportunity to evaluate sales performance during 2017. However, information distributed across separate tables made it difficult to monitor revenue, assess opportunity status, calculate consistent KPIs, and compare performance across different business dimensions.

Regions, sales teams, sales agents, products, and product series were identified as relevant analytical dimensions. Consolidating these data sources into a single analytical dataset was selected as an approach to facilitate multidimensional analysis and support business decision-making.

#### Data Collection

The four source CSV files and the data dictionary were imported into Microsoft Excel using Power Query. Individual queries and worksheets were created for each source, preserving the original files and establishing a reproducible workflow.

The data dictionary was reviewed to understand field definitions, data structures, and potential relationships between tables. An initial assessment was conducted to determine whether the available information could support the established business objectives.

### 10.2. Data Preparation

#### Data Quality Assessment

Data profiling was performed to evaluate data types, missing values, key uniqueness, numerical consistency, and date validity across the source tables.

Missing values were assessed according to their business context rather than automatically removed or replaced. Duplicate detection and key uniqueness checks were conducted to prevent inaccurate opportunity counts and potential record duplication during data integration.

A custom validation column was created to verify that closing dates were not earlier than engagement dates when both values were available.

The main data quality findings and validation results are summarized below:

| Validation / Finding | Result / Action Taken |
|---|---|
| Record count | 8,800 sales opportunities. |
| Key uniqueness | 8,800 distinct opportunity IDs. |
| Missing account information | 1,425 opportunities without an assigned account. |
| Date consistency | No closing dates earlier than engagement dates were identified among records containing both dates. |
| Numerical consistency | The minimum recorded closing value was zero. No negative amounts were identified. |
| Dimension key uniqueness | Unique keys were identified across the reference tables. |
| Referential integrity | A product naming inconsistency between `GTXPro` and `GTX Pro` was identified during data integration. |
| Documentation | A dedicated `data_quality` worksheet was created to document findings and corrective actions. |

#### Data Cleaning & Transformation

Power Query was used to standardize data types, resolve inconsistencies, and prepare the source tables for integration while preserving their business meaning.

Product names were standardized by replacing `GTXPro` with `GTX Pro` to ensure consistency between the sales pipeline and product reference table. A sector naming inconsistency was also corrected in the accounts table.

Missing values were handled according to the following business rules:

| Data Quality Issue | Action Taken | Rationale |
|---|---|---|
| Missing account information | Preserved missing values. | Opportunities without assigned accounts remain valid commercial records. |
| Missing engagement dates | Preserved missing values. | Prospecting opportunities may not have reached the engagement stage. |
| Missing closing dates | Preserved missing values. | Open opportunities have not reached a final outcome. |
| Missing closing values | Preserved missing values. | The final deal value of open opportunities has not yet been determined. |
| Zero closing values in lost opportunities | Preserved zero values. | Lost opportunities did not generate revenue. |
| Missing `subsidiary_of` values | Preserved missing values. | Parent company information could not be established from the available data. |
| Opportunity ID uniqueness | Retained all opportunity records. | No duplicate opportunity IDs were identified. |

This approach prevented unnecessary data loss and maintained the distinction between missing information and actual zero values.

#### Data Integration & Modeling

A reference query was created from `sales_pipeline` and merged with the `products`, `sales_teams`, and `accounts` tables using Left Outer Joins in Power Query.

The corresponding join keys were `product`, `sales_agent`, and `account`.

Left Outer Joins were selected to preserve all sales opportunities, including those without matching account information. An Inner Join with the accounts table would have excluded opportunities without assigned accounts, potentially affecting the completeness of the analysis.

The integration process resulted in a consolidated analytical dataset named `sales_analysis`, containing 8,800 rows and 19 columns.

Row counts and source table key uniqueness were checked to verify data integrity and preserve the original opportunity-level granularity.

### 10.3. Analysis & Solution Development

#### Exploratory Data Analysis

PivotTables were created from the consolidated `sales_analysis` dataset to explore sales performance across multiple business dimensions.

The analysis focused on revenue distribution, sales volume, agent performance, regional differences, product performance, monthly revenue patterns, opportunity status, and customer sectors.

Aggregation, grouping, sorting, and filtering techniques were applied to identify performance differences, revenue concentration, temporal patterns, and potential areas for further business investigation.

#### KPI Development

Eight standardized KPIs were defined to translate business objectives into quantifiable performance indicators.

PivotTables and Excel formulas, including `GETPIVOTDATA` and `IFERROR`, were used to calculate metrics and enable dynamic reporting based on user-selected filters.

Particular attention was given to the following calculation principles:

- **Won Revenue:** Only closing values associated with won opportunities were included in revenue calculations.
- **Win Rate:** Won opportunities were divided by the total number of closed opportunities. Open opportunities were excluded because they had not yet reached a final outcome.

These definitions established a consistent framework for evaluating sales performance across different business dimensions.

#### Data Visualization

An interactive sales performance dashboard was developed using PivotCharts, KPI cards, and slicers.

Visualization types were selected according to their analytical purpose:

- Line charts to display monthly revenue trends.
- Horizontal bar charts to compare categories and present sales agent rankings.
- Column charts to compare regional revenue performance.
- KPI cards to communicate key performance indicators.
- Slicers to enable interactive exploration across business dimensions.

The dashboard incorporated four dynamic KPI cards, five charts, and four slicers. A consistent visual layout and synchronized filtering were implemented to improve usability and facilitate performance comparisons.

### 10.4. Validation & Business Communication

#### Validation & Testing

Manual validation and functional testing were conducted to assess data integrity, calculation accuracy, and dashboard behavior.

KPI results were cross-checked against the underlying PivotTables. Slicer connections were tested to verify that the corresponding charts and KPI cards responded to user selections.

The dynamic Top 5 sales agent ranking was also tested under different filtering conditions.

These checks helped verify reporting consistency and confirm that the dashboard operated as intended.

#### Insights & Recommendations

The analytical results were translated into six structured business insights supported by quantitative evidence.

Each insight was documented using the following framework:

- **Finding:** Identification of a relevant analytical observation.
- **Evidence:** Quantitative information supporting the finding.
- **Business Implication:** Explanation of its potential business relevance.
- **Recommendation:** Proposed actions or areas for further investigation.
- **Limitation:** Recognition of data constraints and unverified assumptions.

This approach connected analytical findings with potential business actions while distinguishing observed results from hypotheses requiring further validation.

## 11. KPI Definitions

The following KPIs were defined to establish a consistent framework for measuring sales performance across different business dimensions. All metrics are calculated at the opportunity level.

| KPI | Definition | Calculation | Business Purpose |
|---|---|---|---|
| Total Opportunities | Total number of sales opportunities recorded in the CRM, regardless of their current stage. | Count of `opportunity_id`. | Assess overall sales pipeline volume and commercial activity. |
| Won Opportunities | Number of opportunities successfully closed as sales. | Count of opportunities where `deal_stage = Won`. | Evaluate successful sales outcomes across business dimensions. |
| Lost Opportunities | Number of opportunities closed without a successful sale. | Count of opportunities where `deal_stage = Lost`. | Monitor unsuccessful sales outcomes and identify areas requiring further investigation. |
| Open Opportunities | Number of opportunities that have not yet reached a final outcome. | Prospecting Opportunities + Engaging Opportunities. | Assess the active sales pipeline and support sales follow-up planning. |
| Closed Opportunities | Number of opportunities that have reached a final outcome, whether successful or unsuccessful. | Won Opportunities + Lost Opportunities. | Measure completed sales activity and establish the basis for conversion analysis. |
| Won Revenue | Total recorded sales value generated by successfully closed opportunities. | Sum of `close_value` where `deal_stage = Won`. | Evaluate revenue performance and identify the main revenue-generating business segments. |
| Win Rate | Percentage of closed opportunities that resulted in a successful sale. | (Won Opportunities / Closed Opportunities) × 100. | Assess sales conversion effectiveness and compare performance across business dimensions. |
| Average Deal Value | Average recorded sales value per successfully closed opportunity. | Won Revenue / Won Opportunities. | Evaluate the average revenue generated per successful sale and identify differences across products, agents, and regions. |

### Calculation Principles

- Open opportunities are excluded from the Win Rate calculation because they have not yet reached a final outcome.
- Only won opportunities are included in Won Revenue and Average Deal Value calculations.
- Missing closing values are not interpreted as zero revenue.
- Revenue is calculated using actual recorded closing values rather than product catalog prices or customer company revenue.
- When the denominator is zero, the Excel implementation displays zero for reporting purposes, although the corresponding ratio is mathematically undefined.
- KPIs respond dynamically to the applicable dashboard filters, enabling consistent performance comparisons across business dimensions.

## 12. Limitations & Assumptions

The following limitations and assumptions define the analytical scope of the project and provide context for interpreting its results.

### 12.1. Data Limitations

| Limitation | Impact on Analysis |
|---|---|
| Simulated Dataset | The dataset represents a simulated business environment. Therefore, the findings demonstrate analytical capabilities but cannot be directly generalized to real-world business operations. |
| Limited Historical Coverage | The available sales data covers a single year (2017), preventing year-over-year comparisons, long-term trend analysis, and the validation of recurring seasonal patterns. |
| Missing Account Information | A total of 1,425 opportunities lack assigned account information, limiting the completeness of performance analysis by customer account, sector, and other company characteristics. |
| Absence of Cost Data | The dataset does not contain product costs or operational expenses, preventing the calculation of profit margins and profitability across business dimensions. |
| Lack of Sales Targets | No sales targets or performance benchmarks are provided, preventing the assessment of target achievement and performance against established business objectives. |
| Lack of Opportunity History | The dataset does not provide historical records of deal stage transitions, product changes, or opportunity modifications, preventing the reconstruction of the complete sales lifecycle. |
| Lack of Loss Reasons | No information is provided regarding the reasons behind lost opportunities, limiting the ability to identify underlying causes and develop targeted corrective actions. |
| Lack of Resource Allocation Data | Information regarding working hours, operational resources, and opportunity allocation criteria is unavailable, preventing a comprehensive assessment of operational efficiency and sales productivity. |

### 12.2. Analytical Limitations

| Limitation | Impact on Analysis |
|---|---|
| Descriptive Analysis | The analysis identifies patterns, distributions, and performance differences but does not establish causal relationships between business variables. |
| No Predictive Modeling | The solution focuses on evaluating recorded sales performance rather than forecasting future revenue, estimating deal closure probabilities, or predicting commercial outcomes. |
| Small Sample Sizes | Results from business segments with relatively few observations should be interpreted with caution, as individual opportunities may disproportionately influence performance indicators. |
| Static Data Source | The dashboard provides interactive exploration of an existing dataset but is not connected to a live CRM system and does not provide real-time monitoring. |
| Aggregated Performance Comparisons | Performance comparisons are based on aggregated metrics without controlling for differences in product mix, customer characteristics, or opportunity complexity. Therefore, they should not be interpreted as direct measures of individual competence or operational efficiency. |

### 12.3. Assumptions

| Assumption | Description / Rationale |
|---|---|
| Opportunity-Level Granularity | Each unique `opportunity_id` is treated as a distinct sales opportunity for aggregation, reporting, and KPI calculations. |
| Deal Stage Interpretation | Won and Lost are treated as final commercial outcomes, while Prospecting and Engaging are classified as open opportunities. |
| Closing Value Interpretation | The `close_value` associated with won opportunities is treated as recorded sales revenue for analytical purposes, rather than profit or collected cash. |
| Missing Value Interpretation | Missing engagement dates, closing dates, and closing values are interpreted according to the corresponding deal stage. Missing information is not automatically treated as zero. |
| Zero-Value Interpretation | A closing value of zero associated with a lost opportunity is interpreted as the absence of revenue generated by that opportunity. |
| Temporal Attribution | Sales revenue is attributed to the period corresponding to `close_date`, establishing a consistent basis for time-based performance analysis. |
| Source Data Reliability | Source records are assumed to be sufficiently reliable for descriptive analysis following the documented data quality checks. These checks do not independently verify the accuracy of the original business records. |
| Reference Table Attribution | Product, sales agent, regional, and customer attributes are assigned to opportunities using the available reference tables, without assuming that these attributes necessarily reflect their historical values at the time of each transaction. |

## 13. Repository Structure

```text
crm-sales-analytics/
│
├── data/
│   └── raw/
│       ├── accounts.csv
│       ├── data_dictionary.csv
│       ├── products.csv
│       ├── sales_pipeline.csv
│       └── sales_teams.csv
│
├── excel/
│   └── CRM_Sales_Analysis.xlsx
│
├── images/
│   ├── dashboard.png
│   └── dashboard_filtered.png
│
└── README.md
```

- **`data/raw/`:** Contains the original source files and data dictionary, preserved without modifications to support data traceability and reproducibility.

- **`excel/`:** Contains the complete Excel analytical solution, including Power Query transformations, the consolidated dataset, data quality documentation, PivotTables, KPI calculations, the interactive dashboard, and business insights.

- **`images/`:** Contains dashboard screenshots used throughout the project documentation to demonstrate the visual design and interactive filtering capabilities.

- **`README.md`:** Provides comprehensive project documentation, including business objectives, methodology, analytical findings, limitations, and usage instructions.

## 14. How to Use

### Requirements

- Microsoft Excel for Windows (Microsoft 365 or Excel 2021 recommended).
- Power Query support for data transformation and refresh operations.
- All original CSV files included in the `data/raw/` directory.
- No additional software or programming knowledge is required for basic dashboard exploration.

### Setup

1. Download or clone the GitHub repository.
2. If downloaded as a ZIP file, extract its contents to a local directory.
3. Preserve the original repository folder structure.
4. Navigate to the `excel/` directory.
5. Open the `CRM_Sales_Analysis.xlsx` workbook using Microsoft Excel.

### Usage

The workbook contains several worksheets designed for different analytical and reporting purposes.

| Worksheet | Purpose |
|---|---|
| `sales_pipeline` | Review the source sales opportunity records. |
| `accounts` | Explore customer account information. |
| `products` | Review product information and catalog prices. |
| `sales_teams` | Explore sales agents, managers, and regional assignments. |
| `data_dictionary` | Review field definitions and dataset documentation. |
| `data_quality` | Review identified data quality issues and the actions taken to address them. |
| `sales_analysis` | Explore the consolidated analytical dataset. |
| `analysis` | Review PivotTables, aggregated results, and KPI calculations. |
| `dashboard` | Explore sales performance through interactive visualizations and KPIs. |
| `insights` | Review analytical findings, business implications, recommendations, and limitations. |

#### Dashboard Exploration

1. Navigate to the `dashboard` worksheet.
2. Review the main sales performance indicators.
3. Use the Region, Sector, Manager, and Product slicers to explore specific business segments.
4. Apply individual or combined filters to compare sales performance.
5. Clear the slicer filters to restore the overall view.
6. Navigate to the `insights` worksheet to review the main business findings and recommendations.

The dashboard can be explored using the data already stored in the workbook without refreshing the original data connections.

### Data Refresh

The workbook uses Power Query to import, clean, transform, and consolidate the original CSV files.

Since the source connections may contain local file paths, users may need to update these paths before refreshing the dataset on a different computer.

#### Configuring Data Sources

1. Open the workbook in Microsoft Excel.
2. Navigate to **Data > Get Data > Data Source Settings**.
3. Select the corresponding CSV data source.
4. Click **Change Source**.
5. Select the corresponding file within the local `data/raw/` directory.
6. Repeat the process for each applicable CSV data source.

#### Refreshing the Analysis

1. Navigate to the **Data** tab.
2. Select **Refresh All**.
3. Wait until the Power Query transformations and data connections have finished updating.
4. Refresh the PivotTables again if necessary.
5. Verify that the consolidated dataset, KPI calculations, and dashboard visualizations reflect the updated information.

#### Data Compatibility

When replacing the original CSV files with updated datasets, maintain the expected file structure, column names, data types, and relationships between tables.

Changes to the source schema may require adjustments to the existing Power Query transformations.

The current implementation supports manual data refresh and is not connected to a live CRM system.

#### Reproducibility Validation

The workbook was tested by relocating the complete repository to a different local directory, reconfiguring the Power Query source connections, and refreshing the analysis.

The refresh process was completed successfully, preserving the expected analytical results and dashboard functionality.

This validation confirms that the existing data transformation and reporting workflow can be reproduced from a different local directory without rebuilding the analytical solution.

## 15. Future Improvements

The current Excel implementation establishes a foundation for sales performance analysis. The following improvements are proposed to enhance the scalability, maintainability, automation, and analytical capabilities of the solution.

| Improvement | Purpose | Expected Benefit |
|---|---|---|
| SQL Integration | Implement a relational database using PostgreSQL to manage, integrate, transform, and query sales data. | Improved scalability, centralized data management, data integrity, and reusable analytical queries. |
| Power BI Dashboard | Develop an interactive business intelligence solution using dimensional modeling, Power Query, and DAX measures. | Enhanced analytical capabilities, improved data exploration, and broader reporting and distribution options. |
| Automated Data Refresh | Implement automated data ingestion and scheduled refresh processes using compatible data sources and services. | Reduced manual intervention, lower reporting maintenance effort, and more timely access to updated business information. |
| Parameterized Data Source Paths | Centralize source file locations using Power Query parameters instead of individually configured file paths. | Simplified configuration, improved portability, and reduced maintenance when relocating the project. |
| Advanced Sales Analytics | Extend the analysis to include sales cycle duration, customer segmentation, pipeline performance, and forecasting when sufficient historical data becomes available. | Deeper commercial insights, improved sales planning, and stronger support for strategic decision-making. |

These improvements represent potential future development stages and are not part of the current Excel implementation.

## 16. About the Author & Contact

I am a data analytics professional focused on transforming raw, fragmented data into reliable, structured, and actionable business information. I combine data preparation, quality assessment, performance analysis, and interactive reporting to develop practical solutions tailored to business needs, with a strong commitment to quality, accuracy, and continuous professional development.

I help businesses improve data quality and consistency, reduce manual reporting efforts, standardize performance measurement, and identify opportunities for growth. Through consolidated datasets, data quality assessments, KPI reports, interactive dashboards, and actionable business insights, I aim to empower organizations to make faster, evidence-based decisions and gain greater visibility into their operations.

**Spending too much time preparing reports instead of making decisions? Let's work together to simplify your reporting processes and make your data work for your business.**

I am available for freelance projects, professional collaborations, and Data Analytics & Business Intelligence opportunities.

### Contact

- **LinkedIn:** [Connect with me](https://www.linkedin.com/in/diego-ballesteros-44b606392)
- **GitHub:** [Explore my projects](https://github.com/diegoalejandro007)
- **Email:** diego.ballesteros.analytics@gmail.com
