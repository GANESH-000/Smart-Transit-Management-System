# System Architecture

## Overview

Smart Transit Management System is implemented as a scoped application on the ServiceNow platform. Its main layers are:

1. **Service Portal** — passenger-facing pages for booking, viewing bookings, cancellations, complaints, lost and found, and feedback.
2. **Application data layer** — nine custom tables connected through reference fields.
3. **Business logic** — Business Rules for booking validation, seat availability, numbering, and cancellation/refund handling.
4. **Process automation** — Flow Designer flows for booking and service-request updates and notifications.
5. **Reporting** — Booking Trends and Complaint Summary visualizations on the Smart Transit Management Dashboard.

## High-level flow

```text
Passenger / Authenticated User
          |
          v
    Service Portal
          |
          v
 Passenger and Booking Records
          |
          +------> Business Rules
          |          |
          |          +--> Seat validation and availability
          |          +--> Booking/cancellation calculations
          |
          +------> Flow Designer
          |          |
          |          +--> Record updates
          |          +--> Email notifications (instance email configuration required)
          |
          v
 Reports and Dashboard
```

## Data relationships

- Schedule references Bus and Route.
- Ticket Booking references Passenger and Schedule.
- Cancellation references Ticket Booking.
- Complaint, Lost and Found, and Feedback reference Passenger and may reference Ticket Booking.

## Security boundary

Passenger-facing access must be enforced with ServiceNow table and record ACLs. The intended rule is that authenticated users can create permitted service requests and access only records associated with their own Passenger profile. This behavior remains subject to non-admin validation; do not treat the current configuration as production-ready.

## Deployment note

This repository contains documentation, not a complete ServiceNow application package. Export the scoped application from ServiceNow using supported application-source/export mechanisms before attempting deployment to another instance.
