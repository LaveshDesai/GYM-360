# WhatsApp Communication Templates

## Purpose

Define all WhatsApp communications used by the Gym Automation System.

### Design Principles

```text
WhatsApp
=
Short
=
Actionable
=
Low Cost
=
Easy To Read
```

Detailed information should be sent through:

```text
Email
Google Sheets
```

instead of WhatsApp.

---

# Communication Matrix

| Recipient | Event | WhatsApp Required |
|------------|------------|------------|
| Member | Membership Activated | ✅ |
| Member | Renewal Confirmation | ✅ |
| Member | Expiry Reminder | ✅ |
| Member | Expires Today | ✅ |
| Member | Membership Expired | ✅ |
| Gym Owner | Daily Summary | ✅ |
| Gym Owner | Weekly Summary | ✅ |
| Gym Owner | Revenue Summary | ✅ |
| Gym Owner | Full Member Reports | ❌ |

---

# Member Communications

## 1. Membership Activated

### Trigger

```text
New Admission Completed
```

### Recipient

```text
Member
```

### Template

```text
🏋️ MS Fitness

Hello {{member_name}},

Your membership has been successfully activated.

Member ID: {{member_id}}

Plan: {{plan}}

Expiry Date: {{expiry_date}}

Thank you for choosing MS Fitness.
```

---

## 2. Renewal Confirmation

### Trigger

```text
Membership Renewed
```

### Recipient

```text
Member
```

### Template

```text
🏋️ MS Fitness

Hello {{member_name}},

Your membership has been renewed successfully.

Plan: {{plan}}

New Expiry Date: {{expiry_date}}

Thank you.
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

### Template

```text
🏋️ MS Fitness

Hello {{member_name}},

Your membership will expire on:

{{expiry_date}}

Please renew before expiry to continue using gym services.
```

---

## 4. Expires Today

### Trigger

```text
Membership Expires Today
```

### Recipient

```text
Member
```

### Template

```text
🏋️ MS Fitness

Hello {{member_name}},

Your membership expires today.

Please renew to avoid service interruption.
```

---

## 5. Membership Expired

### Trigger

```text
Membership Expired
```

### Recipient

```text
Member
```

### Template

```text
🏋️ MS Fitness

Hello {{member_name}},

Your membership expired on:

{{expiry_date}}

Please renew to reactivate your membership.
```

---

# Gym Owner Communications

## Important Rule

```text
WhatsApp must only contain summary information.

No large member lists.

No detailed reports.
```

Detailed reports should be available through:

```text
Email
Google Sheets
```

---

# Daily Membership Summary

### Trigger

```text
Every Day
```

### Recipient

```text
Gym Owner
```

### Template

```text
📊 MS Fitness Daily Summary

Expiring Soon: {{expiring_soon}}

Expires Today: {{expires_today}}

Expired: {{expired}}

Inactive: {{inactive}}
```

---

# Weekly Membership Summary

### Trigger

```text
Every Week
```

### Recipient

```text
Gym Owner
```

### Template

```text
📈 MS Fitness Weekly Summary

New Members: {{new_members}}

Renewals: {{renewals}}

Expired: {{expired}}
```

---

# Revenue Summary

### Trigger

```text
Every 15 Days
```

### Recipient

```text
Gym Owner
```

### Template

```text
💰 Revenue Summary

Period:

{{start_date}} - {{end_date}}

Total Revenue:

₹{{revenue}}
```

---

# Monthly Business Summary

### Trigger

```text
Every Month
```

### Recipient

```text
Gym Owner
```

### Template

```text
📊 Monthly Business Summary

Active Members: {{active}}

Inactive Members: {{inactive}}

New Members: {{new_members}}

Renewals: {{renewals}}

Revenue: ₹{{revenue}}
```

---

# Communication Flow

```mermaid
flowchart TD

A[Event Occurs]

A --> B{Who Receives?}

B -->|Member| C[Membership Notification]

B -->|Gym Owner| D[Business Summary]

C --> E[WhatsApp]

D --> E

E --> F[Delivered]
```

---

# Cost Optimization Rules

## Rule 1

```text
One notification per event
```

Avoid duplicate messages.

---

## Rule 2

```text
WhatsApp
=
Summary Only
```

---

## Rule 3

```text
Detailed Reports
=
Email
=
Google Sheets
```

---

## Rule 4

```text
Member Lists
=
Never sent through WhatsApp
```

---

## Rule 5

```text
Send only actionable messages
```

Examples:

```text
✅ Membership Activated

✅ Renewal Confirmation

✅ Expiry Reminder

✅ Membership Expired

❌ Detailed Member Lists

❌ Large Reports

❌ Repeated Notifications
```

---

# Final Principle

```text
WhatsApp

=
Alerts
=
Reminders
=
Summaries

Email

=
Receipts
=
Detailed Reports

Google Sheets

=
Operational Reporting
```
