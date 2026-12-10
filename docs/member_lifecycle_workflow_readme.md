# Member Lifecycle Workflow

## Purpose

Define the complete journey of a member from first admission through renewal, expiry, inactivity, and reactivation.

This workflow describes all major states a member can experience during their relationship with the gym.

---

# Business Objective

The system should:

- Track members throughout their lifecycle
- Prevent duplicate member creation
- Preserve payment history
- Preserve membership history
- Support renewals and reactivations
- Automatically manage membership status

---

# Member Lifecycle Overview

```mermaid
flowchart LR

A[New Member]
--> B[Admission Form Submitted]

B --> C[Active Membership]

C --> D[Expiring Soon]

D --> E[Expires Today]

E --> F[Expired]

F -->|Renews| C

F -->|No Renewal For 30 Days| G[Inactive]

G -->|Returns Later| H[Renew Membership]

H --> C

G -->|Leaves Permanently| I[Inactive Member Record Retained]
```

---

# Member Journey

## Stage 1: New Member

A person visits the gym for the first time.

### Possible Actions

```text
Submit Admission Form

or

Leave Without Joining
```

### Outcome

```text
Member Record Created
```

---

## Stage 2: Admission

The member completes registration and payment.

### System Actions

```text
Generate Member ID

Create Membership

Create Payment Record

Generate Receipt

Send Notifications
```

### Status

```text
Active
```

---

## Stage 3: Active Membership

The member has a valid membership.

### Possible Events

```text
Continue Using Gym

Renew Early

Approach Expiry Date
```

### Status

```text
Active
```

---

## Stage 4: Expiring Soon

The system detects that the membership is nearing expiry.

### Trigger

```text
3 Days Before Expiry
```

### System Actions

```text
Send WhatsApp Reminder
```

### Status

```text
Expiring Soon
```

---

## Stage 5: Expires Today

The membership expires today.

### Trigger

```text
Current Date = Expiry Date
```

### System Actions

```text
Send Expiry Alert
```

### Status

```text
Expires Today
```

---

## Stage 6: Expired

Membership validity has ended.

### Trigger

```text
Current Date > Expiry Date
```

### System Actions

```text
Update Status

Send Expired Notification

Update Reports
```

### Status

```text
Expired
```

---

## Stage 7A: Renewal

The member decides to continue.

### Trigger

```text
Renewal Form Submitted
```

### System Actions

```text
Create Payment Record

Generate Receipt

Update Membership Dates

Send Notifications
```

### Status

```text
Active
```

### Important Rule

```text
Registration Fee
=
NOT Charged Again
```

Only membership plan charges are applied.

---

## Stage 7B: Inactive

The member does not renew for 30 days.

### Trigger

```text
Expired
+
No Renewal
+
30 Days
```

### System Actions

```text
Update Status To Inactive

Update Reports
```

### Status

```text
Inactive
```

---

## Stage 8: Reactivation

An inactive member returns after weeks or months.

### Example

```text
Vacation

Travel

Medical Break

Temporary Pause
```

### Important Rule

The member is not treated as a new member.

### System Actions

```text
Find Existing Member Record

Create Renewal

Generate Receipt

Reactivate Membership
```

### Status

```text
Active
```

---

# Client-Friendly Sequence Diagram

```mermaid
sequenceDiagram

participant M as Member
participant N as n8n
participant DB as PostgreSQL

M->>N: Submit Admission Form

N->>DB: Create Member

DB-->>N: Active Membership

Note over M,DB: Member Uses Gym

N->>M: Expiry Reminder

N->>M: Expiry Today Alert

N->>DB: Mark Membership Expired

DB-->>N: Status = Expired

alt Member Renews

M->>N: Submit Renewal Form

N->>DB: Update Membership

DB-->>N: Status = Active

else No Renewal For 30 Days

N->>DB: Update Status

DB-->>N: Status = Inactive

end

alt Member Returns Later

M->>N: Submit Renewal Form

N->>DB: Reactivate Membership

DB-->>N: Status = Active

end
```

---

# Business Rules

## Rule 1

```text
Every Member Receives One Permanent Member ID
```

Example:

```text
MEM001
```

This Member ID never changes.

---

## Rule 2

```text
Registration Fee Is Charged Once Per Lifetime
```

Only during the first admission.

---

## Rule 3

```text
Renewals Never Pay Registration Fee
```

Regardless of:

```text
Active

Expired

Inactive
```

---

## Rule 4

```text
Inactive Members Are Never Deleted
```

History must be preserved.

---

## Rule 5

```text
Returning Members
=
Renewal Workflow

NOT

New Admission Workflow
```

---

# Example Lifecycle

```text
Rahul Visits Gym
        ↓
Admission
        ↓
Active
        ↓
Expiry Reminder
        ↓
Expired
        ↓
Inactive After 30 Days
        ↓
Returns After Vacation
        ↓
Renewal
        ↓
Active Again
```

---

# Expected Outcome

The system automatically tracks every member from:

```text
Admission
        ↓
Active
        ↓
Expiry
        ↓
Renewal OR Inactive
        ↓
Reactivation
```

while preserving all membership, payment, and reporting history.
