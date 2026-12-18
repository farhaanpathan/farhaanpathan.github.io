---
layout: default
title: OM 621 - Transportation Cost Estimation & Forecasting
---

# OM 621: Transportation Cost Estimation and Forecasting at Qualcomm

## Executive Summary
This repository brings together my work across OM 621 Assignments 1 to 3 for a Transportation Cost Estimation and Forecasting case centered on Qualcomm, a San Diego-based technology company. Instead of keeping problem framing, data analysis, and dashboard design separate, I approached the assignments by combining three parts:

* **Storytelling Narratives**: Defined the business problem around billing lag between shipments and invoices, identified what the Director of Supply Chain and logistics and finance leaders need, and put together a 3-minute story and 7-point storyboard to walk through the issue and solution.
* **Python Notebook Analysis (`notebook/Assignment_2.ipynb`)**: Explored `tr_data_22_24.csv` (2022–2024 shipping and invoice transactions) using `pandas` and `plotnine`, handled missing values carefully, created a delay variable from shipping and invoice dates, compared billing lags by region and transportation mode, and grouped noisy daily totals into monthly small-multiples time series.
* **Power BI Dashboard (`pbi/OM621 Assignment 3 Dashboard.pbix`)**: Connected `tr_data_22_24.csv`, `site_data.csv`, and `division_data.csv`, added a Delay calculation, and built a four-page report (Overview, Delay Analysis, Cost Forecasting, and Data, Terms, and Definitions) to support cost tracking, delay review, and budget forecasting.

---

## Repository Structure
* `data/` : Source files (`tr_data_22_24.csv`, `site_data.csv`, and `division_data.csv`).
* `notebook/` : Jupyter notebook (`Assignment_2.ipynb`) with data preparation, exploratory analysis, and plotnine charts.
* `plots/` : Exported chart images from the Python analysis (q2_site_tasks.png, q2_site_by_region.png, q2_transport_modes.png, q3_delay_histogram.png, q3_delay_vs_amount.png, q4_delay_by_mode.png, q5_initial_daily.png, and monthly time-series charts).
* `pbi/` : Power BI dashboard file (`OM621 Assignment 3 Dashboard.pbix`).
* `README.md` : Project overview, Assignment 1 narrative and storyboard, and main takeaways from the assignments.

---

## Overview of Assignments & Key Findings / Accomplishments

### Assignments Overview
1. **Assignment 1 : Problem Framing, Audience & Storyboarding**: Outlined the Who, What, and How for Qualcomm, listed three steps to learn more from the audience (reviewing existing transportation and financial reports, and speaking with logistics, finance, and analytics teammates), identified relevant data fields based on IBM cost-comparison and freight-accrual references, wrote a 3-minute story, built a 7-point storyboard, and defined what a successful solution looks like.
2. **Assignment 2 : Exploratory Data Analysis & plotnine Visualizations**: Worked with 208,799 rows in `tr_data_22_24.csv` from 2022 to 2024, tracked missing values in division, site, and mode without dropping rows blindly, converted shipping_date and invoice_date to datetime values to calculate delay, and created refined plotnine charts covering sites, regions, transportation modes, delay distributions, invoice amounts versus delay, and monthly trends.
3. **Assignment 3 : Interactive Power BI Reporting & Forecasting**: Joined shipment/invoice records with `division_data.csv` and `site_data.csv`, calculated Delay in days, and structured the report across Overview, Delay Analysis, Cost Forecasting, and Data, Terms, and Definitions so stakeholders can filter and review spend, billing delays, and seasonal patterns.

### Key Findings & Accomplishments
* **Site and Mode Concentration**: Site US77 has the highest transportation task count at 113,989, well ahead of US62 (37,900), CH22 (18,298), TH2E (18,086), and NL6F (12,276), and stays first across `AMER`, `APAC`, and `EMEA`. Ground freight accounts for the largest share of tasks, led by less_truck_load (41,413) and truck_load (41,175).
* **Right-Skewed Invoicing Delays**: Across `AMER`, `APAC`, and `EMEA`, billing delays are right-skewed with roughly a 20.6-day mean, a 12-day median, a 27-day 75th percentile, and outliers reaching 120 days.
* **Differences Across Transportation Modes**: Parcel and expedited air shipments tend to be invoiced within a few days, while truck and LTL shipments usually take a few weeks. Container and ocean shipments take longer and vary more, full container averages around 31 days, and less-than-container has a median near 60 days with outliers up to 120 days. This can leave incurred costs unbilled when monthly financial reports are reviewed.
* **Monthly Small-Multiples Time Series**: Daily invoice totals jump around too much to read clearly, so grouping into monthly series and faceting by transportation mode with free y-scales makes seasonal patterns and trends much easier to see for budgeting.

---

## OM 621 Assignment 1: 3-Minute Story & Storyboard

### Audience, Problem & Data Needed
* **Who**: Qualcomm (San Diego, CA). Primary audience: Director of Supply Chain; secondary audience: logistics and finance leaders.
* **What & How**: Delays between shipping and receiving invoices make it harder to see full transportation costs and plan budgets. Combining shipment and invoice data in a dashboard with forecasting helps highlight uninvoiced costs, break down expenses by division, mode, and time period, and project future spending.
* **Getting to Know the Audience**: First, interview the Director of Supply Chain about current cost visibility, budgeting roadblocks, forecast horizons, and key cost areas; Second, review current transportation and financial reports to find gaps; Lastly, talk with logistics, finance, and analytics stakeholders involved in shipping and budgeting.
* **Data Elements Needed (IBM Freight Accrual & Cost Comparison)**: Shipment ID, shipment and delivery dates, origin and destination, division/business unit/internal or external status, mode, carrier, service type, route, accrued/estimated/linehaul/fuel/accessorial/total costs, invoice number/date/status/amount, days between shipment and invoicing, historical monthly or quarterly costs and volumes, and weight, distance, or package counts.

### 3-Minute Story
Imagine tracking transportation activity across Qualcomm while invoices do not arrive until weeks or even months after a shipment goes out. That gap makes it tough for the Director of Supply Chain to see the full cost picture across divisions, modes, and carriers, complicates future budgeting, and leaves additional expenses piling up before they show up on an invoice.

To get a clearer view, I combined shipment and invoice details such as shipping dates, invoice dates, estimated and shipment costs, divisions, transportation modes, and carriers to measure how long invoicing takes and see where costs and delays are concentrated across divisions, modes, carriers, internal versus external shipments, and time periods.

From there, I looked at historical trends, compared them against existing forecasting methods, and brought the findings into a visual dashboard showing current costs, estimated uninvoiced costs, breakdowns, and future forecasts so the Director of Supply Chain and other leaders can make faster, better-informed budget decisions.

### Storyboard (7-Point Sequence)
1. **The Problem**: Late invoices after shipment create visibility gaps in transportation costs and make budgeting harder.
2. **The Visibility Gap**: Shows the time gap between the shipping date and the invoice receipt date.
3. **Where Are the Costs Coming From?**: Compares transportation costs across divisions, transportation modes, carriers, and internal versus external shipments.
4. **What Has Been Incurred but Not Invoiced?**: Shows costs already incurred compared against costs that have been invoiced.
5. **How Are Costs Changing?**: Tracks quarterly and historical transportation cost trends and flags unusual spending shifts.
6. **What Will Future Costs Look Like?**: Compares past transportation costs against projected future expenses.
7. **What Does This Mean for the Business?**: Brings together a "See" summary of what happened, "Budget" inputs for the next quarter, and a "Plan" for decision-making.

## OM 621 Assignment 2: Exploratory Data Analysis & Visualizations

For Assignment 2, I dug into `tr_data_22_24.csv` (2022–2024 shipping and invoice records) in Python with pandas and plotnine to see where shipments were happening, how delays behaved, and what trends showed up over time:

* **Site & Region Volume:** I checked task counts across each site and region and saw that US77 had the highest volume, which helped me understand how activity was spread out.
* **Transportation Modes:** I looked at how often each mode was used, with ground options like less_truck_load and truck_load making up a big share of the shipments.
* **Billing Delay & Amounts:** I calculated the days between shipping and invoicing, checked how skewed the delays were, and plotted them against invoice amounts to see if bigger bills took longer.
* **Daily vs. Monthly Trends:** Since the day-to-day chart was really noisy, I grouped the data into a cleaner time series so the overall patterns were easier to spot.

### Site & Mode Charts

![Site Task Volume](./images/q2_site_tasks.png)
![Site Volume by Region](./images/q2_site_by_region.png)
![Transportation Modes](./images/q2_transport_modes.png)

### Delay & Invoice Charts

![Invoicing Delay Histogram](./images/q3_delay_histogram.png)
![Delay vs. Invoice Amount](./images/q3_delay_vs_amount.png)
![Delay by Transportation Mode](./images/q4_delay_by_mode.png)

### Time Series Charts

![Initial Daily Series](./images/q5_initial_daily.png)
![Invoice Time Series](./images/q5_invoice_timeseries.png)

## OM 621 Assignment 3: Power BI Dashboard & Forecasting

For Assignment 3, I brought the shipping, site, and division tables into Power BI to build a four-page dashboard for tracking costs, invoicing delays, and forecasts:

* **Data & Model Setup:** I loaded the CSV files into Power BI, cleaned up the headers and mode labels, linked the tables together, and added a whole-number Delay field (invoice_date - shipping_date) so I could measure billing lag consistently.
* **Overview & Delay Analysis:** I put together an overview view with slicers and built delay visuals, including error bars and small-multiple histograms, to see how billing lag behaves across sites, divisions, and modes.
* **Forecasting & Definitions:** I added a forecasting view to project transportation costs by mode and included a dedicated definitions page so anyone reviewing the report can check the terms and metrics used.

![Power BI Dashboard - Overview](./images/Overview.png)
![Power BI Dashboard - Delay Analysis](./images/Delay_Analysis.png)
![Power BI Dashboard - Cost Forecasting](./images/Cost_Forecasting.png)
![Power BI Dashboard - Data, Terms, and Definitions](./images/Data_Terms_and_Definitions.png)

**Repository:** [OM621-Projects Repository](https://github.com/farhaanpathan/OM621-Projects)