# Implementation Notes

## Platform setup

- ServiceNow Personal Developer Instance.
- Scoped application: Smart Transit Management System.
- Application scope shown during development: `x_227406_smart_1`.
- Custom table names use the application's scoped naming convention. Confirm exact names in System Definition > Tables before reuse.

## Business Rules implemented during development

1. **Initialize Available Seats** — initializes a Schedule's available seats from its total seats.
2. **Auto Numbering** — Ticket Booking number field generates booking identifiers.
3. **Reduce Available Seats** — validates requested seat count and reduces schedule availability when a booking is inserted.
4. **Restore Available Seats** — restores seats when a cancellation is approved.
5. **Calculate Cancellation Refund** — calculates a refund from schedule fare and booked seat count for approved cancellations.

These rules were built and tested in a development instance. Review execution order, duplicate updates, transaction safety, and approval-state transitions before production use. In particular, ensure seats are not restored more than once and are not deducted for unapproved or unpaid bookings.

## Flow Designer

Flows created during development include:

- Booking approval/update and booking notification.
- Cancellation notification.
- Complaint registration/update and notification.
- Lost and Found registration notification was planned; verify whether it is active in the instance.

Outbound email delivery depends on ServiceNow email configuration.

## Service Portal

Pages created:

- `smart_transit_home`
- `bus_ticket_booking`
- `my_bookings`
- `cancel_booking`
- `submit_complaint`
- `lost_and_found`
- `give_feedback`

The homepage contains six service links. Service pages include a Back to Home navigation link.

## ACL and identity work

A Passenger reference field to `sys_user` is used to associate a Passenger record with a ServiceNow login. The intended design is automatic or controlled user-to-passenger mapping and server-side ownership checks.

ACL work was still being debugged during documentation. Do not assume all non-admin create/read/write paths are correct. Test each operation with a dedicated non-admin user and confirm that one user cannot access another user's bookings or requests.

## Exporting the application

The repository does not contain the complete scoped application export. Use ServiceNow's supported application export/source control mechanism to export the actual application artifacts. Review exported files for secrets, personal data, and instance-specific values before committing them.
