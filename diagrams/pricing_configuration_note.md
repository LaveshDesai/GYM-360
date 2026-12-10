## Pricing Configuration Design Note

Pricing Configuration is a reference table used by n8n during admission and renewal workflows.

The table is not directly connected to other tables through foreign keys.

Instead:

```text
n8n
↓
Reads Pricing Configuration
↓
Calculates Fees
↓
Creates Payment Records
```

This allows gym owners to update:

- Registration Fee
- Monthly Plan
- Quarterly Plan
- Half-Yearly Plan
- Yearly Plan

without modifying workflows or database schema.

Example:

Monthly Plan

```text
1200 → 1500
```

Only the configuration value changes.

No workflow updates are required.
