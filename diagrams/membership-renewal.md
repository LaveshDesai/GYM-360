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
flowchart TD

A[Member or Receptionist Opens Renewal Form]

A --> B[Enter Phone Number]

B --> C[Select Membership Plan]

C --> D[Provide Payment Information]

D --> E[Upload Payment Screenshot]

E --> F[Submit Form]

F --> G[n8n Workflow Trigger]

G --> H[Find Member In PostgreSQL]

H --> I{Member Found?}

I -->|No| J[Send Error Notification]

I -->|Yes| K[Fetch Current Membership]

K --> L{Membership Active?}

L -->|Yes| M[Use Current Expiry Date]

L -->|No| N[Use Current Date]

M --> O[Calculate New Expiry]

N --> O

O --> P[Create Payment Record]

P --> Q[Generate Receipt Number]

Q --> R[Generate PDF Receipt]

R --> S[Update Membership Record]

S --> T[(PostgreSQL)]

T --> U[Update Google Sheets]

U --> V[Send Receipt Email]

V --> W[Send WhatsApp Confirmation]

W --> X[Membership Successfully Renewed]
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
