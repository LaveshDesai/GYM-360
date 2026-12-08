# Membership Renewal Workflow

## Purpose

Renew an existing member's gym membership without creating duplicate records.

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

- Amount Paid *
- Payment Method *
  - Cash
  - UPI
  - Bank Transfer

### Payment Proof

- Payment Screenshot
  - Required for UPI
  - Optional for Cash

---

# System Generated Fields

The following data is generated automatically.

- Receipt Number
- Payment Record
- Renewal Timestamp
- Updated Expiry Date

---

# Membership Renewal Workflow

```mermaid
sequenceDiagram

participant M as Member
participant GF as Renewal Form
participant N as n8n
participant DB as PostgreSQL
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

N->>N: Calculate New Expiry
N->>N: Generate Receipt Number

N->>DB: Create Payment Record

N->>DB: Update Membership

N->>GS: Update Reports

N->>PDF: Generate Receipt

PDF-->>N: Receipt Created

N->>EM: Send Receipt

N->>WA: Send Renewal Confirmation

WA-->>M: Membership Renewed

EM-->>M: Receipt Delivered
```

---

# Renewal Rules

## Active Membership

If membership has not expired:

```text
New Expiry =
Current Expiry Date + Plan Duration
```

Example:

```text
Current Expiry = 14 Dec 2026

Renew Monthly Plan

New Expiry = 14 Jan 2027
```

---

## Expired Membership

If membership has already expired:

```text
New Expiry =
Current Date + Plan Duration
```

Example:

```text
Membership Expired = 01 Nov 2026

Renew Date = 14 Nov 2026

Monthly Plan

New Expiry = 14 Dec 2026
```

---

# Example

Input:

Phone Number: 9876543210

Plan: Monthly

Amount Paid: ₹1200

Payment Method: UPI

Screenshot: Uploaded

Result:

Member Found: MEM0001

New Receipt: REC0002

Membership Extended

New Expiry Calculated

Status: Active

Receipt Delivered:

- Email
- WhatsApp
