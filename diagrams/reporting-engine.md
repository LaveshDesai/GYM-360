# Reporting Engine

```mermaid
flowchart TD

A[Cron Jobs]

A --> B[Daily Expired Member Report]

A --> C[Weekly Membership Report]

A --> D[Bi Weekly Revenue Report]

A --> E[Monthly Analytics]

B --> F[Owner WhatsApp]

C --> F

D --> F

E --> F
```

## Reports

### Daily

Only expired memberships.

### Weekly

- New Members
- Renewals
- Expirations

### Every 15 Days

- Revenue
- Collection Rate
- Outstanding Dues

### Monthly

- Growth
- Revenue
- Retention
