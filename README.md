# Project documents

General samples: this is how I document a project to introduce new software in a company. All data is illustrative.

[Русская версия](README.ru.md)

**[Download Excel](project-documents-en.xlsx)** · **[View on the website](https://otarbayev.zmlab.kz/en/documents/)**

The Excel file has live formulas: change the yellow cells and the schedule and risk scores update.

## Charter

**Goal**

Move employees to the new software within 12 weeks.

**Why**

- Data is now kept in different places.
- Errors are found late, reports are put together by hand.

**Done when**

- All departments work in the new software.
- Data has been moved and checked.
- Employees are trained, support has a guide.

**In scope**

- Requirements, setup, data migration.
- Pilot, training, launch.
- Support during the first month.

**Out of scope**

- Buying new equipment.
- Changing the department structure.

**Constraint**

Departments keep working during the switch.

| Role | Responsible for |
| :--- | :--- |
| Sponsor | Approves the goal, the dates and the launch |
| Project Manager | Requirements, schedule, risks, pilot, launch |
| Development team | Software setup and data exchange |
| IT department | Access, installation, first-line support |
| Pilot users | Testing on real work, feedback |

## Schedule

| Stage | Weeks | Result |
| :--- | :---: | :--- |
| Requirements and charter | 1-2 | List of requirements, approved charter |
| Setup and development | 2-6 | Working version for the pilot |
| Data exchange | 4-7 | Data moved and checked |
| Pilot | 7-8 | Feedback list, load measured |
| Fixes after the pilot | 8-9 | No critical bugs |
| Guides and training | 8-10 | Employees and support trained |
| Launch | 9-11 | Departments moved one by one |
| Support and wrap-up | 10-12 | Requests handled, report to the sponsor |

**Go or no-go, week 9**

- Pilot users completed all their work in the software.
- Data has been checked, no differences found.
- No open critical bugs.
- The guide was tested by someone new to the software.
- It is clear how to go back if the launch fails.

## Risks

Probability and impact from 1 to 5, the score is their product. Anything from 15 up is reviewed weekly.

| Risk | Score | Early sign | Response | Owner |
| :--- | :---: | :--- | :--- | :--- |
| Requirements change during the work | 16 | New requests after the charter is approved | Record each one, estimate the effect on dates, decide with the sponsor | Project Manager |
| The system cannot handle all users | 15 | The software slows down during the pilot | Measure the load in the pilot, add capacity before launch | IT department |
| A key specialist is busy with other work | 12 | A task has not moved for more than 3 days | Agree on their time with their manager in advance | Project Manager |
| Data is moved with errors | 12 | Totals differ between the old and new software | Trial migration and a check before launch | Development team |
| Employees keep working the old way | 9 | Few people sign in | Training, help in the first days, support from department heads | Project Manager |
