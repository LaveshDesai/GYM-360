# Gym Automation System

An automation-first system for running gym operations through WhatsApp, automated workflows, and scheduled notifications.

The goal is not to build another gym dashboard.

The goal is to reduce the manual work involved in managing memberships, renewals, receipts, reminders, and reporting.

---

## Why

Many small and medium gyms still manage operations using:

- Excel sheets
- WhatsApp chats
- Paper receipts
- Manual reminders
- Manual revenue tracking

As member count grows, these processes become time-consuming and error-prone.

This project aims to automate routine gym operations while keeping the workflow simple for gym owners and reception staff.

Instead of updating spreadsheets manually, staff perform actions through WhatsApp and the system handles the rest.

---

## Objectives

The system should allow a gym to operate its membership lifecycle with minimal manual intervention.

Key objectives:

- Reduce receptionist workload
- Eliminate manual sheet updates
- Automate receipt generation
- Automate membership tracking
- Automate expiry notifications
- Generate business reports automatically
- Maintain a centralized database
- Provide a foundation for future SaaS expansion

---

## Core Principle

PostgreSQL is the source of truth.

Google Sheets is a reporting layer.

n8n is the automation engine.

WhatsApp is the operational interface.

Email is the formal communication channel.

AI assists with data extraction and reporting.

---

## System Overview

Receptionist / Gym Owner

↓ WhatsApp

n8n Automation Engine

↓
PostgreSQL

↓
Google Sheets

↓
Email & Notifications

---

## Core Workflows

### Member Admission

Receptionist submits member information.

Example:

Name: Rahul Sharma

Phone: 9876543210

Email: rahul@gmail.com

Plan: Monthly

Amount: 1200

Payment Method: Cash

The system automatically:

- Validates member data
- Generates Member ID
- Generates Receipt ID
- Calculates expiry date
- Creates membership record
- Creates payment record
- Generates PDF receipt
- Updates reports
- Sends email confirmation
- Sends WhatsApp confirmation

---

### Membership Renewal

Receptionist submits a renewal request.

Example:

renew 9876543210 monthly 1200 cash

The system:

- Finds existing member
- Checks membership status
- Updates expiry date
- Creates payment record
- Generates new receipt
- Sends confirmation
- Updates reports

Members are never recreated during renewal.

---

### Membership Expiry Notifications

The system automatically identifies memberships that:

- Expire in 3 days
- Expire today
- Have already expired

Notifications are sent through:

- WhatsApp
- Email

The owner also receives a summary of expiring memberships.

---

### Receipt Generation

A payment receipt is generated for:

- New admissions
- Membership renewals

Receipts contain:

- Receipt Number
- Member Name
- Membership Plan
- Amount Paid
- Payment Method
- Membership Dates

Receipts are delivered through email.

---

### Reporting

Weekly Report:

- New Members
- Renewals
- Expired Memberships

Bi-Weekly Report:

- Membership Revenue
- Collection Summary
- Outstanding Dues

Monthly Report:

- Revenue
- Active Members
- Renewals
- Membership Growth

---

## Google Sheets Structure

The reporting spreadsheet contains:

### Members

Master member information.

### Memberships

Membership status and expiry information.

### Payments

Payment history.

### Expiring Members

Upcoming expirations requiring follow-up.

### Reports

Business summaries and metrics.

### Notification Logs

History of reminders and notifications.

---

## Technology Stack

| Area | Tool |
|--------|--------|
| Diagrams | Mermaid |
| Version Control | GitHub |
| Automation | n8n |
| Database | PostgreSQL |
| Reporting | Google Sheets |
| Notifications | WhatsApp Cloud API |
| Email | Gmail SMTP |
| AI | OpenAI API |
| PDF Generation | HTML → PDF |
| Deployment | Docker |

---

## Architecture Goals

The system should be:

- Simple to operate
- Cost efficient
- Automation-first
- Scalable
- Maintainable
- Vendor independent

The initial focus is operational efficiency rather than complex software features.

---

## Current Scope

Included:

- Member Admission
- Membership Renewal
- Membership Tracking
- Receipt Generation
- WhatsApp Notifications
- Email Notifications
- Weekly Reports
- Revenue Reports
- PostgreSQL Database
- Google Sheets Reporting


---

## Success Criteria

The project is successful if a gym can manage:

- Admissions
- Renewals
- Payments
- Notifications
- Reporting

without relying on manual spreadsheet maintenance.

The main question this project aims to answer is:

"Can a gym run its day-to-day membership operations using automation rather than manual administrative processes?"

If the answer is yes, the system becomes a foundation for future expansion into a complete gym SaaS platform.
