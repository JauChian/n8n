# n8n Automation Workflows Collection

This collection of workflows represents my self-studied n8n automation practice. 
I built each workflow from scratch to learn how to automate real-world tasks such as 
data extraction, Google integrations, daily reports, and error handling.


---

## Overview

The workflows included in this repository cover a wide range of use cases:

- Daily automation tasks  
- Google Sheets and Google Drive integration  
- Email notifications and scheduled reports  
- Taiwan stock market data crawling  
- RSS feed tracking  
- Error detection and alerting  
- File conversion and content formatting  
- Conditional logic examples  
- AI-based document summarisation

---

# Workflow List

Below is the full list of workflows with brief descriptions.

---

## 1. Computer Repair Request Workflow  
**File:** `Computer Repair Request Workflow.json`  
Automates the handling of computer repair requests:
- Reads form data  
- Classifies severity  
- Sends immediate alerts for urgent requests  
- Sends a summary email for non-urgent requests  
- Builds an HTML repair report

---

## 2. AI Study Notes Merger — Google Docs to Summary  
**File:** `AI Study Notes Merger — Google Docs to Summary.json`  
Processes learning notes stored in Google Docs:
- Reads multiple documents  
- Extracts content  
- Produces a combined summary  
- Uploads or sends the final result

---

## 3. Bank of Taiwan Exchange Rate Crawler  
**File:** `Bank of Taiwan Exchange Rate Crawler.json`  
Scheduled workflow to fetch the latest exchange rates:
- Scrapes exchange rate data  
- Stores results  
- Sends updates or exports to Drive

---

## 4. Today News Update  
**File:** `Today News Update.json`  
Retrieves and sends daily news updates:
- Pulls news from selected sources  
- Formats content  
- Sends a daily digest via email or messaging tools

---

## 5. RSS Feed – Business Weekly Article Subscription  
**File:** `RSS Feed – Business Weekly Article Subscription.json`  
Monitors RSS feeds for new Business Weekly articles:
- Detects new posts  
- Extracts metadata  
- Sends to email, Telegram, or Google Sheets

---

## 6. Error Handling Workflow  
**File:** `Error Handling Workflow.json`  
Handles workflow execution errors:
- Captures failed executions  
- Logs details  
- Sends error alerts to prevent silent failures

---

## 7. Error Trigger Workflow  
**File:** `Error Trigger Workflow.json`  
Demonstrates how to trigger alerts on workflow failure:
- Monitors execution  
- Sends automated notifications for debugging

---

## 8. Conditions (If / Switch)  
**File:** `Conditions (if, switch).json`  
Demonstrates conditional logic in n8n:
- Includes If, Switch, and multiple-branch logic examples  
- Useful as learning reference

---

## 9. Edit Fields  
**File:** `Edit Fields.json`  
Shows how to restructure or clean data fields:
- Rename fields  
- Map fields  
- Prepare data for APIs or spreadsheets

---

## 10. Convert to File  
**File:** `Convert to File.json`  
Converts text or structured data into downloadable files:
- Generates PDF, CSV, or text files  
- Uploads or emails the output

---

## 11. Notes to Google Sheets Workflow  
**File:** `Notes to Google Sheets Workflow.json`  
Pushes notes or text content into Google Sheets:
- Parses input  
- Appends rows to a spreadsheet  
- Includes timestamp formatting

---

## 12. Export Taiwan Stock Market Data to Drive  
**File:** `Export Taiwan Stock Market Data to Drive.json`  
Gathers and exports Taiwan stock market data:
- Fetches market information  
- Formats into structured datasets  
- Uploads the result to Google Drive

---

## 13. Top 10 Daily Stock Gainers (Taiwan Market)  
**File:** `Top 10 Daily Stock Gainers (Taiwan Market).json`  
Automatically retrieves the day's top gainers:
- Sorts by percentage increase  
- Sends summary to email or Sheets

---

## 14. Last Month Performance of Top 10 Daily Stock Gainers  
**File:** `Last Month Performance of Top 10 Daily Stock Gainers (Taiwan Market).json`  
Tracks performance across the past month:
- Fetches historical pricing  
- Aggregates performance  
- Generates charts or tables

---

## 15. Complete Taiwan Stock Data Integration  
**File:** `Complete Taiwan Stock Data Integration.json`  
A full pipeline for Taiwan stock market analytics:
- Fetches real-time and historical data  
- Cleans and transforms information  
- Stores, exports, and distributes the results






