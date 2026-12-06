# System Overview

```mermaid
flowchart TD

A[Receptionist / Gym Owner]

A --> B[WhatsApp]

B --> C[n8n Automation Engine]

C --> D[(PostgreSQL)]

C --> E[Google Sheets]

C --> F[Email Service]

C --> G[PDF Receipt Generator]

C --> H[AI Message Parser]

D --> E

D --> I[Reports]

D --> J[Notifications]
```

## Purpose

High-level architecture of the Gym Automation System.

### Components

- WhatsApp = Input Channel
- n8n = Automation Engine
- PostgreSQL = Source of Truth
- Google Sheets = Reporting Layer
- Email = Communication Layer
- AI Parser = Structured Data Extraction
