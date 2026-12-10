# Smart Transit Management System

A ServiceNow-based bus transit management application with passenger self-service features for ticket booking, cancellations, complaints, lost and found, and feedback.

> **Project status: In development.** The core tables, sample data, Business Rules, Flow Designer automations, reports/dashboard, and six Service Portal pages have been created. Passenger-facing write access and record-level security are still being validated. This repository documents the implementation; it is not a deployable ServiceNow application export.

## Features

- Passenger, bus, route, schedule, booking, cancellation, complaint, lost-and-found, and feedback management.
- Service Portal with six passenger-facing services: Book a Ticket, View My Bookings, Cancel Booking, Submit Complaint, Lost and Found, and Give Feedback.
- Booking number auto-generation.
- Schedule seat initialization and booking seat validation/decrement logic.
- Cancellation refund calculation and seat-restoration logic.
- Flow Designer notifications for booking and service requests.
- Booking Trends and Complaint Summary reports with a Smart Transit dashboard.

## ServiceNow components

| Area | Implementation |
|---|---|
| Platform | ServiceNow Personal Developer Instance |
| Application | Smart Transit Management System (scoped application) |
| Data | 9 custom tables with reference relationships |
| Automation | Business Rules and Flow Designer |
| User experience | Service Portal pages and standard form/list widgets |
| Reporting | Reports and dashboard visualizations |
| Scripting | Server-side JavaScript (GlideRecord / Business Rules) |

## Data model

1. **Bus** — vehicle details, capacity, availability, and status.
2. **Route** — source, destination, distance, and estimated duration.
3. **Passenger** — passenger profile and mapping to a ServiceNow user.
4. **Schedule** — bus/route references, departure and arrival details, fare, and seat availability.
5. **Ticket Booking** — passenger/schedule references, seats, amount, payment status, and booking status.
6. **Cancellation** — booking reference, reason, refund amount/status, and cancellation status.
7. **Complaint** — passenger/booking references, category, priority, status, and resolution notes.
8. **Lost and Found** — passenger/booking references, item details, location, and claim status.
9. **Feedback** — passenger/booking references, rating, category, comments, and status.

### Main relationships

- Schedule → Bus and Route
- Ticket Booking → Passenger and Schedule
- Cancellation → Ticket Booking
- Complaint → Passenger and Ticket Booking
- Lost and Found → Passenger and Ticket Booking
- Feedback → Passenger and Ticket Booking

## Repository structure

```text
.
├── README.md
└── docs/
    ├── architecture.md
    ├── data-model.md
    ├── implementation-notes.md
    └── testing-checklist.md
```

## Setup / demonstration

This project is configured inside a ServiceNow instance. To reproduce it:

1. Create or access a ServiceNow Personal Developer Instance.
2. Create a scoped application named **Smart Transit Management System**.
3. Create the nine tables and reference fields described in [the data model](docs/data-model.md).
4. Configure the Business Rules and Flow Designer automations documented in [implementation notes](docs/implementation-notes.md).
5. Create the Service Portal pages and connect the six service links.
6. Configure and test table/record ACLs with a non-admin user before exposing the portal.
7. Import sample records and validate the scenarios in [the testing checklist](docs/testing-checklist.md).

Exact field names, choice values, scripts, and instance configuration should be verified against the current ServiceNow application before reuse.

## Security notes

- Do not commit ServiceNow credentials, session tokens, personal passenger data, or private instance URLs.
- Use synthetic data in screenshots and examples.
- Do not grant broad read/write access to all records merely to make portal forms editable.
- Enforce ownership checks server-side and test with a non-admin account.
- A successful admin test does not prove passenger ACLs are correct.

## Current validation status

| Area | Status |
|---|---|
| Nine custom tables and core references | Created |
| Sample data | Added for development |
| Business Rules | Created; end-to-end behavior requires continued validation |
| Flow Designer notifications | Created; outbound email depends on instance configuration |
| Reports and dashboard | Created |
| Six Service Portal service pages | Created and linked from homepage |
| Portal navigation | Back-to-home navigation added to service pages |
| Passenger-specific access | In progress; must pass non-admin tests |
| End-to-end passenger journey | In progress |

## Screenshots

Add sanitized screenshots to a `screenshots/` folder and link them here. Avoid screenshots containing real email addresses, user identifiers, session details, or personal records.

## Author

**Ganesh Nanavath**

GitHub: [GANESH-000](https://github.com/GANESH-000)

---

This project is built for learning and demonstration. It is not a production-ready public transit or payment system.
