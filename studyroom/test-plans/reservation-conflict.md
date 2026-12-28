# SRA-5 – Reservation conflict test plan

Scope: planned checks for room reservation logic. No live application test has been executed.

| Scenario | Setup / action | Expected outcome |
|---|---|---|
| Free future slot | Room R1, 10:00–11:00, submit once | One booking ID; confirmation includes room and time |
| Existing overlap | R1 booked 10:00–11:00, request 10:30–11:30 | Conflict; no second record |
| Concurrent request | Two student sessions submit the same free slot concurrently | Exactly one successful reservation, other receives conflict |
| Adjacent slot | R1 booked 10:00–11:00, request 11:00–12:00 | Accepted if otherwise available |

Implementation consideration: validate future slots and use an atomic database transaction for conflicts. Verify stored booking count after each case.

Jira: SRA-5; simulated blocker SRA-9.
