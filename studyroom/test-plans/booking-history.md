# SRA-6 – Booking history test plan

Scope: planned checks for the My Bookings feature. These are test specifications, not executed results.

| Scenario | Setup / action | Expected outcome |
|---|---|---|
| Owner visibility | Student A has active booking A1; student B has booking B1 | A sees A1 only, not B1 |
| Ordering | Two upcoming bookings at 14:00 and 10:00 | 10:00 listed first |
| Empty state | Student without current reservations | Clear explanatory empty state |
| Cancelled reservation | Student has a cancelled booking | Cancelled item excluded from active list |
| Unauthorized request | Query booking list with no signed-in identity | Authentication required |

Implementation consideration: derive student identity from authenticated session, not a client-supplied ID. Return active future records in start-time order.

Jira: SRA-6.
