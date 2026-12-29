# Guru99 Bank: manual testing

Manual testing of four modules of the [Guru99 demo bank](https://demo.guru99.com/), by **Abdelrahman Salah**. I did this in 2026 as part of a five-person team project in the Software Testing Program at Route Academy.

This repository contains only my own test cases and bug reports. The rest of the project belongs to my teammates.

## Results

| Module | Test cases | Passed | Failed | Blocked | Not run | Bugs reported |
|---|---|---|---|---|---|---|
| [Edit Account (Manager)](test-cases/edit-account.md) | 19 | 7 | 2 | 10 | 0 | 2 |
| [Change Password (Customer)](test-cases/change-password.md) | 11 | 9 | 2 | 0 | 0 | 3 |
| [Customized Statement (Manager)](test-cases/customized-statement.md) | 18 | 9 | 9 | 0 | 0 | 7 |
| [Login and Logout (Manager)](test-cases/login-logout.md) | 6 | 5 | 0 | 0 | 1 | 0 |
| **Total** | **54** | **30** | **13** | **10** | **1** | **12** |

The blocked Edit Account cases could not run because submitting a valid account number returned an HTTP 500 page ([BUG-048](bug-reports/README.md#bug-048)).

## Main findings

- **Edit Account fails with a server error.** A valid account number leads to an HTTP 500 page, which blocks the rest of the module.
- **Customized Statement shows a blank page.** Valid data, an invalid account number and a reversed date range all end on an empty page with no message.
- **Change Password accepts the current password as the new one.** The test expected an error, but the change went through ([BUG-090](bug-reports/README.md#bug-090)).

## What is here

- [Test cases](test-cases): one page per module, with steps, test data, and expected and actual results
- [Bug reports](bug-reports/README.md): reproduction steps, priority, severity and status, with screenshots where they show the defect
- [Requirement traceability](traceability.md): requirement to test case to bug
- [Excel workbook](guru99-test-cases-and-bugs.xlsx): the same test cases and bugs, for filtering

## How I tested

- Wrote test cases from the software requirements document and the team's requirement questions.
- Covered required fields, invalid input, field labels, access rules and complete user flows.
- Recorded results on versions V2 and V3 of the application, and logged one bug on V4.
- Reviewed the records on 30 December 2026: adjusted some bug severities, added BUG-090 from a failed case, and rewrote TC_LL_005, which still needs to be run.

Guru99 Bank is a public practice site. Account credentials have been removed.
