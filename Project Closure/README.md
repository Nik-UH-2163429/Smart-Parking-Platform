# Project closure report

November 5, 2026 · Initial report

## What the team completed

The team planned a Houston pilot where drivers could find a garage, check availability and pay for parking. The [project charter](../Charters%20and%20Stakeholder%20Analysis/Project_Charter.md) sets the scope. The [sprint plan](../Project%20Plan%20Updates/backlog-sprint-update.md) breaks the work into five stages.

The team estimated staffing and costs, assigned responsibilities and set a schedule for reviewing risks and reporting progress.

## What still needs testing

The platform has not been deployed. A pilot would show how reliably the garage reports open spaces, whether payments and directions work, and where drivers need help. The team would also compare actual hours and costs with the [budget](../Resources%20and%20Budget/README.md).

## Lessons learned

- Define what a reservation guarantees before designing checkout. A space in a garage and a specific numbered stall require different inventory data.
- Give each task one owner and review delays at weekly check-ins.
- Keep a copy of the backlog after each sprint. When the Trello trial expired, the team had to rely on screenshots and project notes.

## Houston pilot

Start with sign-in, garage search and availability at one garage. Add live occupancy data, payments and navigation in stages. Review test results and feedback from drivers and garage staff after each sprint.

**Last-space test.** Have two drivers request the last space for the same time. Only one should receive a confirmation and a charge. The dashboard should show zero spaces left. Cancel the booking twice and verify that exactly one space reopens.

Before expanding, compare the booking record, payment and space count. Resolve any discrepancies with the operator.

[Back to the project index](../README.md)
