# Bug reports

12 bugs reported by Abdelrahman Salah on the Guru99 demo bank.

| ID | Module | Summary | Priority | Severity | Status | Test case |
|---|---|---|---|---|---|---|
| [BUG-048](#bug-048) | Edit Account (Manager) | System navigate me to a not working page | High | High | New | TC-EA-007 |
| [BUG-049](#bug-049) | Edit Account (Manager) | System navigate me to a not working page | High | High | New | TC-EA-008 |
| [BUG-050](#bug-050) | Change Password (customer) | The Change Password doesn't exist in the side bar | High | High | Closed | TC-CP-001 |
| [BUG-051](#bug-051) | Customized statement (manager) | Field is labelled Minimum Transaction Value instead of Amount Lower Limit | Medium | Low | New | TC-CS-002 |
| [BUG-052](#bug-052) | Customized statement (manager) | System navigates the user to a white page | Medium | Medium | New | TC-CS-006 |
| [BUG-053](#bug-053) | Customized statement (manager) | System displayed error message (fill all fields) | Medium | Low | New | TC-CS-009 |
| [BUG-054](#bug-054) | Customized statement (manager) | System navigates the user to a white page | High | High | New | TC-CS-012 |
| [BUG-055](#bug-055) | Customized statement (manager) | System navigates the user to a white page | Medium | Medium | New | TC-CS-013 |
| [BUG-056](#bug-056) | Customized statement (manager) | System navigates the user to a white page | Medium | Medium | New | TC-CS-014 |
| [BUG-057](#bug-057) | Customized statement (manager) | System navigates the user to a white page | High | High | New | TC-CS-015 |
| [BUG-065](#bug-065) | Change Password (customer) | The tab exists and works but there is space missing in ChangePassword | Low | Low | New | TC-CP-001 |
| [BUG-090](#bug-090) | Change Password (customer) | A pop-up says the password was changed successfully, and the user is logged out | Medium | Medium | New | TC_CP_010 |

## BUG-048

**Verify that the manager can access the Edit Account form using a valid account number associated with them**

| Field | Details |
|---|---|
| Module | Edit Account (Manager) |
| Precondition | You should be logged in as a manager and in the edit account tab<br>Account exists and is associated with the manager |
| Steps | 1- Enter valid account number from the test data<br>2- Click Submit |
| Test data | Account No = 123 |
| Expected result | System displays the Edit Account details form with the existing account information |
| Actual result | System navigate me to a not working page |
| Priority | High |
| Severity | High |
| Status | New |
| Found in | V2 |
| Reported | 2026-11-08 |
| Test case | TC-EA-007 |

![BUG-048 screenshot](screenshots/BUG-048.png)

## BUG-049

**Verify that a manager cannot edit an account belonging to another manager's customers**

| Field | Details |
|---|---|
| Module | Edit Account (Manager) |
| Precondition | You should be logged in as a manager and in the edit account tab<br>Account exists and isn't associated with the manager |
| Steps | 1- Enter valid account number from the test data<br>2- Click Submit |
| Test data | Account No = 185917 |
| Expected result | System displays an error and prevents access to the account editing form. |
| Actual result | System navigate me to a not working page |
| Priority | High |
| Severity | High |
| Status | New |
| Found in | V2 |
| Reported | 2026-11-08 |
| Test case | TC-EA-008 |

![BUG-049 screenshot](screenshots/BUG-049.png)

## BUG-050

**Verify that Change Password tab exists in the side bar and clickable**

| Field | Details |
|---|---|
| Module | Change Password (customer) |
| Precondition | User should be logged in |
| Steps | 1- observe the side bar on the left<br>2- look for Change Password tab |
| Expected result | The Change Password should exist in the side bar and when clicked navigates the user to the Change Password tab |
| Actual result | The Change Password doesn't exist in the side bar |
| Priority | High |
| Severity | High |
| Status | Closed |
| Found in | V2 |
| Fixed in | V4 |
| Reported | 2026-11-08 |
| Test case | TC-CP-001 |

## BUG-051

**Verify that all required fields are displayed on Customized Statement form: Account No, From Date, To Date, Amount Lower Limit, Number Of Transaction, Submit, and Reset.**

| Field | Details |
|---|---|
| Module | Customized statement (manager) |
| Precondition | Manager is logged in and Guru99 Bank home page is open. |
| Steps | 1-Click the Customized Statement tab on the sidebar<br>2- Observe the fields |
| Expected result | The user should see<br>Account No<br>From Date<br>To Date<br>Amount Lower Limit<br>Number Of Transaction<br>Submit<br>Reset<br>Fields in the tab |
| Actual result | The Customized Statement fields these exists<br>Account No<br>From Date<br>to date<br>Minimum Transaction Value<br>Number of Transaction |
| Priority | Medium |
| Severity | Low |
| Status | New |
| Found in | V2 |
| Reported | 2026-11-08 |
| Test case | TC-CS-002 |

![BUG-051 screenshot](screenshots/BUG-051.png)

## BUG-052

**Verify that the Amount Lower Limit can't be blank in the Customized Statement form**

| Field | Details |
|---|---|
| Module | Customized statement (manager) |
| Precondition | User must be logged in and in the Customized Statement Tab |
| Steps | 1 - leave the Amount Lower Limit Blank<br>2 - click Submit Button |
| Expected result | System should display error message (You need to enter the Amount Lower Limit) |
| Actual result | System navigates the user to a white page |
| Priority | Medium |
| Severity | Medium |
| Status | New |
| Found in | V2 |
| Reported | 2026-11-08 |
| Test case | TC-CS-006 |

## BUG-053

**Verify that the Number of Transaction can't be blank in the Customized Statement form**

| Field | Details |
|---|---|
| Module | Customized statement (manager) |
| Precondition | User must be logged in and in the Customized Statement Tab |
| Steps | 1 - leave the Number of Transaction Blank<br>2 - click Submit Button |
| Expected result | System should display error message (invalid Amount Lower Limit) |
| Actual result | System displayed error message (fill all fields) |
| Priority | Medium |
| Severity | Low |
| Status | New |
| Found in | V2 |
| Reported | 2026-11-08 |
| Test case | TC-CS-009 |

![BUG-053 screenshot](screenshots/BUG-053.png)

## BUG-054

**Verify that submitting the form with valid inputs for all fields generates the expected account statement**

| Field | Details |
|---|---|
| Module | Customized statement (manager) |
| Precondition | User must be logged in and in the Customized Statement Tab<br>there is an account with account no 123 with transactions |
| Steps | 1-Fill the form with the data in test data<br>2 - click submit |
| Test data | Account No: 123<br>From Date: 01/01/2026<br>To Date: 31/01/2026<br>Amount Lower Limit: 100<br>Number of Transaction: 10 |
| Expected result | Form submits successfully and navigates to the statement page showing up to 10 transactions between Jan 1, 2026, and Jan 31, 2026 with amounts more than 100 |
| Actual result | System navigates the user to a white page |
| Priority | High |
| Severity | High |
| Status | New |
| Found in | V2 |
| Reported | 2026-11-08 |
| Test case | TC-CS-012 |

## BUG-055

**Verify behavior when invalid account number is entered**

| Field | Details |
|---|---|
| Module | Customized statement (manager) |
| Precondition | User must be logged in and in the Customized Statement Tab<br>there isn't an account with account no 123 |
| Steps | 1-Fill the form with the data in test data<br>2 - click submit |
| Test data | Account No: 123<br>From Date: 01/01/2026<br>To Date: 31/01/2026<br>Amount Lower Limit: 100<br>Number of Transaction: 10 |
| Expected result | System should display error message (Invalid Account Number) |
| Actual result | System navigates the user to a white page |
| Priority | Medium |
| Severity | Medium |
| Status | New |
| Found in | V2 |
| Reported | 2026-11-08 |
| Test case | TC-CS-013 |

## BUG-056

**Verify an error appears when From Date is later than To Date**

| Field | Details |
|---|---|
| Module | Customized statement (manager) |
| Precondition | User must be logged in and in the Customized Statement Tab<br>there is an account with account no 123 with transactions |
| Steps | 1-Fill the form with the data in test data<br>2 - click submit |
| Test data | Account No: 123<br>From Date: 31/01/2026<br>To Date: 01/01/2026<br>Amount Lower Limit: 100<br>Number of Transaction: 10 |
| Expected result | System should display error message |
| Actual result | System navigates the user to a white page |
| Priority | Medium |
| Severity | Medium |
| Status | New |
| Found in | V2 |
| Reported | 2026-11-08 |
| Test case | TC-CS-014 |

## BUG-057

**Verify Customized Statement supports filtering transactions based on date.**

| Field | Details |
|---|---|
| Module | Customized statement (manager) |
| Precondition | Manager is logged in. An account with transactions across different dates exists |
| Steps | 1- Open Customized Statement tab<br>2- Enter a valid Account No<br>3- Enter From Date and To Date<br>4- Complete remaining fields with valid values<br>5- Click Submit<br>6- Inspect displayed transactions |
| Test data | Account No: 123<br>From Date: 31/01/2026<br>To Date: 01/01/2026<br>Amount Lower Limit: 100<br>Number of Transaction: 10 |
| Expected result | Customized Statement supports filtering and displaying transactions based on date |
| Actual result | System navigates the user to a white page |
| Priority | High |
| Severity | High |
| Status | New |
| Found in | V2 |
| Reported | 2026-11-08 |
| Test case | TC-CS-015 |

## BUG-065

**The change passowrd is title in the sidebar is missing a space between the change and password**

| Field | Details |
|---|---|
| Module | Change Password (customer) |
| Precondition | User should be logged in |
| Steps | 1- observe the side bar on the left<br>2- look for Change Password tab |
| Test data | The Change Password should exist in the side bar and when clicked navigates the user to the Change Password tab |
| Expected result | The tab exists and works and correctly spelled |
| Actual result | The tab exists and works but there is space missing in ChangePassword |
| Priority | Low |
| Severity | Low |
| Status | New |
| Found in | V4 |
| Reported | 2026-11-09 |
| Test case | TC-CP-001 |

![BUG-065 screenshot](screenshots/BUG-065.png)

## BUG-090

**Change Password accepts the current password as the new password**

| Field | Details |
|---|---|
| Module | Change Password (customer) |
| Precondition | User is logged in as a customer and is on the Change Password page |
| Steps | 1- Enter the current password in Old Password<br>2- Enter the same password in New Password<br>3- Enter the same password in Confirm Password<br>4- Click Submit |
| Test data | Old Password = Pass1234@<br>New Password = Pass1234@<br>Confirm Password = Pass1234@ |
| Expected result | An error message says the new password matches the old password, and the password is not changed |
| Actual result | A pop-up says the password was changed successfully, and the user is logged out |
| Priority | Medium |
| Severity | Medium |
| Status | New |
| Found in | V3 |
| Reported | 2026-12-30 |
| Test case | TC_CP_010 |
