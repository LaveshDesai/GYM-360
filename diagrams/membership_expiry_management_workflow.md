# Membership Expiry Management Workflow

## Purpose

Automatically manage memberships as they approach expiry, expire, and eventually become inactive if no renewal is received.

This workflow ensures timely notifications, accurate member status updates, and proper reporting without requiring manual intervention.

---

# Business Objective

The system should automatically:

- Detect memberships nearing expiry
- Notify members before expiry
- Notify members on expiry day
- Mark memberships as expired
- Update reports
- Notify gym owners
- Convert long-expired memberships to inactive
- Reactivate memberships after renewal

---

# Member Status Lifecycle

```mermaid
flowchart LR

A[Active]
--> B[Expiring Soon]

B --> C[Expires Today]

C --> D[Expired]

D -->|Renewed| A

D -->|No Renewal For 30 Days| E[Inactive]

E -->|Returns Later| A
```

---

# Status Definitions

| Status | Description |
|----------|----------|
| Active | Membership is valid |
| Expiring Soon | Membership nearing expiry |
| Expires Today | Membership expires today |
| Expired | Membership has ended and renewal is pending |
| Inactive | Membership expired more than 30 days ago without renewal |

---

# Daily Scheduler

The workflow runs automatically every day.

```text
Schedule:
Every Day

Time:
09:00 AM
```

---

# Client-Friendly Workflow

```mermaid
sequenceDiagram

participant SCH as Daily Scheduler
participant N as n8n
participant DB as PostgreSQL
participant WA as WhatsApp Service
participant EM as Email Service
participant GS as Google Sheets
participant O as Gym Owner
participant M as Member

SCH->>N: Start Daily Membership Check

N->>DB: Fetch Membership Records

DB-->>N: Membership Data

N->>N: Calculate Remaining Days

alt 3 Days Before Expiry

N->>WA: Send Expiry Reminder

N->>EM: Send Expiry Reminder Email

WA-->>M: Reminder Received

EM-->>M: Reminder Received

end

alt Membership Expires Today

N->>WA: Send Expiry Today Alert

N->>EM: Send Expiry Today Email

WA-->>M: Alert Received

EM-->>M: Alert Received

end

alt Membership Expired

N->>DB: Update Status = Expired

N->>GS: Update Reports

N->>WA: Send Expired Notification

N->>EM: Send Expired Notification

N->>WA: Notify Owner

WA-->>M: Membership Expired

WA-->>O: Member Expired

end

alt Expired For More Than 30 Days

N->>DB: Update Status = Inactive

N->>GS: Update Reports

N->>WA: Notify Owner

WA-->>O: Member Marked Inactive

end
```

---

# Notification Schedule

## Reminder 1

```text
3 Days Before Expiry
```

Example:

```text
Hello Rahul,

Your gym membership will expire on:

14-Dec-2026

Please renew before expiry to continue using gym services.
```

---

## Reminder 2

```text
Expiry Day
```

Example:

```text
Hello Rahul,

Your membership expires today.

Please renew to avoid interruption.
```

---

## Reminder 3

```text
Membership Expired
```

Example:

```text
Hello Rahul,

Your membership expired on:

14-Dec-2026

Please renew to reactivate your membership.
```

---

# Owner Notification

Whenever a membership expires:

```text
Member:
Rahul Sharma

Phone:
9876543210

Status:
Expired

Expiry Date:
14-Dec-2026
```

Owner receives a WhatsApp notification.

---

# 30-Day Inactive Rule

## Business Rule

```text
Membership Expired
        ↓
No Renewal Recorded
        ↓
30 Days Pass
        ↓
Status Changes To Inactive
```

---

# Important Rule

```text
Registration Fee is charged only once per member's lifetime.
```

Even if a member becomes inactive and returns after several months:

```text
Existing Member
↓
Renewal Workflow
↓
Plan Fee Only
```

No additional registration fee is charged.

---

# Example

## First Admission

```text
Registration Fee = ₹300

Monthly Plan = ₹1200

Total Paid = ₹1500
```

---

## Membership Expires

```text
Expiry Date:
14-Dec-2026
```

Status becomes:

```text
Expired
```

---

## No Renewal For 30 Days

```text
Date:
14-Jan-2027
```

Status becomes:

```text
Inactive
```

---

## Member Returns After Vacation

```text
Return Date:
20-Feb-2027

Monthly Plan:
₹1200
```

System detects:

```text
Member Already Exists
```

Action:

```text
Use Renewal Workflow
```

Charge:

```text
Monthly Plan Fee Only

₹1200
```

No registration fee is charged.

---

# Reporting Updates

The system automatically updates:

```text
Expiry Tracking Sheet

Reports Sheet

Notification Logs Sheet
```

whenever member status changes.

---

# Expected Outcome

The system automatically:

1. Monitors membership expiry dates
2. Sends reminder notifications
3. Sends expiry-day notifications
4. Marks memberships as expired
5. Notifies gym owners
6. Updates reports
7. Converts long-expired members to inactive
8. Preserves member history
9. Allows later reactivation through renewal
10. Prevents duplicate member creation

No manual expiry tracking is required.
