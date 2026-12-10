# Database Design

## Purpose

The Database Design defines how business data is stored, organized, validated, and retrieved inside PostgreSQL.

The database serves as the single source of truth for the entire Gym Automation System.

---

# Core Philosophy

```text
PostgreSQL
=
Source Of Truth

Google Sheets
=
Reporting Layer

n8n
=
Automation Layer
```

All workflows must write to PostgreSQL first.

Google Sheets, WhatsApp, Email, and Reports are generated from PostgreSQL data.

---

# Design Principles

```text
Simple

Scalable

Normalized

Maintainable

Human Friendly

Future Proof

Workflow Driven
```

---

# Database Architecture

```mermaid
flowchart TD

A[Google Forms]

A --> B[n8n Automation]

B --> C[(PostgreSQL)]

C --> D[Members]

C --> E[Memberships]

C --> F[Payments]

C --> G[Notification Logs]

C --> H[Pricing Configuration]

C --> I[Google Sheets]

C --> J[WhatsApp]

C --> K[Email]
```

---

# Tables Overview

| Table | Purpose |
|----------|----------|
| members | Permanent member information |
| memberships | Membership lifecycle management |
| payments | Admission and renewal payments |
| notification_logs | Notification tracking and delivery history |
| pricing_configuration | Dynamic pricing and business rules |

---

# Table 1: Members

## Purpose

Stores permanent member information.

A member is created only once.

The member record should never be deleted.

---

## Fields

```text
member_id

full_name

phone_number

email

join_date

created_at

updated_at
```

---

## Responsibilities

```text
Store member identity

Store contact information

Provide lookup capability
```

---

## Business Rules

```text
Member ID Never Changes
```

```text
Phone Number Can Change
```

```text
Members Are Never Deleted
```

---

# Table 2: Memberships

## Purpose

Stores membership history and lifecycle information.

A member may have multiple memberships throughout their journey.

---

## Fields

```text
membership_id

member_id

plan_name

start_date

expiry_date

status

created_at
```

---

## Status Values

```text
Active

Expired

Inactive
```

---

## Responsibilities

```text
Track Membership Lifecycle

Track Validity Period

Track Membership History
```

---

## Business Rules

```text
Status Belongs To Membership
```

Not to the Member.

---

## Lifecycle

```mermaid
flowchart LR

A[Active]

A --> B[Expired]

B --> C[Inactive]

B --> D[Renewed]

C --> D

D --> A
```

---

# Table 3: Payments

## Purpose

Stores all financial transactions.

Every admission and every renewal creates a payment record.

---

## Fields

```text
payment_id

receipt_number

member_id

transaction_type

plan_name

membership_fee

registration_fee

total_amount

payment_method

payment_proof_url

payment_date

created_at
```

---

## Transaction Types

```text
New Admission

Renewal
```

---

## Payment Methods

```text
Cash

UPI

Bank Transfer
```

---

## Responsibilities

```text
Revenue Tracking

Receipt Generation

Payment History
```

---

## Business Rules

```text
Receipt Numbers Must Be Unique
```

```text
Payments Are Never Deleted
```

---

# Table 4: Notification Logs

## Purpose

Stores notification history.

Tracks successful and failed communications.

Prevents duplicate notifications.

---

## Fields

```text
notification_id

member_id

recipient_type

notification_type

channel

sent_at

status
```

---

## Recipient Types

```text
Member

Owner
```

---

## Channels

```text
WhatsApp

Email
```

---

## Notification Statuses

```text
Pending

Sent

Failed

Final Failure
```

---

## Responsibilities

```text
Communication History

Retry Tracking

Failure Tracking
```

---

# Table 5: Pricing Configuration

## Purpose

Stores configurable business pricing.

No fees should ever be hardcoded.

---

## Fields

```text
config_id

setting_name

setting_value

effective_from

created_at
```

---

## Examples

```text
Registration Fee

Monthly Plan

Quarterly Plan

Half-Yearly Plan

Yearly Plan
```

---

## Pricing Configuration Design Note

Pricing Configuration is a reference table.

It does not require foreign-key relationships with other tables.

n8n reads configuration values and calculates pricing dynamically.

Flow:

```mermaid
flowchart LR

A[Pricing Configuration]

A --> B[n8n]

B --> C[Payment Calculation]

C --> D[Payment Record]
```

---

# Table Relationships

```mermaid
erDiagram

    MEMBERS ||--o{ MEMBERSHIPS : has

    MEMBERS ||--o{ PAYMENTS : makes

    MEMBERS ||--o{ NOTIFICATION_LOGS : receives
```

---

# Member Identity Strategy

## Important Rule

```text
Phone Number
≠
Member Identity
```

---

## Real Identity

```text
Member ID
```

Example:

```text
MEM000001
```

---

## Contact Information

```text
Phone Number

Email
```

These may change over time.

---

## Example

```text
Old Number:
9876543210

New Number:
9999999999
```

Member remains:

```text
MEM000001
```

---

# ID Generation Rules

## Member ID

Format:

```text
MEM000001

MEM000002

MEM000003
```

---

## Membership ID

Format:

```text
MBS000001

MBS000002
```

---

## Payment ID

Format:

```text
PAY000001

PAY000002
```

---

## Receipt Number

Format:

```text
REC000001

REC000002
```

---

# Date Standards

## Database Storage

Store dates as PostgreSQL DATE fields.

Format:

```text
YYYY-MM-DD
```

Example:

```text
2026-11-14
```

---

## Display Format

Used in:

```text
Google Sheets

Receipts

Emails

WhatsApp

Reports
```

Format:

```text
DD MMM YYYY
```

Example:

```text
14 NOV 2026
```

---

# Data Validation Rules

## Admission Form

Validate:

```text
Name Required

Phone Required

Email Required

Valid Plan

Valid Payment Method
```

---

## Renewal Form

Validate:

```text
Member Exists

Valid Plan

Valid Payment Method
```

---

## Pricing

Validate:

```text
Selected Plan Exists In Pricing Configuration
```

---

# Duplicate Prevention Strategy

## Admission

```text
Phone Number Exists?
```

If:

```text
YES
```

Then:

```text
Reject Admission
```

---

## Renewal

```text
Find Existing Member

↓

Create Renewal

↓

Do Not Create New Member
```

---

# Notification Failure Handling

Business Data:

```text
Members

Memberships

Payments
```

must always succeed.

---

Communications:

```text
Email

WhatsApp

Google Sheets
```

may be retried if they fail.

---

# Backup Strategy

## Schedule

```text
Weekly

Sunday

02:00 AM
```

---

## Backup Data

```text
Members

Memberships

Payments

Notification Logs

Pricing Configuration
```

---

## Backup Flow

```mermaid
flowchart LR

A[PostgreSQL]

A --> B[Weekly Backup]

B --> C[Compressed Archive]

C --> D[Cloud Storage]
```

---

# Reporting Strategy

Reports are generated dynamically.

No dedicated reports table is required.

Reports are calculated from:

```text
Members

Memberships

Payments
```

---

# Google Sheets Mapping

```text
Members Sheet
← members

Memberships Sheet
← memberships

Payments Sheet
← payments

Notification Logs Sheet
← notification_logs

Pricing Configuration Sheet
← pricing_configuration
```

---

# Design Decisions

✅ PostgreSQL is the source of truth

✅ Google Sheets is reporting only

✅ One permanent member record

✅ Membership lifecycle stored separately

✅ Payment history preserved

✅ Pricing fully configurable

✅ Notifications tracked

✅ Phone number is not identity

✅ Member history never deleted

✅ Reports generated dynamically

✅ Scalable for future growth

---

# Expected Outcome

This database design fully supports:

- Member Admission
- Membership Renewal
- Membership Expiry Management
- Membership Reactivation
- Notification Tracking
- Receipt Generation
- Revenue Tracking
- Business Reporting
- Google Sheets Reporting
- Future Scalability

while remaining simple, maintainable, and production-ready.
