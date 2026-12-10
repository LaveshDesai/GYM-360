# Reporting Workflow

## Purpose

Automatically generate business reports from gym operational data and deliver them to the appropriate recipient through the appropriate channel.

The reporting workflow focuses on:

- Membership Activity
- Renewals
- Expirations
- Revenue Tracking
- Business Performance

---

# Design Principles

```text
PostgreSQL
=
Source Of Truth

Google Sheets
=
Reporting Layer

Email
=
Detailed Reports

WhatsApp
=
Summary Information Only
```

---

# Report Recipients

| Report | Recipient | Channel |
|----------|----------|----------|
| Daily Expired Members Report | Gym Owner | Email |
| Daily Renewed Members Report | Gym Owner | Email |
| Monthly Business Summary | Gym Owner | Email |
| Operational Data | Gym Owner | Google Sheets |

---

# Reporting Architecture

```mermaid
flowchart TD

A[Business Events]

A --> B[Admissions]

A --> C[Renewals]

A --> D[Membership Expiry]

A --> E[Payments]

B --> F[(PostgreSQL)]
C --> F
D --> F
E --> F

F --> G[n8n Reporting Engine]

G --> H[Google Sheets]

G --> I[Email Reports]

I --> J[Gym Owner]
```

---

# Daily Expired Members Report

## Trigger

```text
Every Day
```

## Purpose

Provides a list of members whose memberships expired during the reporting period.

## Data Included

```text
Member Name

Phone Number

Membership Plan

Expiry Date

Current Status
```

## Recipient

```text
Gym Owner
```

## Delivery Channel

```text
Email
```

---

# Daily Renewed Members Report

## Trigger

```text
Every Day
```

## Purpose

Provides a list of members who renewed their memberships during the reporting period.

## Data Included

```text
Member Name

Phone Number

Membership Plan

Renewal Amount

New Expiry Date
```

## Recipient

```text
Gym Owner
```

## Delivery Channel

```text
Email
```

---

# Monthly Business Summary

## Trigger

```text
Last Day Of Every Month
```

## Purpose

Provides a high-level overview of gym performance.

## Data Included

```text
Total Active Members

Total Inactive Members

New Members Joined

Membership Renewals

Expired Memberships

Total Revenue

Most Popular Membership Plan
```

## Recipient

```text
Gym Owner
```

## Delivery Channel

```text
Email
```

---

# Google Sheets Reporting

## Purpose

Provide live operational visibility.

## Sheets Updated

```text
Members

Memberships

Payments

Expiry Tracking

Reports

Notification Logs

Pricing Configuration
```

## Update Frequency

```text
Real-Time

Whenever data changes
```

---

# Client-Friendly Sequence Diagram

```mermaid
sequenceDiagram

participant E as Business Event
participant N as n8n
participant DB as PostgreSQL
participant GS as Google Sheets
participant EM as Email
participant O as Gym Owner

E->>N: Admission / Renewal / Expiry

N->>DB: Store Updated Data

DB-->>N: Data Available

N->>GS: Update Reporting Sheets

GS-->>N: Updated

alt Daily Expired Members Report

N->>EM: Generate Expired Members Report

EM-->>O: Report Delivered

end

alt Daily Renewed Members Report

N->>EM: Generate Renewed Members Report

EM-->>O: Report Delivered

end

alt Monthly Business Summary

N->>EM: Generate Monthly Summary

EM-->>O: Report Delivered

end
```

---

# Report Generation Rules

## Expired Members Report

```text
Generated Daily

Contains Detailed Member Information

Delivered Through Email
```

---

## Renewed Members Report

```text
Generated Daily

Contains Detailed Renewal Information

Delivered Through Email
```

---

## Monthly Business Summary

```text
Generated Monthly

Contains Business Metrics

Delivered Through Email
```

---

# WhatsApp Reporting Rule

```text
WhatsApp
=
Summary Only
```

Examples:

```text
Expiring Soon: 12

Expires Today: 3

Expired: 7

Inactive: 5
```

Detailed member information should never be sent through WhatsApp.

---

# Expected Outcome

The system automatically:

1. Collects business data
2. Stores data in PostgreSQL
3. Updates Google Sheets
4. Generates scheduled reports
5. Sends detailed reports via email
6. Provides business visibility without manual spreadsheet maintenance
