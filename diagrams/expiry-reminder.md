# Expiry Reminder Workflow

```mermaid
sequenceDiagram

Scheduler->>PostgreSQL: Find Expiring Members

PostgreSQL-->>Scheduler: List Returned

Scheduler->>WhatsApp API: Send Expiry Reminder

Scheduler->>Email Service: Send Expiry Email

Scheduler->>Notification Logs: Record Notification

Notification Logs-->>Scheduler: Success
```

## Message Types

### 3 Day Reminder

```text
Your membership expires in 3 days.
```

### Expiry Day

```text
Your membership expires today.
```

### Expired

```text
Your membership has expired.
```
