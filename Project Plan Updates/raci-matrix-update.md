# Responsibility matrix (RACI)

Smart Parking Platform · October 15, 2026 · Version 1.2

The five roles cover 22 activities. The team kept the original 14 assignments and added eight tasks for account access, maps, alerts, payments, reporting, tracking and release checks.

## Project team

| Team Member | Role | Abbreviation |
|---|---|---|
| Luke Filyk | Project Manager | PM |
| David Juro | Software Developer | DEV |
| Jonathan Flores | UI/UX Designer | UX |
| Jose Santos | QA Tester | QA |
| Parker Boles | DevOps Engineer | OPS |

## Reading the matrix

**R** performs the work. **A** approves it. **C** gives input before a decision. **I** receives the outcome. Each row has one accountable person and at least one person responsible. **A/R** means the same person does both.

| Project Activity | PM | DEV | UX | QA | OPS |
|---|---|---|---|---|---|
| Requirements Gathering | A/R | C | C | I | I |
| Project Schedule & Budget | A/R | C | I | I | C |
| Risk Management | A/R | C | I | C | C |
| User Interface Design | A | C | R | C | I |
| System Architecture | A | R | C | C | C |
| Parking Availability Features | A | R | C | C | I |
| Database Development | A | R | I | C | C |
| API Integration | A | R | I | C | C |
| Functional Testing | A | C | I | R | C |
| Security & Performance Testing | A | C | I | R | C |
| Cloud Infrastructure Setup | A | C | I | C | R |
| Deployment & Release | A | C | I | C | R |
| Stakeholder Communication | A/R | I | I | I | I |
| Final Documentation & Handover | A/R | C | C | C | C |
| User & Operator Authentication | A | R | C | C | I |
| Access Control & Permissions | A | R | I | C | C |
| Interactive Parking Map | A | R | C | C | I |
| Parking Notifications | A | R | C | C | I |
| Payment Processing & Error Handling | A | R | I | C | C |
| Occupancy & Financial Reporting | A | R | C | C | I |
| GitHub Backlog & Sprint Tracking | A/R | C | I | I | C |
| Deployment Verification | A | C | I | C | R |

## Work breakdown by role

| WBS Section | Primary Responsible Role | Accountable Role |
|---|---|---|
| 1.1 Authentication | Software Developer | Project Manager |
| 1.2 User / Operator Setup | Software Developer | Project Manager |
| 1.3 Dashboards | Software Developer / UI/UX Designer | Project Manager |
| 1.4 Payment Processing | Software Developer | Project Manager |
| 1.5 Reporting | Software Developer | Project Manager |
| 1.6 Testing and Deployment | QA Tester / DevOps Engineer | Project Manager |

## Reviewing assignments

Check ownership at the weekly meeting. If scope or staffing changes, update the matrix and the [role descriptions](roles-update.md) together. Luke reviews the effect on the 12 working weeks and the [$35,365 budget](cost-plan-update.md) before changing the plan.
