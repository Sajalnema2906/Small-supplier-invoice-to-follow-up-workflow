# 📩 Advanced Supplier Invoice Follow-Up & Escalation Automation

An automated supplier invoice management and follow-up system built using **n8n, Google Sheets, and Gmail**. This workflow streamlines invoice monitoring, identifies overdue payments, sends automated reminders, handles disputed invoices, and escalates cases requiring additional attention.

---

## 📌 Project Overview

Managing supplier invoices manually can lead to missed payment deadlines, delayed follow-ups, excessive reminder emails, and poor tracking of disputed invoices.

This workflow automates the entire invoice follow-up process by periodically retrieving invoice records from Google Sheets and evaluating them through multiple conditional checks.

Based on invoice eligibility, due dates, reminder limits, and dispute status, the workflow determines the appropriate action:

- Send regular payment reminders.
- Escalate invoices requiring additional attention.
- Handle disputed invoices through a separate notification path.
- Update invoice records in Google Sheets after processing.

The goal is to reduce manual effort, improve payment tracking, and establish a consistent invoice follow-up process.

## 🎯 Key Objectives

- Automate supplier invoice monitoring.
- Identify invoices eligible for follow-up.
- Check invoice due dates and payment status.
- Prevent excessive reminder notifications.
- Escalate invoices when necessary.
- Handle disputed invoices separately.
- Maintain updated invoice records in Google Sheets.

---

## ⚙️ Workflow Architecture

The automation consists of a scheduled trigger, Google Sheets integration, conditional decision-making, Gmail notifications, and spreadsheet updates.

### Workflow Execution Flow

```text
                  Schedule Trigger
                         |
                         v
                Get Rows in Sheet
                         |
                         v
                  If Eligibility
                    /       \
                 True       False
                  |
                  v
               Due Date Check
                  |
                  v
               Reminder Limit
                 /       \
              True       False
               |           |
               v           v
          Send Email    Escalated
               |         Email
               v
          Update Row
          in Sheet


          False Branch from
          If Eligibility
                  |
                  v
            Check Dispute
                  |
                  v
             Conditional
              Validation
                  |
                  v
             Send Email
                  |
                  v
             Update Row
              in Sheet
```

*Note: The diagram represents the logical flow shown in the workflow screenshot. Actual execution depends on the configured conditions and branch connections.*

---

## 🔄 Detailed Workflow Steps

### 1. Schedule Trigger

- Automatically initiates workflow execution at predefined intervals.
- Eliminates the need for manual invoice monitoring.
- Ensures invoice records are checked regularly.

### 2. Get Rows in Google Sheets

- Retrieves supplier invoice records from the configured Google Sheet.
- Fetches the data required for invoice validation and follow-up.
- Provides input records for subsequent conditional checks.

### 3. Invoice Eligibility Check

- Evaluates invoice records against predefined eligibility conditions.
- Separates eligible invoices from records that require a different processing path.
- Routes records based on the condition result.

### 4. Due Date Check

- Evaluates invoice due-date conditions.
- Determines whether an invoice requires a payment reminder or further action.
- Routes qualifying records to the reminder validation stage.

### 5. Reminder Limit Validation

- Checks whether the configured reminder limit has been reached.
- Helps prevent excessive follow-up emails.
- Routes records for regular reminders or escalation based on the configured condition.

### 6. Automated Email Reminder (Gmail)

- Sends payment follow-up emails to the relevant supplier or recipient.
- Uses Gmail integration for automated communication.
- Reduces the need for manually composing and sending reminder emails.

### 7. Escalation Handling

- Identifies invoices that require escalation based on the configured reminder conditions.
- Sends a separate escalation email through Gmail.
- Helps bring unresolved payment cases to additional attention.

### 8. Dispute Check

- Processes invoices routed through the alternative eligibility branch.
- Evaluates dispute-related conditions.
- Separates disputed invoice records from the regular reminder process.

### 9. Dispute Notification

- Sends an email notification for records that satisfy the configured dispute-related conditions.
- Supports a separate communication path for disputed invoices.

### 10. Update Invoice Records in Google Sheets

- Updates the corresponding invoice rows after email processing.
- Maintains invoice tracking information.
- Helps keep the spreadsheet synchronized with workflow actions.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| Scheduled Automation | Automatically runs at configured intervals. |
| Invoice Eligibility | Filters records using conditional logic. |
| Due Date Validation | Evaluates invoice due-date conditions. |
| Reminder Limit Control | Helps prevent excessive reminders. |
| Automated Email Reminders | Sends payment reminders using Gmail. |
| Escalation Management | Sends separate escalation notifications. |
| Dispute Handling | Provides a separate processing path for disputed invoices. |
| Google Sheets Updates | Updates invoice records after processing. |

---

## 🛠️ Technologies & Integrations

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Google Sheets | Invoice data storage and tracking |
| Gmail | Automated reminders and escalation notifications |
| Schedule Trigger | Periodic workflow execution |
| If Node | Conditional evaluation and decision-making |

---

## 📋 Prerequisites

Before using this workflow, ensure you have:

- An active n8n instance (cloud or self-hosted).
- A Google account with access to Google Sheets.
- A Gmail account for sending notifications.
- A Google Sheet containing supplier invoice information.
- Configured Google Sheets and Gmail credentials in n8n.
- Properly configured invoice eligibility, due-date, reminder-limit, and dispute conditions.

---

## 🚀 Installation & Setup

Follow these steps to configure the workflow:

**Step 1: Download the workflow**

Download the exported workflow JSON file from this repository.

**Step 2: Import into n8n**

- Open your n8n instance.
- Navigate to Workflows.
- Select Import from File.
- Upload the downloaded JSON file.

**Step 3: Configure Google Sheets**

- Connect your Google account.
- Select the appropriate spreadsheet.
- Configure the required sheet and invoice columns.

**Step 4: Configure Gmail**

- Connect your Gmail account using n8n credentials.
- Verify sender and recipient configurations.
- Customize reminder and escalation email content.

**Step 5: Configure conditional logic**

Review and customize:
- Invoice eligibility conditions.
- Due-date validation rules.
- Maximum reminder limits.
- Dispute detection conditions.
- Escalation criteria.

**Step 6: Configure Schedule Trigger**

Set the desired execution frequency according to your invoice monitoring requirements.

**Step 7: Test the workflow**

- Use sample invoice records.
- Test regular reminder scenarios.
- Test escalation conditions.
- Test disputed invoice handling.
- Verify Google Sheets updates.

**Step 8: Activate the workflow**

Once testing is successful, activate the workflow to begin automated invoice monitoring.

---

## 📊 Expected Results

The workflow creates an automated invoice follow-up process that can:

- Periodically retrieve invoice records.
- Identify invoices eligible for processing.
- Evaluate due-date conditions.
- Control reminder frequency.
- Send regular payment reminder emails.
- Escalate invoices requiring additional attention.
- Process disputed invoices through a separate path.
- Update invoice records in Google Sheets.

---

## 🔐 Security & Best Practices

- Store credentials securely using n8n's credential management.
- Never expose API keys, OAuth tokens, or passwords in exported workflow files.
- Verify supplier email addresses before sending notifications.
- Test conditional logic using sample data.
- Configure reasonable reminder limits.
- Review escalation rules before activating the workflow.
- Ensure disputed invoices are handled according to your business process.

---

## 💼 Business Use Cases

This workflow can be useful for:

- Small and medium-sized businesses.
- Supplier invoice management teams.
- Accounts payable departments.
- Businesses managing multiple supplier payments.
- Automated outstanding payment follow-ups.
- Invoice dispute monitoring and escalation.

---

## 📁 Repository Structure

```text
Small-supplier-invoice-to-follow-up-workflow/
│
├── README.md
│
└── Invoice-Follow-Up-Workflow/
    │
    ├── Invoice Follow Up workflow.json
    │
    └── screenshots/
        └── workflow-overview.png
```

---

## 🚀 Future Enhancements

Potential improvements for future versions include:

- Automated supplier payment status synchronization.
- Customizable reminder email templates.
- Multiple escalation levels.
- Invoice priority classification.
- Automated daily or weekly reporting.
- Error handling and failure notifications.
- Dashboard integration for invoice analytics.

---

## 👨‍💻 Project Purpose

This project demonstrates how business process automation can simplify supplier invoice management by integrating n8n, Google Sheets, and Gmail.

By combining scheduled execution, conditional logic, automated communication, escalation handling, and spreadsheet updates, the workflow provides a structured approach to managing invoice follow-ups while reducing repetitive administrative work.

---

**Built with ❤️ using n8n | Google Sheets | Gmail**
