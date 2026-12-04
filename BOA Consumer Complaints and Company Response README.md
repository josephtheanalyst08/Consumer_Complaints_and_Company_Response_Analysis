# Bank of America – Consumer Complaints and Company Response Analysis

## Project Overview

This project analyzes consumer complaints associated with Bank of America and examines how the company responds to those complaints. The objective is to turn complaint records into an interactive Power BI report that provides an overview of complaint volume, product and issue categories, response timeliness, and complaint trends over time.

The analysis uses consumer complaint data organized around complaint details, product and issue classifications, submission information, and company response records.

## Project Objectives

- Measure the total volume of consumer complaints.
- Examine complaints across products, sub-products, and reported issues.
- Understand how complaints are submitted.
- Analyze company responses to consumer complaints.
- Evaluate recorded timely responses and complaint forwarding intervals.
- Compare complaint activity with the same period in the previous year.
- Present the findings in an interactive report for easier exploration.

## Tools Used

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data cleaning and preparation |
| Microsoft Power BI | Data modeling, calculations, analysis, and dashboard development |

## Dashboard Overview

The Power BI report contains five pages:

### 1. Executive Complaint Overview

Provides a high-level view of complaint activity and key performance indicators. It includes total complaints, year-over-year comparisons, complaint distribution by product and state, and other summary metrics.

### 2. Product and Issue Analysis

Explores complaints across product, sub-product, and issue categories. It helps show which financial products and reported issues account for complaint activity.

### 3. Company Response Analysis

Examines how the company responds to complaints. It includes company response categories, public response information, and the status of complaints, including complaints marked as in progress.

### 4. Complaint Timeline Analysis

Examines complaint activity over time using submission dates and year-over-year comparisons. It also presents the average forwarding interval and its grouped day ranges.

### 5. KPI Definitions

Provides definitions and explanations for the key performance indicators used throughout the report, including total complaints, total products recorded, recorded timely response percentage, average forwarding interval, and complaints in progress.

## Methodology

### 1. Data Preparation – Excel

The consumer complaint dataset was prepared in Microsoft Excel before being imported into Power BI. The preparation stage focused on organizing the data and making it suitable for analysis.

### 2. Data Import and Modeling – Power BI

The prepared dataset was imported into Power BI as the `Consumer_Complaint_cleaned` table. The report uses the available complaint fields and date information to support the different analysis pages.

### 3. Data Analysis

Power BI measures and calculations were used to produce the report's key metrics, including:

- Total Complaints
- Total Products Recorded
- Recorded Timely Response %
- Average Forwarding Interval
- Total IN PROGRESS Complaints
- Year-over-year complaint and response indicators

### 4. Data Visualization

The results were presented using KPI cards, charts, tables, and slicers. The visualizations allow complaints to be explored by product, issue, state, submission channel, company response, and date.

### 5. Report Development

The report was organized into five pages to separate the executive overview, product and issue analysis, company response analysis, complaint timeline, and KPI definitions.

## Assumptions

- The records in the prepared dataset represent the consumer complaints available for the period covered by the source data.
- Each complaint is interpreted using the product, issue, submission, and response information recorded in the dataset.
- Timely response metrics are based on the response indicators available in the source data.
- Company response categories and public response values are interpreted as recorded in the dataset.
- Year-over-year comparisons use the date field and comparison logic implemented in the Power BI report.
- The average forwarding interval reflects the forwarding interval values available and the calculation used in the report.

## Limitations

- The analysis is limited to the fields and records available in the supplied consumer complaint dataset.
- The report reflects recorded complaint and response information and may not include events or updates not captured in the dataset.
- Missing or incomplete complaint details and response values may limit some breakdowns.
- The analysis describes complaint patterns and recorded company responses; it does not establish the reasons behind individual complaints or determine the quality of each resolution.
- Findings are limited to the time period represented in the source data and should not be interpreted as a real-time view of current complaint activity.

## Setup Instructions

1. Clone or download this repository.
2. Install Microsoft Power BI Desktop.
3. Open the `BOA Consumer Complaint and Company Response pbix file.pbix` file.
4. If Power BI prompts for a data source location, update the source path to the location of the prepared dataset.
5. Refresh the report to load the data.

## Project File

| File | Description |
|---|---|
| `BOA Consumer Complaint and Company Response pbix file.pbix` | Power BI report containing the consumer complaint and company response analysis |

## Conclusion

This project presents an interactive analysis of consumer complaints associated with Bank of America. By examining complaint volume, product and issue categories, submission channels, company responses, and complaint timelines, the report provides a structured view of consumer complaint activity and the company's recorded responses.
