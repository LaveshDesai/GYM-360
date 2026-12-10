# Notification Design Workflow

## Purpose

Define when notifications are triggered, who receives them, and through which communication channel they are delivered.

This document does not define message content.

Message templates are maintained separately.

---

# Communication Channels

| Channel | Purpose |
|----------|----------|
| WhatsApp | Alerts, Reminders, Summaries |
| Email | Receipts, Detailed Reports |

---

# High-Level Notification Architecture

```mermaid
flowchart TD

A[Business Event]

A --> B[n8n Notification Engine]

B --> C{Notification Type}

C --> D[WhatsApp]

C --> E[Email]

D --> F[Member]

D --> G[Gym Owner]

E --> F

E --> G
```

---

# Notification Events

```mermaid
flowchart TD

A[Business Event]

A --> B[New Admission]

A --> C[Membership Renewal]

A --> D[3 Days Before Expiry]

A --> E[Expiry Day]

A --> F[Membership Expired]

A --> G[Daily Expired Members Report]

A --> H[Daily Renewed Members Report]

A --> I[Monthly Business Summary]
```

---

# Member Notification Workflow

## 1. New Admission

### Trigger

```text
Admission Successfully Completed
```

### Recipient

```text
Member
```

### Channels

```text
WhatsApp
Email
```

### Notifications

```text
Membership Activated

Admission Receipt
```

---

## 2. Membership Renewal

### Trigger

```text
Renewal Successfully Completed
```

### Recipient

```text
Member
```

### Channels

```text
WhatsApp
Email
```

### Notifications

```text
Renewal Confirmation

Renewal Receipt
```

---

## 3. Expiry Reminder

### Trigger

```text
3 Days Before Expiry
```

### Recipient

```text
Member
```

### Channels

```text
WhatsApp
```

### Notifications

```text
Membership Expiry Reminder
```

---

## 4. Expiry Day

### Trigger

```text
Membership Expires Today
```

### Recipient

```text
Member
```

### Channels

```text
WhatsApp
```

### Notifications

```text
Membership Expires Today
```

---

## 5. Membership Expired

### Trigger

```text
Membership Status Changes To Expired
```

### Recipient

```text
Member
```

### Channels

```text
WhatsApp
```

### Notifications

```text
Membership Expired
```

---

# Gym Owner Notification Workflow

## 1. Daily Expired Members Report

### Trigger

```text
Daily Scheduler
```

### Recipient

```text
Gym Owner
```

### Channel

```text
Email
```

### Content

```text
Detailed List Of Expired Members
```

---

## 2. Daily Renewed Members Report

### Trigger

```text
Daily Scheduler
```

### Recipient

```text
Gym Owner
```

### Channel

```text
Email
```

### Content

```text
Detailed List Of Renewed Members
```

---

## 3. Monthly Business Summary

### Trigger

```text
Last Day Of Month
```

### Recipient

```text
Gym Owner
```

### Channel

```text
Email
```

### Content

```text
Business Summary Metrics
```

---

# End-to-End Notification Sequence

```mermaid
sequenceDiagram

participant M as Member
participant N as n8n
participant WA as WhatsApp
participant EM as Email
participant O as Gym Owner

alt New Admission

N->>WA: Membership Activated

N->>EM: Admission Receipt

WA-->>M: Notification Delivered

EM-->>M: Receipt Delivered

end

alt Membership Renewal

N->>WA: Renewal Confirmation

N->>EM: Renewal Receipt

WA-->>M: Notification Delivered

EM-->>M: Receipt Delivered

end

alt Expiry Reminder

N->>WA: Expiry Reminder

WA-->>M: Notification Delivered

end

alt Expiry Day

N->>WA: Expiry Today

WA-->>M: Notification Delivered

end

alt Membership Expired

N->>WA: Membership Expired

WA-->>M: Notification Delivered

end

alt Daily Owner Report

N->>EM: Expired Members Report

N->>EM: Renewed Members Report

EM-->>O: Report Delivered

end

alt Monthly Summary

N->>EM: Monthly Business Summary

EM-->>O: Report Delivered

end
```

---

# Notification Rules

## Members

```text
Admission
→ WhatsApp + Email

Renewal
→ WhatsApp + Email

Expiry Reminder
→ WhatsApp Only

Expires Today
→ WhatsApp Only

Expired
→ WhatsApp Only
```

---

## Gym Owner

```text
Daily Expired Members Report
→ Email Only

Daily Renewed Members Report
→ Email Only

Monthly Business Summary
→ Email Only
```

---

# Design Principle

```text
WhatsApp
=
Urgent Alerts
=
Immediate Actions

Email
=
Receipts
=
Detailed Reports
=
Business Analytics
```

This minimizes WhatsApp costs while ensuring detailed information is always available through email.
