# Data Model

The application contains nine custom tables.

| Table | Purpose | Main references |
|---|---|---|
| Bus | Vehicle details, type, capacity, availability, status | — |
| Route | Source, destination, distance, estimated duration | — |
| Passenger | Passenger profile and ServiceNow user mapping | User (sys_user) |
| Schedule | Trip timing, fare, total and available seats | Bus, Route |
| Ticket Booking | Passenger booking, seat count, amount, payment and booking status | Passenger, Schedule |
| Cancellation | Cancellation request and refund tracking | Ticket Booking |
| Complaint | Passenger complaint and resolution tracking | Passenger, Ticket Booking |
| Lost and Found | Lost/found item reporting and claim tracking | Passenger, Ticket Booking |
| Feedback | Passenger rating and comments | Passenger, Ticket Booking |

## Relationship summary

```text
Bus ----< Schedule >---- Route
              |
              v
       Ticket Booking >---- Passenger
              |
              v
         Cancellation

Passenger ----< Complaint
Passenger ----< Lost and Found
Passenger ----< Feedback
```

## Important fields

### Bus
Bus name, registration number, bus type, total seats, available seats, status, and AC availability.

### Route
Route name, source, destination, distance, estimated duration, and status.

### Passenger
Full name, email, phone, gender, date of birth, address, status, and a reference to the ServiceNow user.

### Schedule
Bus, route, departure date/time, arrival time, total seats, available seats, fare, and status.

### Ticket Booking
Passenger, schedule, booking date, number of seats, total amount, payment status, and booking status. The booking number is auto-generated.

### Cancellation
Booking, cancellation date/reason, refund amount/status, and cancellation status.

### Complaint
Passenger, booking, subject, description, category, priority, status, resolution notes, and resolved date.

### Lost and Found
Passenger, booking, item name/description, location, reported date, item status, claim status, and resolution notes.

### Feedback
Passenger, booking, rating, category, comments, feedback date, and status.

> Verify exact dictionary names and choice values in the target ServiceNow instance before importing scripts or building integrations.
