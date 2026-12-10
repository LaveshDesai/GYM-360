# Notification Failure Handling Workflow

## Purpose

Define how the system should behave when WhatsApp, Email, Google Sheets, or reporting operations fail.

The goal is simple:

```text
Never Lose Business Data

Never Block Business Operations

Retry Communication Failures
```

---

# Core Design Principle

```text
Members

Memberships

Payments

=
Critical Data
```

```text
WhatsApp

Email

Google Sheets

Reports

=
Secondary Services
```

If notifications fail:

```text
Business Data Must Still Be Saved
```

---

# Example Scenario

```text
Admission Form Submitted
```

System Actions:

```text
Create Member ✅

Create Membership ✅

Create Payment ✅

Generate Receipt ✅

Send WhatsApp ❌

Send Email ❌
```

Result:

```text
Admission Successful
```

Member must never be deleted because notifications failed.

---

# High-Level Failure Handling Architecture

```mermaid
flowchart TD

A[Business Event]

A --> B[Create Business Records]

B --> C[(PostgreSQL)]

C --> D[Notification Engine]

D --> E[WhatsApp]

D --> F[Email]

D --> G[Google Sheets]

E --> H{Success?}

F --> I{Success?}

G --> J{Success?}

H -->|No| K[Retry Queue]

I -->|No| K

J -->|No| K

K --> L[Retry Process]

L --> M[Notification Logs]
```

---

# Notification Lifecycle

```mermaid
flowchart LR

A[PENDING]

A --> B[SENT]

A --> C[FAILED]

C --> D[RETRY 1]

D --> E[RETRY 2]

E --> F[RETRY 3]

F --> G[FINAL FAILURE]
```

---

# Notification Statuses

## PENDING

```text
Notification Created

Waiting To Be Sent
```

---

## SENT

```text
Successfully Delivered
```

---

## FAILED

```text
First Delivery Attempt Failed
```

---

## FINAL FAILURE

```text
Maximum Retry Attempts Reached
```

---

# Retry Strategy

## Retry 1

```text
5 Minutes Later
```

---

## Retry 2

```text
30 Minutes Later
```

---

## Retry 3

```text
24 Hours Later
```

---

## After Retry 3

```text
Mark As Final Failure
```

No further automatic retries.

---

# WhatsApp Failure Handling

```text
WhatsApp Failed
```

System Action:

```text
Save Failure Log

Retry Automatically
```

---

# Email Failure Handling

```text
Email Failed
```

System Action:

```text
Save Failure Log

Retry Automatically
```

---

# Google Sheets Failure Handling

```text
Google Sheets Update Failed
```

System Action:

```text
Save Failure Log

Retry Automatically
```

---

# Reporting Failure Handling

```text
Report Generation Failed
```

System Action:

```text
Save Failure Log

Retry Automatically
```

---

# Fallback Strategy

## Membership Activated

Primary:

```text
WhatsApp
```

Failure:

```text
Retry
```

Secondary:

```text
Email
```

---

## Renewal Confirmation

Primary:

```text
WhatsApp
```

Failure:

```text
Retry
```

Secondary:

```text
Email
```

---

## Receipt Delivery

Primary:

```text
Email
```

Failure:

```text
Retry
```

---

# Notification Logging

Every notification attempt must be logged.

Examples:

```text
Membership Activated

Renewal Confirmation

Expiry Reminder

Monthly Business Summary
```

---

# Logged Information

```text
Notification ID

Recipient Type

Notification Type

Channel

Attempt Number

Status

Timestamp
```

---

# Owner Visibility

Notification failures should appear in the next scheduled owner report.

Example:

```text
Notification Summary

Sent:
120

Failed:
3

Pending Retry:
2
```

Do not send separate WhatsApp alerts for notification failures.

---

# Client-Friendly Sequence Diagram

```mermaid
sequenceDiagram

participant N as n8n
participant DB as PostgreSQL
participant WA as WhatsApp
participant EM as Email

N->>DB: Create Admission Data

DB-->>N: Success

N->>WA: Send WhatsApp

alt WhatsApp Success

WA-->>N: Delivered

N->>DB: Mark Notification SENT

else WhatsApp Failure

WA-->>N: Failed

N->>DB: Mark Notification FAILED

N->>DB: Add To Retry Queue

end

N->>EM: Send Email

alt Email Success

EM-->>N: Delivered

N->>DB: Mark Notification SENT

else Email Failure

EM-->>N: Failed

N->>DB: Mark Notification FAILED

N->>DB: Add To Retry Queue

end
```

---

# Business Rules

## Rule 1

```text
Never Roll Back Business Data
```

If notifications fail:

```text
Do NOT Delete

Member

Membership

Payment
```

---

## Rule 2

```text
Communication Failures
=
Recoverable Errors
```

---

## Rule 3

```text
Maximum Retry Attempts

=
3
```

---

## Rule 4

```text
Every Attempt Must Be Logged
```

---

## Rule 5

```text
Use Fallback Channels Where Possible
```

Example:

```text
WhatsApp Failed

↓

Email Available

↓

Send Email
```

---

# Expected Outcome

The system should:

- Never lose member records
- Never lose payment records
- Retry failed notifications automatically
- Maintain notification history
- Support fallback communication channels
- Continue operating even when external services fail

Result:

```text
Business Operations Continue

Notifications Recover Automatically
```
