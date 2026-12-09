---

# Meta Template Approval Requirements

## Important

In production, most business-initiated WhatsApp messages require a Meta-approved template before they can be sent. Meta reviews templates before allowing businesses to use them. 【1-be1a20】【2-66843b】

---

# Templates Requiring Meta Approval

## Member Notifications

### Membership Activated

```text
Requires Meta Approval
```

Reason:

```text
Business-initiated message
```

---

### Renewal Confirmation

```text
Requires Meta Approval
```

Reason:

```text
Business-initiated message
```

---

### Expiry Reminder

```text
Requires Meta Approval
```

Reason:

```text
Business-initiated reminder
```

---

### Expires Today

```text
Requires Meta Approval
```

Reason:

```text
Business-initiated reminder
```

---

### Membership Expired

```text
Requires Meta Approval
```

Reason:

```text
Business-initiated notification
```

---

# Gym Owner Notifications

### Daily Membership Summary

```text
Requires Meta Approval
```

Reason:

```text
Automated business notification
```

---

### Weekly Membership Summary

```text
Requires Meta Approval
```

Reason:

```text
Automated business notification
```

---

### Revenue Summary

```text
Requires Meta Approval
```

Reason:

```text
Automated business notification
```

---

### Monthly Business Summary

```text
Requires Meta Approval
```

Reason:

```text
Automated business notification
```

---

# Template Category Recommendation

Most of our gym notifications should be created as:

```text
Utility Templates
```

Examples:

```text
Membership Activated

Renewal Confirmation

Expiry Reminder

Membership Expired

Owner Summary Reports
```

Utility templates are intended for transactional and account-related notifications. 【3-4c1a88】

---

# During Development

Use:

```text
Meta Test Number
```

and test templates.

Template approval becomes important when moving to production and sending messages through the gym's actual WhatsApp Business account. 【1-be1a20】【2-66843b】

---

# Design Rule

Before building any production workflow:

```text
Create Template
        ↓
Submit To Meta
        ↓
Get Approval
        ↓
Use In n8n Workflow
```

Approved templates can then be reused across all gym workflows. 【1-be1a20】【4-86baf9】
