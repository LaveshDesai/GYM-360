# Membership Notification Engine

```mermaid
flowchart TD

A[Daily Scheduler 8 AM]

A --> B[Query PostgreSQL]

B --> C{Membership Status}

C -->|Expires in 3 Days| D[Send WhatsApp Reminder]

C -->|Expires in 3 Days| E[Send Email Reminder]

C -->|Expires Today| F[Send WhatsApp Alert]

C -->|Expires Today| G[Send Email Alert]

C -->|Already Expired| H[Send Expired Membership Notice]

C -->|Already Expired| I[Send Expired Membership Email]

D --> J[Notification Logs]

E --> J

F --> J

G --> J

H --> J

I --> J
```

## Reminder Schedule

### 3 Days Before

Reminder message.

### Expiry Day

Urgent notice.

### 1 Day After Expiry

Expired notice.
