# Customized Statement (Manager): test cases

18 test cases: 9 passed, 9 failed, 0 blocked.

| ID | Title | Requirement | Priority | Status | Bug |
|---|---|---|---|---|---|
| [TC-CS-001](#tc-cs-001) | Verify Customized Statement exists and clickable | 3.1 Front End Details | High | Passed | - |
| [TC-CS-002](#tc-cs-002) | Verify Customized Statement form displays all required fields | 3.1 Front End Details | High | Failed | BUG-051 |
| [TC-CS-003](#tc-cs-003) | Verify that the account no can't be blank in the Customized Statement form | T33 | Medium | Passed | - |
| [TC-CS-004](#tc-cs-004) | Verify that Account No in the Customized Statement form doesn't include special characters | T35 | Medium | Passed | - |
| [TC-CS-005](#tc-cs-005) | Verify that Account No in the Customized Statement form doesn't include characters | T34 | Medium | Passed | - |
| [TC-CS-006](#tc-cs-006) | Verify that the Amount Lower Limit can't be blank in the Customized Statement form | T37 | Medium | Failed | BUG-052 |
| [TC-CS-007](#tc-cs-007) | Verify that Amount Lower Limit in the Customized Statement form doesn't include special characters | T36 | Medium | Passed | - |
| [TC-CS-008](#tc-cs-008) | Verify that Amount Lower Limit in the Customized Statement form doesn't include characters | T38 | Medium | Passed | - |
| [TC-CS-009](#tc-cs-009) | Verify that the Number of Transaction can't be blank in the Customized Statement form | T40 | Medium | Failed | BUG-053 |
| [TC-CS-010](#tc-cs-010) | Verify that Number of Transaction in the Customized Statement form doesn't include special characters | T39 | Medium | Passed | - |
| [TC-CS-011](#tc-cs-011) | Verify that Number of Transaction in the Customized Statement form doesn't include characters | T41 | Medium | Passed | - |
| [TC-CS-012](#tc-cs-012) | Verify successful statement generation with valid data | General | High | Failed | BUG-054 |
| [TC-CS-013](#tc-cs-013) | Verify error message when entering invalid Account Number | F39 | Medium | Failed | BUG-055 |
| [TC-CS-014](#tc-cs-014) | Verify error message when From Date is greater than To Date | F40 | Medium | Failed | BUG-056 |
| [TC-CS-015](#tc-cs-015) | Verify Transaction Filtering by Date | General | High | Failed | BUG-057 |
| [TC-CS-016](#tc-cs-016) | Verify Reset button clears all entered fields in Customized Statement form | 3.1 Front End Details | High | Passed | - |
| [TC-CS-017](#tc-cs-017) | Verify Customized Statement transaction filtering by Amount Lower Limit | General | High | Failed | BUG-054 |
| [TC-CS-018](#tc-cs-018) | Verify Customized Statement limits displayed transactions to Number of Transaction | General | High | Failed | BUG-054 |

## TC-CS-001

**Verify Customized Statement exists and clickable**

| Field | Details |
|---|---|
| Description | Verify that the Customized Statement link exists in the sidebar navigation and navigates the Manager to the Customized Statement form when clicked. |
| Precondition | Manager is logged in and Guru99 Bank home page is open. |
| Steps | 1- observe the side bar on the left<br>2- look for Customized Statement tab |
| Expected result | The Customized Statement should exist in the side bar and when clicked navigates the user to the Customized Statement tab |
| Actual result, V2 | The Customized Statement exists in the side bar and when clicked navigates the user to the Customized Statement tab |
| Severity | High |
| Status | Passed |

## TC-CS-002

**Verify Customized Statement form displays all required fields**

| Field | Details |
|---|---|
| Description | Verify that all required fields are displayed on Customized Statement form: Account No, From Date, To Date, Amount Lower Limit, Number Of Transaction, Submit, and Reset. |
| Precondition | Manager is logged in and Guru99 Bank home page is open. |
| Steps | 1-Click the Customized Statement tab on the sidebar<br>2- Observe the fields |
| Expected result | The user should see<br>Account No<br>From Date<br>To Date<br>Amount Lower Limit<br>Number Of Transaction<br>Submit<br>Reset<br>Fields in the tab |
| Actual result, V2 | The Customized Statement fields these exists<br>Account No<br>From Date<br>to date<br>Minimum Transaction Value<br>Number of Transaction |
| Actual result, V3 | The user should see<br>Account No<br>From Date<br>To Date<br>Amount Lower Limit<br>Number Of Transaction<br>Submit<br>Reset<br>Fields in the tab |
| Severity | High |
| Status | Failed |
| Bug report | BUG-051 |

## TC-CS-003

**Verify that the account no can't be blank in the Customized Statement form**

| Field | Details |
|---|---|
| Description | Verify that the account no can't be blank in the Customized Statement form |
| Precondition | User must be logged in and in the Customized Statement Tab |
| Steps | 1 - leave the Account No Blank<br>2 - click Submit Button |
| Expected result | System should display error message (You need to enter the Account No) |
| Actual result, V2 | System displayed error message (<br>Account Number must not be blank) |
| Actual result, V3 | System displayed error message (<br>Account Number must not be blank) |
| Severity | Low |
| Status | Passed |

## TC-CS-004

**Verify that Account No in the Customized Statement form doesn't include special characters**

| Field | Details |
|---|---|
| Description | Verify that Account No in the Customized Statement form doesn't include special characters |
| Precondition | User must be logged in and in the Customized Statement Tab |
| Steps | 1-Fill the form with the data in test data<br>2 - click submit |
| Test data | Account No = 12@1<br>From Date: 01/01/2026<br>To Date: 31/01/2026<br>Amount Lower Limit: 100<br>Number of Transaction: 10 |
| Expected result | System should display error message (invalid Account No) |
| Actual result, V2 | System displayed error message (Special characters are not allowed) |
| Actual result, V3 | System displayed error message (Special characters are not allowed) |
| Severity | Low |
| Status | Passed |

## TC-CS-005

**Verify that Account No in the Customized Statement form doesn't include characters**

| Field | Details |
|---|---|
| Description | Verify that Account No in the Customized Statement form doesn't include characters |
| Precondition | User must be logged in and in the Customized Statement Tab |
| Steps | 1-Fill the form with the data in test data<br>2 - click submit |
| Test data | Account No = user1<br>From Date: 01/01/2026<br>To Date: 31/01/2026<br>Amount Lower Limit: 100<br>Number of Transaction: 10 |
| Expected result | System should display error message (characters are not allowed) |
| Actual result, V2 | System displayed error message (characters are not allowed) |
| Actual result, V3 | System displayed error message (characters are not allowed) |
| Severity | Low |
| Status | Passed |

## TC-CS-006

**Verify that the Amount Lower Limit can't be blank in the Customized Statement form**

| Field | Details |
|---|---|
| Description | Verify that the Amount Lower Limit can't be blank in the Customized Statement form |
| Precondition | User must be logged in and in the Customized Statement Tab |
| Steps | 1 - leave the Amount Lower Limit Blank<br>2 - click Submit Button |
| Expected result | System should display error message (You need to enter the Amount Lower Limit) |
| Actual result, V2 | System navigates the user to a white page |
| Actual result, V3 | System navigates the user to a white page |
| Severity | Medium |
| Status | Failed |
| Bug report | BUG-052 |

## TC-CS-007

**Verify that Amount Lower Limit in the Customized Statement form doesn't include special characters**

| Field | Details |
|---|---|
| Description | Verify that Amount Lower Limit in the Customized Statement doesn't have a special character |
| Precondition | User must be logged in and in the Customized Statement Tab |
| Steps | 1-Fill the form with the data in test data<br>2 - click submit |
| Test data | Account No: 123<br>From Date: 01/01/2026<br>To Date: 31/01/2026<br>Amount Lower Limit: 1@1<br>Number of Transaction: 10 |
| Expected result | System displayed error message (Special characters are not allowed) |
| Actual result, V2 | System displayed error message (Special characters are not allowed) |
| Actual result, V3 | System displayed error message (Special characters are not allowed) |
| Severity | Low |
| Status | Passed |

## TC-CS-008

**Verify that Amount Lower Limit in the Customized Statement form doesn't include characters**

| Field | Details |
|---|---|
| Description | Verify that Amount Lower Limit in the Customized Statement form doesn't include characters |
| Precondition | User must be logged in and in the Customized Statement Tab |
| Steps | 1-Fill the form with the data in test data<br>2 - click submit |
| Test data | Account No: 123<br>From Date: 01/01/2026<br>To Date: 31/01/2026<br>Amount Lower Limit: 21u2<br>Number of Transaction: 10 |
| Expected result | System displayed error message (characters are not allowed) |
| Actual result, V2 | System displayed error message (characters are not allowed) |
| Actual result, V3 | System displayed error message (characters are not allowed) |
| Severity | Low |
| Status | Passed |

## TC-CS-009

**Verify that the Number of Transaction can't be blank in the Customized Statement form**

| Field | Details |
|---|---|
| Description | Verify that the Number of Transaction can't be blank in the Customized Statement form |
| Precondition | User must be logged in and in the Customized Statement Tab |
| Steps | 1 - leave the Number of Transaction Blank<br>2 - click Submit Button |
| Expected result | System should display error message (You need to enter the Account No) |
| Actual result, V2 | System displayed error message (fill all fields) |
| Actual result, V3 | System displayed error message (fill all fields) |
| Severity | Low |
| Status | Failed |
| Bug report | BUG-053 |

## TC-CS-010

**Verify that Number of Transaction in the Customized Statement form doesn't include special characters**

| Field | Details |
|---|---|
| Description | Verify that Number of Transaction in the Customized Statement form doesn't include special characters |
| Precondition | User must be logged in and in the Customized Statement Tab |
| Steps | 1-Fill the form with the data in test data<br>2 - click submit |
| Test data | Account No: 123<br>From Date: 01/01/2026<br>To Date: 31/01/2026<br>Amount Lower Limit: 100<br>Number of Transaction: 1@ |
| Expected result | System should display error message (Special characters are not allowed) |
| Actual result, V2 | System displayed error message (Special characters are not allowed) |
| Actual result, V3 | System displayed error message (Special characters are not allowed) |
| Severity | Low |
| Status | Passed |

## TC-CS-011

**Verify that Number of Transaction in the Customized Statement form doesn't include characters**

| Field | Details |
|---|---|
| Description | Verify that Number of Transaction in the Customized Statement form doesn't include characters |
| Precondition | User must be logged in and in the Customized Statement Tab |
| Steps | 1-Fill the form with the data in test data<br>2 - click submit |
| Test data | Account No: 123<br>From Date: 01/01/2026<br>To Date: 31/01/2026<br>Amount Lower Limit: 100<br>Number of Transaction: user1 |
| Expected result | System should display error message (characters are not allowed) |
| Actual result, V2 | System displayed error message (characters are not allowed) |
| Actual result, V3 | System displayed error message (characters are not allowed) |
| Severity | Low |
| Status | Passed |

## TC-CS-012

**Verify successful statement generation with valid data**

| Field | Details |
|---|---|
| Description | Verify that submitting the form with valid inputs for all fields generates the expected account statement |
| Precondition | User must be logged in and in the Customized Statement Tab<br>there is an account with account no 123 with transactions |
| Steps | 1-Fill the form with the data in test data<br>2 - click submit |
| Test data | Account No: 123<br>From Date: 01/01/2026<br>To Date: 31/01/2026<br>Amount Lower Limit: 100<br>Number of Transaction: 10 |
| Expected result | Form submits successfully and navigates to the statement page showing up to 10 transactions between Jan 1, 2026, and Jan 31, 2026 with amounts more than 100 |
| Actual result, V2 | System navigates the user to a white page |
| Actual result, V3 | System navigates the user to a white page |
| Severity | High |
| Status | Failed |
| Bug report | BUG-054 |

## TC-CS-013

**Verify error message when entering invalid Account Number**

| Field | Details |
|---|---|
| Description | Verify behavior when invalid account number is entered |
| Precondition | User must be logged in and in the Customized Statement Tab<br>there isn't an account with account no 123 |
| Steps | 1-Fill the form with the data in test data<br>2 - click submit |
| Test data | Account No: 123<br>From Date: 01/01/2026<br>To Date: 31/01/2026<br>Amount Lower Limit: 100<br>Number of Transaction: 10 |
| Expected result | System should display error message (Invalid Account Number) |
| Actual result, V2 | System navigates the user to a white page |
| Actual result, V3 | System navigates the user to a white page |
| Severity | Medium |
| Status | Failed |
| Bug report | BUG-055 |

## TC-CS-014

**Verify error message when From Date is greater than To Date**

| Field | Details |
|---|---|
| Description | Verify an error appears when From Date is later than To Date |
| Precondition | User must be logged in and in the Customized Statement Tab<br>there is an account with account no 123 with transactions |
| Steps | 1-Fill the form with the data in test data<br>2 - click submit |
| Test data | Account No: 123<br>From Date: 31/01/2026<br>To Date: 01/01/2026<br>Amount Lower Limit: 100<br>Number of Transaction: 10 |
| Expected result | System should display error message |
| Actual result, V2 | System navigates the user to a white page |
| Actual result, V3 | System navigates the user to a white page |
| Severity | Medium |
| Status | Failed |
| Bug report | BUG-056 |

## TC-CS-015

**Verify Transaction Filtering by Date**

| Field | Details |
|---|---|
| Description | Verify Customized Statement supports filtering transactions based on date. |
| Precondition | Manager is logged in. An account with transactions across different dates exists |
| Steps | 1- Open Customized Statement tab<br>2- Enter a valid Account No<br>3- Enter From Date and To Date<br>4- Complete remaining fields with valid values<br>5- Click Submit<br>6- Inspect displayed transactions |
| Test data | Account No: 123<br>From Date: 31/01/2026<br>To Date: 01/01/2026<br>Amount Lower Limit: 100<br>Number of Transaction: 10 |
| Expected result | Customized Statement supports filtering and displaying transactions based on date |
| Actual result, V2 | System navigates the user to a white page |
| Actual result, V3 | System navigates the user to a white page |
| Severity | High |
| Status | Failed |
| Bug report | BUG-057 |

## TC-CS-016

**Verify Reset button clears all entered fields in Customized Statement form**

| Field | Details |
|---|---|
| Description | Verify that clicking the Reset button clears all entered inputs in Account No, From Date, To Date, Amount Lower Limit, and Number of Transaction fields. |
| Precondition | Manager is logged in and Customized Statement page is open. |
| Steps | 1. Enter data into Account No, From Date, To Date, Amount Lower Limit, and Number of Transaction.<br>2. Click Reset button.<br>3. Observe all input fields. |
| Test data | Account No: 12345<br>From Date: 01/01/2026<br>To Date: 31/01/2026<br>Amount Lower Limit: 500<br>Number of Transaction: 10<br>Action: Click Reset |
| Expected result | All input fields should be cleared and reset to their default empty states. |
| Actual result, V2 | All input fields got cleared and reset to their default empty states. |
| Actual result, V3 | All input fields got cleared and reset to their default empty states. |
| Severity | Medium |
| Status | Passed |

## TC-CS-017

**Verify Customized Statement transaction filtering by Amount Lower Limit**

| Field | Details |
|---|---|
| Description | Verify that the Customized Statement only displays transactions with transaction amounts greater than or equal to the specified Amount Lower Limit. |
| Precondition | Manager is logged in and Customized Statement page is open.<br>An account with transactions having amounts above and below 500 exists. |
| Steps | 1. Enter valid Account Number.<br>2. Enter valid From Date and To Date.<br>3. Enter 500 in Amount Lower Limit field.<br>4. Enter valid Number of Transaction.<br>5. Click Submit.<br>6. Check transaction amounts on statement. |
| Test data | Account No: 12345<br>From Date: 01/01/2026<br>To Date: 31/01/2026<br>Amount Lower Limit: 500<br>Number of Transaction: 10<br>Click Submit |
| Expected result | The statement should display only transactions with amount >= 500. Transactions with amount < 500 should not appear. |
| Actual result, V2 | System navigates the user to a white page |
| Actual result, V3 | System navigates the user to a white page |
| Severity | High |
| Status | Failed |
| Bug report | BUG-054 |

## TC-CS-018

**Verify Customized Statement limits displayed transactions to Number of Transaction**

| Field | Details |
|---|---|
| Description | Verify that the Customized Statement displays at most the number of transactions specified in the Number of Transaction field. |
| Precondition | Manager is logged in and Customized Statement page is open.<br>An account with more than 5 qualifying transactions exists in the date range. |
| Steps | 1. Enter valid Account Number.<br>2. Enter valid From Date and To Date.<br>3. Enter valid Amount Lower Limit.<br>4. Enter 5 in Number of Transaction field.<br>5. Click Submit.<br>6. Count the displayed transaction records. |
| Test data | Account No: 12345<br>From Date: 01/01/2026<br>To Date: 31/01/2026<br>Amount Lower Limit: 100<br>Number of Transaction: 5<br>Click Submit |
| Expected result | The statement should display at most 5 transactions, showing the 5 most recent qualifying transactions. |
| Actual result, V2 | System navigates the user to a white page |
| Actual result, V3 | System navigates the user to a white page |
| Severity | Medium |
| Status | Failed |
| Bug report | BUG-054 |
