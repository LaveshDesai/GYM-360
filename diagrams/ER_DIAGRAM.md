# ER Diagram

## What is an ER Diagram?

An ER (Entity Relationship) Diagram visually shows how data is organized in the database and how different tables are related to each other.

---

# Purpose

The ER Diagram helps us understand:

- What data will be stored
- How tables are connected
- How workflows interact with the database
- How reporting and notifications are generated

This design is based entirely on the Gym Automation MVP.

---

# High-Level Database Relationships

```mermaid
flowchart TD

A[Members]

A --> B[Memberships]

A --> C[Payments]

A --> D[Notification Logs]

E[Pricing Configuration]

E --> B

E --> C
```

---

# Main ER Diagram

```mermaid
erDiagram

    MEMBERS ||--o{ MEMBERSHIPS : has

    MEMBERS ||--o{ PAYMENTS : makes

    MEMBERS ||--o{ NOTIFICATION_LOGS : receives

    MEMBERS {
        string member_id PK
        string full_name
        string phone_number UK
        string email
        date join_date
        timestamp created_at
        timestamp updated_at
    }

    MEMBERSHIPS {
        string membership_id PK
        string member_id FK
        string plan_name
        date start_date
        date expiry_date
        string status
        timestamp created_at
    }

    PAYMENTS {
        string payment_id PK
        string receipt_number UK
        string member_id FK
        string transaction_type
        string plan_name
        decimal membership_fee
        decimal registration_fee
        decimal total_amount
        string payment_method
        string payment_proof_url
        date payment_date
        timestamp created_at
    }

   NOTIFICATION_LOGS {
        string notification_id PK
        string member_id FK
        string recipient_type
        string notification_type
        string channel
        timestamp sent_at
        string status
    }

    PRICING_CONFIGURATION {
        string config_id PK
        string setting_name
        decimal setting_value
        date effective_from
        timestamp created_at
    }
```

---

# Relationship Explanation

## Members → Memberships

```text
One Member

can have

Many Membership Records
```

Example:

```text
Rahul Sharma

Monthly Membership

Quarterly Membership

Yearly Membership
```

Each membership remains in history.

---

## Members → Payments

```text
One Member

can make

Many Payments
```

Example:

```text
Admission Payment

Renewal Payment

Renewal Payment
```

All payment history is preserved.

---

## Members → Notification Logs

```text
One Member

can receive

Many Notifications
```

Example:

```text
Membership Activated

Expiry Reminder

Renewal Confirmation
```

This prevents duplicate messaging.

---

## Pricing Configuration

Stores:

```text
Registration Fee

Monthly Plan

Quarterly Plan

Half-Yearly Plan

Yearly Plan
```

No pricing should ever be hardcoded.

---

# Entity Purpose

## Members

Stores permanent member information.

Example:

```text
Member ID

Name

Phone Number

Email Address
```

Members are never deleted.

---

## Memberships

Stores membership lifecycle information.

Example:

```text
Plan

Start Date

Expiry Date

Status
```

Status belongs to Memberships.

Not Members.

---

## Payments

Stores all financial transactions.

Example:

```text
Admission

Renewal

Amount

Receipt Number

Payment Method
```

---

## Notification Logs

Stores communication history.

Example:

```text
WhatsApp Sent

Email Sent

Delivery Status

Timestamp
```

---

## Pricing Configuration

Stores configurable business settings.

Example:

```text
Monthly Plan = 1200

Registration Fee = 300
```

---

# Membership Lifecycle Mapping

```mermaid
flowchart LR

A[Active]

A --> B[Expiring Soon]

B --> C[Expires Today]

C --> D[Expired]

D -->|Renewal| A

D -->|No Renewal For 30 Days| E[Inactive]

E -->|Returns Later| A
```

---

# Admission Flow Mapping

```mermaid
flowchart TD

A[Google Admission Form]

A --> B[n8n]

B --> C[Members]

B --> D[Memberships]

B --> E[Payments]

B --> F[Notification Logs]
```

---

# Renewal Flow Mapping

```mermaid
flowchart TD

A[Google Renewal Form]

A --> B[n8n]

B --> C[Memberships]

B --> D[Payments]

B --> E[Notification Logs]
```

---

# Expiry Management Flow Mapping

```mermaid
flowchart TD

A[Daily Scheduler]

A --> B[n8n]

B --> C[Memberships]

C --> D[Status Updates]

D --> E[Notification Logs]

D --> F[Reports]
```

---

# Business Rules

## Rule 1

```text
One Permanent Member Record
```

A member is created only once.

---

## Rule 2

```text
Multiple Membership Records Allowed
```

Membership history must be preserved.

---

## Rule 3

```text
Multiple Payment Records Allowed
```

All financial transactions must be preserved.

---

## Rule 4

```text
Registration Fee Is Charged Once Per Lifetime
```

Only during the first admission.

---

## Rule 5

```text
Status Belongs To Membership
```

Not the member.

Membership Status:

- Active
- Expired
- Inactive

---

## Rule 6

```text
Inactive Members Are Never Deleted
```

History must remain available.

---

## Rule 7

```text
Returning Members
=
Renewal Workflow
```

Never create a duplicate member.

---

# Date Standard

## Database Storage

```text
YYYY-MM-DD
```

Examples:

```text
2026-11-14

2026-12-14
```

---

## Display Format

Used in:

- Google Sheets
- Receipts
- Emails
- WhatsApp
- Reports

```text
DD MMM YYYY
```

Examples:

```text
14 NOV 2026

14 DEC 2026
```

---

# Why This Design?

This ER model provides:

✅ Simple architecture

✅ Clear ownership of data

✅ Historical tracking

✅ Membership lifecycle support

✅ Payment tracking

✅ Configurable pricing

✅ Notification auditing

✅ Reporting support

✅ Future scalability

without introducing unnecessary complexity.
