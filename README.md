# Small-supplier-invoice-to-follow-up-workflow
A simple workflow to manage supplier invoices, track payment statuses, monitor due dates, and send timely follow-up reminders. Designed to simplify invoice management and improve payment tracking for small businesses.
# Scheduled Google Sheets Automation Workflow

## 📌 Overview
This workflow automates the process of retrieving data from Google Sheets at scheduled intervals and evaluating it using conditional logic.

It uses a **Schedule Trigger** to initiate execution, fetches rows from a Google Sheet, and passes the retrieved data to an **If** node to check specified conditions. Based on the evaluation, the workflow follows either the `true` or `false` branch for further processing.

## ⚙️ Workflow Steps

1. **Schedule Trigger** – Automatically starts the workflow at predefined intervals.
2. **Get Row(s) in Sheet** – Retrieves data from the configured Google Sheet.
3. **If Condition** – Evaluates the retrieved data against a specified condition.
4. **True / False Branches** – Routes execution depending on whether the condition is satisfied.

## 🔄 Workflow Architecture

```text
Schedule Trigger
       ↓
Get Row(s) in Sheet
       ↓
    If Condition
      ↙     ↘
   True     False
```

## 🚀 Key Features

- Automated scheduled execution.
- Google Sheets integration for data retrieval.
- Conditional data evaluation.
- Branch-based workflow execution.
- Reduced manual monitoring and repetitive tasks.

## 🛠️ Technologies Used

- **Google Sheets** – Data source.
- **Schedule Trigger** – Workflow scheduling.
- **If Node** – Conditional decision-making.
- **Workflow Automation Platform** – Workflow orchestration.

## 🎯 Use Cases

- Periodic spreadsheet data monitoring.
- Checking records against predefined conditions.
- Identifying records that require further action.
- Building automated data-processing pipelines.

## 📝 Note

Configure the schedule trigger, Google Sheets connection, spreadsheet details, and If node condition according to your requirements. Additional actions can be connected to the `true` and `false` branches to extend the automation.

---

**Purpose:** To automate scheduled Google Sheets data retrieval and conditional evaluation, creating a foundation for efficient, scalable workflow automation.
