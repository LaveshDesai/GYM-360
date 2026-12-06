# Membership Renewal Workflow

```mermaid
flowchart TD

A[Renew Request]

A --> B[Find Member]

B --> C{Member Exists?}

C -->|No| D[Return Error]

C -->|Yes| E[Check Current Expiry]

E --> F{Membership Active?}

F -->|Yes| G[Current Expiry + Plan Duration]

F -->|No| H[Today + Plan Duration]

G --> I[Update Membership]

H --> I

I --> J[Create Payment Record]

J --> K[Generate Receipt]

K --> L[Send Email]

K --> M[Send WhatsApp Confirmation]

J --> N[Update Reports]
```

## Renewal Rule

If membership is active:

```text
New Expiry = Current Expiry + Plan Duration
```

If membership expired:

```text
New Expiry = Today + Plan Duration
```
