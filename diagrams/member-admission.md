# Member Admission Workflow

```mermaid
sequenceDiagram

Receptionist->>WhatsApp: Add Member Details

WhatsApp->>n8n: Trigger Workflow

n8n->>PostgreSQL: Check Duplicate Member

PostgreSQL-->>n8n: No Match Found

n8n->>n8n: Generate Member ID

n8n->>n8n: Generate Receipt Number

n8n->>n8n: Calculate Expiry Date

n8n->>PostgreSQL: Save Member Record

n8n->>PostgreSQL: Save Membership

n8n->>PostgreSQL: Save Payment

n8n->>Google Sheets: Update Reports

n8n->>PDF Generator: Generate Receipt

n8n->>Email Service: Send Receipt

n8n->>WhatsApp: Send Confirmation
```

## Example

New member joins.

- Name: Rahul Sharma
- Phone: 9876543210
- Plan: Monthly
- Amount: ₹1200

System automatically:

1. Creates member
2. Creates payment entry
3. Generates receipt
4. Sends email
5. Updates reports
