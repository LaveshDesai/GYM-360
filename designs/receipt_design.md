# Receipt Design

## Purpose

Generate a PDF receipt automatically for:

- New Membership Admission
- Membership Renewal

The receipt should be simple, printable, and easy to understand.

---

# Receipt Layout

```text
==================================================

                 MS FITNESS

==================================================

Receipt Number : REC001
Date           : 14-Nov-2026

--------------------------------------------------

Member Name    : Rahul Sharma

Phone Number   : 9876543210

Member ID      : MEM001

--------------------------------------------------

Transaction Type : New Admission

Plan             : Monthly

Membership Fee   : ₹1200

Registration Fee : ₹300

Total Amount     : ₹1500

Payment Method   : UPI

--------------------------------------------------

Start Date       : 14-Nov-2026

Expiry Date      : 14-Dec-2026

Status           : Active

--------------------------------------------------

Thank you for choosing MS Fitness.

This is a system-generated receipt.

==================================================
```

---

# Admission Receipt Example

```text
Receipt Number : REC001

Member Name    : Rahul Sharma

Transaction Type : New Admission

Plan             : Monthly

Membership Fee   : ₹1200

Registration Fee : ₹300

Total Amount     : ₹1500

Payment Method   : UPI

Start Date       : 14-Nov-2026

Expiry Date      : 14-Dec-2026

Status           : Active
```

---

# Renewal Receipt Example

```text
Receipt Number : REC002

Member Name    : Rahul Sharma

Transaction Type : Renewal

Plan             : Monthly

Membership Fee   : ₹1200

Registration Fee : ₹0

Total Amount     : ₹1200

Payment Method   : UPI

Start Date       : 14-Dec-2026

Expiry Date      : 14-Jan-2027

Status           : Active
```

---

# Fields Required For PDF Generation

```text
Gym Name

Receipt Number

Date

Member Name

Phone Number

Member ID

Transaction Type

Membership Plan

Membership Fee

Registration Fee

Total Amount

Payment Method

Start Date

Expiry Date

Status
```

---

# Business Rules

## New Admission

```text
Total Amount

=
Registration Fee
+
Membership Fee
```

Example:

```text
300 + 1200 = 1500
```

---

## Renewal

```text
Total Amount

=
Membership Fee Only
```

Example:

```text
1200
```

---

## Registration Fee Rule

```text
Registration Fee

=
Applied Only Once Per Member Lifetime
```

Existing, expired, or inactive members never pay the registration fee again.

---

# PDF Generation Flow

```mermaid
sequenceDiagram

participant N as n8n
participant DB as PostgreSQL
participant PDF as PDF Generator
participant EM as Email Service

N->>DB: Fetch Receipt Data

DB-->>N: Member & Payment Details

N->>PDF: Generate Receipt PDF

PDF-->>N: Receipt Created

N->>EM: Send Receipt Email

EM-->>Member: Receipt Delivered
```

---

# Design Principles

- Clean and printable
- No unnecessary graphics
- One-page receipt
- Easy to read on mobile
- Easy to print
- Professional appearance
