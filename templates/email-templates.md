# Email Communication Templates

## Purpose

Define all email communications used by the Gym Automation System.

### Design Principles

```text
Email
=
Detailed Information

Email
=
Receipts

Email
=
Reports

WhatsApp
=
Quick Alerts & Summaries
```

---

# Communication Matrix

| Recipient | Event | Email Required |
|------------|------------|------------|
| Member | Membership Activated | ✅ |
| Member | Admission Receipt | ✅ |
| Member | Membership Renewal | ✅ |
| Member | Renewal Receipt | ✅ |
| Gym Owner | Daily Expired Members Report | ✅ |
| Gym Owner | Daily Renewed Members Report | ✅ |
| Gym Owner | Monthly Business Summary | ✅ |

---

# Member Communications

## 1. Membership Activated

### Trigger

```text
New Admission Completed
```

### Recipient

```text
Member
```

### Subject

```text
Welcome to MS Fitness
```

### Email Body

```text
Hello {{member_name}},

Welcome to MS Fitness.

Your membership has been successfully activated.

Member ID: {{member_id}}

Plan: {{membership_plan}}

Start Date: {{start_date}}

Expiry Date: {{expiry_date}}

Your admission receipt is attached to this email.

Thank you for choosing MS Fitness.

Regards,
MS Fitness
```

### Attachment

```text
Admission Receipt PDF
```

---

## 2. Membership Renewal Confirmation

### Trigger

```text
Renewal Completed
```

### Recipient

```text
Member
```

### Subject

```text
MS Fitness Membership Renewal Confirmation
```

### Email Body

```text
Hello {{member_name}},

Your membership has been renewed successfully.

Plan: {{membership_plan}}

Renewal Date: {{renewal_date}}

New Expiry Date: {{expiry_date}}

Your renewal receipt is attached to this email.

Thank you for being a member of MS Fitness.

Regards,
MS Fitness
```

### Attachment

```text
Renewal Receipt PDF
```

---

# Gym Owner Communications

## Important Rule

```text
Owner receives detailed reports by email.

WhatsApp should only contain summary information.
```

---

## 1. Daily Expired Members Report

### Trigger

```text
Every Day
```

### Recipient

```text
Gym Owner
```

### Subject

```text
MS Fitness - Daily Expired Members Report
```

### Email Body

```text
Hello,

The following members have expired memberships.

Please review and follow up if required.
```

### Report Format

```text
Member Name
Phone Number
Plan
Expiry Date
Current Status
```

Example:

```text
Rahul Sharma
9876543210
Monthly
14-Nov-2026
Expired

Amit Patel
9988776655
Quarterly
14-Nov-2026
Expired
```

---

## 2. Daily Renewed Members Report

### Trigger

```text
Every Day
```

### Recipient

```text
Gym Owner
```

### Subject

```text
MS Fitness - Daily Renewed Members Report
```

### Email Body

```text
Hello,

The following members have renewed today.
```

### Report Format

```text
Member Name
Phone Number
Plan
Renewal Amount
New Expiry Date
```

Example:

```text
Rahul Sharma
9876543210
Monthly
₹1200
14-Dec-2026

Amit Patel
9988776655
Quarterly
₹3000
14-Feb-2027
```

---

## 3. Monthly Business Summary

### Trigger

```text
Last Day Of Every Month
```

### Recipient

```text
Gym Owner
```

### Subject

```text
MS Fitness - Monthly Business Summary
```

### Email Body

```text
Hello,

Please find the monthly business summary below.
```

### Summary Metrics

```text
Total Active Members

Total Inactive Members

New Members Joined

Membership Renewals

Expired Memberships

Total Revenue

Most Popular Membership Plan
```

### Example

```text
Active Members:
120

Inactive Members:
25

New Members:
18

Renewals:
42

Expired Memberships:
11

Revenue:
₹78,000

Most Popular Plan:
Monthly
```

---

# Communication Flow

```mermaid
flowchart TD

A[System Event]

A --> B{Recipient}

B -->|Member| C[Membership Email]

B -->|Gym Owner| D[Business Report Email]

C --> E[Receipt Attached]

D --> F[Detailed Report]

E --> G[Email Delivered]

F --> G
```

---

# Attachment Rules

## Member Emails

```text
Admission Email
=
Admission Receipt PDF

Renewal Email
=
Renewal Receipt PDF
```

---

## Owner Emails

```text
Expired Members Report
=
Detailed Member List

Renewed Members Report
=
Detailed Renewal List

Monthly Summary
=
Business Metrics
```

---

# Cost Optimization Rules

```text
No Expiry Reminder Emails

No Expiry Day Emails

No Duplicate Notifications
```

Reasons:

```text
Expiry notifications are already sent through WhatsApp.

This reduces email volume while keeping members informed.
```

---

# Final Principle

```text
WhatsApp
=
Alerts
=
Reminders
=
Quick Summaries

Email
=
Receipts
=
Detailed Reports
=
Business Analytics
```
