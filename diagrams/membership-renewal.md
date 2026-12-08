# Membership Renewal Workflow

## Purpose

Renew an existing member's gym membership without creating duplicate records while automatically applying the latest pricing configuration.

---

# Form Type

Google Form

## Form Fields

### Member Identification

- Phone Number *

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

All pricing values are fetched dynamically from:

```text
Pricing Configuration Sheet
```

### Membership Renewal

```text
Total Amount

=
Selected Membership Plan Fee
```

### Important

```text
Registration Fee is NEVER charged during renewal.
```

Example:

```text
Monthly Plan = ₹1200

Total Amount = ₹1200
```

If later pricing changes:

```text
Monthly Plan = ₹1500
```

Then:

```text
Total Amount = ₹1500
```

without changing any workflow.

---

# System Generated Fields

The following data is generated automatically.

```text
Receipt Number
Payment Record
Renewal Timestamp
Current Membership Status
Updated Expiry Date
Membership Fee
Total Amount
```

---

# Membership Renewal Workflow

```mermaid
sequenceDiagram

participant M as Member
participant GF as Renewal Form
participant N as n8n
participant DB as PostgreSQL
participant PC as Pricing Configuration
participant GS as Google Sheets
participant PDF as PDF Generator
participant EM as Email Service
participant WA as WhatsApp Service

M->>GF: Submit Renewal Form

GF->>N: Renewal Request

N->>DB: Find Member By Phone Number

DB-->>N: Member Found

N->>DB: Fetch Current Membership

DB-->>N: Current Expiry Date

N->>PC: Read Current Plan Pricing

PC-->>N: Membership Fee

N->>N: Calculate Total Amount

N->>N: Calculate New Expiry Date

N->>N: Generate Receipt Number

N->>DB: Create Payment Record

N->>DB: Update Membership

N->>GS: Update Reporting Sheets

N->>PDF: Generate Receipt

PDF-->>N: Receipt Created

N->>EM: Send Receipt Email

N->>WA: Send Renewal Confirmation

WA-->>M: Membership Renewed

EM-->>M: Receipt Delivered
```

---

# Expiry Calculation Rules

Membership validity is calculated using calendar months, not fixed days.

### Examples

```text
14-Nov-2026 + 1 Month = 14-Dec-2026

14-Nov-2026 + 3 Months = 14-Feb-2027

31-Jan-2027 + 1 Month = 28-Feb-2027

31-Jan-2028 + 1 Month = 29-Feb-2028
```

---

# Renewal Rules

## Active Membership

If membership has not expired:

```text
New Expiry

=

Current Expiry Date
+
Selected Plan Duration
```

### Example

```text
Current Expiry:
14-Dec-2026

Selected Plan:
Monthly

New Expiry:
14-Jan-2027
```

---

## Expired Membership

If membership has already expired:

```text
New Expiry

=

Current Date
+
Selected Plan Duration
```

### Example

```text
Membership Expired:
01-Nov-2026

Renewal Date:
14-Nov-2026

Selected Plan:
Monthly

New Expiry:
14-Dec-2026
```

---

# Example

## Pricing Configuration

```text
Monthly Plan = ₹1200
```

---

## Form Submission

```text
Phone Number:
9876543210

Selected Plan:
Monthly

Payment Method:
UPI

Payment Screenshot:
Uploaded
```

---

## System Generated Data

```text
Existing Member:
MEM001

Receipt Number:
REC002

Membership Fee:
₹1200

Registration Fee:
₹0

Total Amount:
₹1200

New Expiry:
14-Jan-2027

Status:
Active
```

---

# Expected Outcome

The system automatically:

1. Validates Renewal Data
2. Finds Existing Member
3. Reads Current Pricing Configuration
4. Calculates Membership Charges
5. Calculates New Expiry Date
6. Creates Payment Record
7. Updates Membership Record
8. Updates Google Sheets
9. Generates PDF Receipt
10. Sends Receipt by Email
11. Sends Renewal Confirmation through WhatsApp
