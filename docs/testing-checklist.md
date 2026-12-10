# Testing Checklist

Run these tests with a dedicated non-admin test user. Record actual outcomes before marking a feature complete.

## Identity and access

- [ ] Authenticated user can open the Service Portal.
- [ ] A Passenger record is mapped to the correct ServiceNow user.
- [ ] User cannot read another passenger's records.
- [ ] User cannot update another passenger's records.
- [ ] User cannot submit a booking or request for another passenger.

## Booking

- [ ] Booking form opens and fields are editable.
- [ ] User can select an eligible schedule.
- [ ] Valid seat count is accepted.
- [ ] Invalid or excessive seat count is rejected.
- [ ] Booking number is generated.
- [ ] Schedule available seats change exactly once.
- [ ] My Bookings shows only the logged-in passenger's bookings.

## Cancellation

- [ ] User can request cancellation for their own booking.
- [ ] User cannot cancel another passenger's booking.
- [ ] Approval/rejection behaves as intended.
- [ ] Refund amount is correct.
- [ ] Seats are restored exactly once.
- [ ] Cancellation notification is sent when email is configured.

## Other passenger services

- [ ] Complaint can be submitted and viewed by its owner.
- [ ] Lost and Found report can be submitted and viewed by its owner.
- [ ] Feedback can be submitted and viewed by its owner.

## Reporting and notifications

- [ ] Booking Trends report displays expected data.
- [ ] Complaint Summary report displays expected data.
- [ ] Dashboard widgets load.
- [ ] Flow Designer notifications trigger as expected.
- [ ] Outbound email delivery is verified in the instance.

## Release readiness

- [ ] No real passenger data or credentials are committed.
- [ ] ACL tests pass with a non-admin user.
- [ ] Duplicate seat deductions/restorations are ruled out.
- [ ] All six portal links work.
- [ ] Screenshots are sanitized before publishing.
