# Member Admission Workflow

## Purpose

Automate the onboarding of new gym members while minimizing manual effort and data entry errors.

---

# Form Type

Google Form

## Form Fields

### Personal Information

- Full Name *
- Phone Number *
- Email Address *

### Membership Information

- Membership Plan *
  - Monthly
  - Quarterly
  - Half-Yearly
  - Yearly

### Payment Information

- Payment Method *
  - Cash
  - UPI
  - Bank Transfer

### Payment Proof

- Payment Screenshot
  - Required for UPI
  - Optional for Cash

---

# Pricing Rules

Admission charges are calculated automatically.

### New Admission

```text
Total Amount

=
Registration Fee
+
Selected Membership Plan Fee
```

Example:

```text
Registration Fee = ₹300

Monthly Plan = ₹1200

Total Amount = ₹1500
```

All pricing values are fetched dynamically from:

```text
Pricing Configuration Sheet
```

No prices are hardcoded inside workflows.

---

# System Generated Fields

The following fields are generated automatically by n8n.

```text
Member ID
Membership ID
Receipt Number
Join Date
Expiry Date
Membership Status
Membership Fee
Registration Fee
Total Amount
Created Timestamp
```

---

# Admission Workflow

```mermaid
sequenceDiagram

participant M as Member
participant GF as Google Form
participant N as n8n
participant DB as PostgreSQL
participant PC as Pricing Configuration
participant GS as Google Sheets
participant PDF as PDF Generator
participant EM as Email Service
participant WA as WhatsApp Service

M->>GF: Fill Admission Form

GF->>N: Submit Form Data

N->>DB: Check Duplicate Member

DB-->>N: No Match Found

N->>PC: Read Pricing Configuration

PC-->>N: Plan Fee + Registration Fee

N->>N: Generate Member ID

N->>N: Generate Membership ID

N->>N: Generate Receipt Number

N->>N: Calculate Total Amount

N->>N: Calculate Expiry Date

N->>DB: Create Member Record

N->>DB: Create Membership Record

N->>DB: Create Payment Record

N->>GS: Update Reporting Sheets

N->>PDF: Generate Receipt

PDF-->>N: Receipt Created

N->>EM: Send Receipt Email

N->>WA: Send Welcome Message

WA-->>M: Membership Activated

EM-->>M: Receipt Delivered
```

---

# Expiry Calculation Rules

| Plan | Duration |
|--------|--------|
| Monthly | 1 Month |
| Quarterly | 3 Months |
| Half-Yearly | 6 Months |
| Yearly | 12 Months |

---

# Example

## Pricing Configuration

```text
Registration Fee = ₹300

Monthly Plan = ₹1200
```

---

## Form Submission

```text
Name:
Rahul Sharma

Phone:
9876543210

Email:
rahul@gmail.com

Plan:
Monthly

Payment Method:
UPI

Payment Screenshot:
Uploaded
```

---

## System Generated Data

```text
Member ID:
MEM001

Membership ID:
MBS001

Receipt Number:
REC001

Join Date:
Current System Date

Membership Fee:
₹1200

Registration Fee:
₹300

Total Amount:
₹1500

Expiry Date:
Current Date + 1 Month

Status:
Active
```

---

# Expected Outcome

The system automatically:

1. Validates Admission Data
2. Checks Duplicate Members
3. Reads Current Pricing
4. Calculates Membership Charges
5. Generates Unique IDs
6. Creates Member Record
7. Creates Membership Record
8. Creates Payment Record
9. Updates Google Sheets
10. Generates PDF Receipt
11. Sends Receipt by Email
12. Sends Membership Confirmation through WhatsApp
