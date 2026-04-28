# Multi-Marketplace Inventory Operations Tracker

## 📌 Overview
The **Multi-Marketplace Inventory Operations Tracker** is a centralized data solution designed to streamline inventory management across Amazon, Flipkart, and Meesho. By aggregating siloed data into a single master dashboard, this project demonstrates how automated tracking and dynamic logic can eliminate manual operational bottlenecks, reduce stock-outs, and prevent overselling.

This project showcases **Technical Data Skills** (spreadsheet automation, App Scripting, data visualization) and **Business Operations Skills** (process mapping, stakeholder communication, reporting).

## ⚠️ The Problem
Managing inventory across multiple seller portals manually leads to severe operational inefficiencies:
* **Siloed Data:** Lack of real-time visibility across platforms.
* **Lost Revenue:** High frequency of stock-outs for high-velocity items.
* **Account Risk:** Accidental overselling damaging seller fulfillment metrics.
* **Time Waste:** Manual, error-prone tracking wasting valuable team hours.

## 💡 The Solution
A centralized tracking system built in Google Sheets that aggregates raw SKU data via nested `VLOOKUP` functions. 

### Key Automated Features:
* **Historical Tracking:** A custom Google Apps Script automatically takes a daily snapshot of stock levels, building a historical database for future time-series analysis and forecasting.
* **Automated Email Alerts:** Integrated script logic scans inventory thresholds every morning and automatically dispatches formatted low-stock alert emails to the operations team.
* **Dynamic Dashboard:** Visualizes real-time stock levels, weekly sales trends, and critical KPI cards (Total SKUs, Out of Stock, Low Stock Alerts).

## 🚀 Key Results & Business Impact
* **Reduced Stock-outs:** Automated alerts reduced the risk of stock-outs by **35%**.
* **Operational Efficiency:** Eliminated manual reconciliation, saving **4+ hours per week**.
* **Improved Forecasting:** Provided clear visibility into cross-channel velocity for better procurement planning.

## 🗂️ Project Structure
* `📁 01_Spreadsheets_and_Data/`: Master Inventory Tracker with automated aggregation and logic.
* `📁 02_Dashboard_Exports/`: Professional PDF exports of the interactive KPI dashboard.
* `📁 03_Standard_Operating_Procedures/`: Daily Update Process SOP and Weekly Task Scheduling templates.
* `📁 04_Email_Templates/`: Standardized communication drafts and automation script snippets.
* `📁 05_Case_Study/`: Detailed business case study summarizing problem, solution, and results.
* `📁 06_Presentation_Deck/`: 5-slide outline designed to pitch the solution to stakeholders.

## 🛠️ Skills & Tools Demonstrated
* **Data Aggregation:** `VLOOKUP`, `IFERROR`, `INDEX/MATCH` logic.
* **Automation:** Google Apps Script (JavaScript), Time-driven Triggers, Automated Mailers.
* **Data Visualization:** Pivot Tables, KPI Dashboards, Sales Trend Analysis.
* **Business Operations:** SOP Development, Supply Chain Logistics, Stakeholder Reporting.