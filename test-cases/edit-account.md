# Edit Account (Manager): test cases

19 test cases: 7 passed, 2 failed, 10 blocked.

| ID | Title | Requirement | Priority | Status | Bug |
|---|---|---|---|---|---|
| [TC-EA-001](#tc-ea-001) | Verify edit account tab exists and clickable | 3.1 Front End Details | High | Passed | - |
| [TC-EA-002](#tc-ea-002) | Verify edit account tab fields exists | 3.1 Front End Details | High | Passed | - |
| [TC-EA-003](#tc-ea-003) | Verify that Account No in the Edit account must not be blank | T55 | High | Passed | - |
| [TC-EA-004](#tc-ea-004) | Verify that Account No in the Edit account doesn't include special characters | T56 | High | Passed | - |
| [TC-EA-005](#tc-ea-005) | Verify that Account No in the Edit account doesn't include characters | T57 | High | Passed | - |
| [TC-EA-006](#tc-ea-006) | Verify Edit Account is rejected for an invalid or non-existing Account Number | F28 | High | Passed | - |
| [TC-EA-007](#tc-ea-007) | Verify valid account opens Edit Account form | 3.1 Front End Details | High | Failed | BUG-048 |
| [TC-EA-008](#tc-ea-008) | Verify the manager can't edit account that he is not associate with | F29 | High | Failed | BUG-049 |
| [TC-EA-009](#tc-ea-009) | Verify that clicking Reset clears the Account Number field | 3.1 Front End Details | Low | Passed | - |
| [TC-EA-010](#tc-ea-010) | Verify Account Type Dropdown Options | 3.1 Front End Details | High | Blocked | - |
| [TC-EA-011](#tc-ea-011) | Change Account Type in the edit account tab to current | 3.1 Front End Details | High | Blocked | - |
| [TC-EA-012](#tc-ea-012) | Change Account Type in the edit account tab to saving | 3.1 Front End Details | High | Blocked | - |
| [TC-EA-013](#tc-ea-013) | Verify Edit Account form displays all required fields after submit | 3.1 Front End Details | High | Blocked | - |
| [TC-EA-014](#tc-ea-014) | Verify Customer ID field is disabled/read-only on Edit Account form | 3.1 Front End Details | High | Blocked | - |
| [TC-EA-015](#tc-ea-015) | Verify Balance field is disabled/read-only on Edit Account form | 3.1 Front End Details | High | Blocked | - |
| [TC-EA-016](#tc-ea-016) | Verify Reset button restores original values on Edit Account form | 3.1 Front End Details | Medium | Blocked | - |
| [TC-EA-017](#tc-ea-017) | Verify submitting Edit Account form with unchanged data | 3.1 Front End Details | Medium | Blocked | - |
| [TC-EA-018](#tc-ea-018) | Verify confirmation message and details displayed after successful Account update | 3.1 Front End Details | High | Blocked | - |
| [TC-EA-019](#tc-ea-019) | Verify clicking Submit multiple times does not cause duplicate updates | 3.1 Front End Details | Medium | Blocked | - |

## TC-EA-001

**Verify edit account tab exists and clickable**

| Field | Details |
|---|---|
| Description | Verify that edit account tab exists in the side bar and clickable |
| Precondition | You should be logged in as a manager |
| Steps | 1- observe the side bar on the left<br>2- look for Edit account tab |
| Expected result | The edit account should exist in the side bar and when clicked navigates the user to the edit account tab |
| Actual result, V2 | The edit account should exist in the side bar and when clicked navigates the user to the edit account tab |
| Actual result, V3 | The edit account should exist in the side bar and when clicked navigates the user to the edit account tab |
| Severity | High |
| Status | Passed |

## TC-EA-002

**Verify edit account tab fields exists**

| Field | Details |
|---|---|
| Description | Verify that the fields in the edit account tab exists |
| Precondition | You should be logged in as a manager |
| Steps | 1- click the edit Account in the sidebar<br>2- observe the fields |
| Expected result | There should be Account Number<br>Submit<br>Reset |
| Actual result, V2 | There is Account Number<br>Submit<br>Reset |
| Actual result, V3 | There is Account Number<br>Submit<br>Reset |
| Severity | High |
| Status | Passed |

## TC-EA-003

**Verify that Account No in the Edit account must not be blank**

| Field | Details |
|---|---|
| Description | Verify that Account No in the Edit account isn't left empty |
| Precondition | You should be logged in as a manager and in the edit account tab |
| Steps | 1- leave account no Blank<br>2 - click submit |
| Expected result | System should display error message (Account Number must not be blank) |
| Actual result, V2 | System should display error message (Account Number must not be blank) |
| Actual result, V3 | System should display error message (Account Number must not be blank) |
| Severity | Low |
| Status | Passed |

## TC-EA-004

**Verify that Account No in the Edit account doesn't include special characters**

| Field | Details |
|---|---|
| Description | Verify that Account No in the Edit account doesn't have a special character |
| Precondition | You should be logged in as a manager and in the edit account tab |
| Steps | 1-Fill the account No field with the test data Account No<br>2 - click submit |
| Test data | Account No = 12@1 |
| Expected result | System should display error message (Special characters are not allowed) |
| Actual result, V2 | System should display error message (Special characters are not allowed) |
| Actual result, V3 | System should display error message (Special characters are not allowed) |
| Severity | Low |
| Status | Passed |

## TC-EA-005

**Verify that Account No in the Edit account doesn't include characters**

| Field | Details |
|---|---|
| Description | Verify that Account No in the Edit account doesn't have any characters |
| Precondition | You should be logged in as a manager and in the edit account tab |
| Steps | 1-Fill the account No field with the test data Account No<br>2-click submit |
| Test data | Account No = user1 |
| Expected result | System should display error message (Characters are not allowed) |
| Actual result, V2 | System should display error message (Characters are not allowed) |
| Actual result, V3 | System should display error message (Characters are not allowed) |
| Severity | Low |
| Status | Passed |

## TC-EA-006

**Verify Edit Account is rejected for an invalid or non-existing Account Number**

| Field | Details |
|---|---|
| Description | Verify that the system displays an error message when a non-existing or invalid Account Number is entered |
| Precondition | You should be logged in as a manager and in the edit account tab |
| Steps | 1-Fill the account No field with the test data Account No<br>2-click submit |
| Test data | Account No = 1233456 |
| Expected result | System should display error message (Account doesn't exist) |
| Actual result, V2 | System should display error message (Account doesn't exist) |
| Actual result, V3 | System should display error message (Account doesn't exist) |
| Severity | Low |
| Status | Passed |

## TC-EA-007

**Verify valid account opens Edit Account form**

| Field | Details |
|---|---|
| Description | Verify that the manager can access the Edit Account form using a valid account number associated with them |
| Precondition | You should be logged in as a manager and in the edit account tab<br>Account exists and is associated with the manager |
| Steps | 1- Enter valid account number from the test data<br>2- Click Submit |
| Test data | Account No = 123 |
| Expected result | System displays the Edit Account details form with the existing account information |
| Actual result, V2 | System navigate me to a not working page |
| Actual result, V3 | System navigate me to a not working page |
| Severity | High |
| Status | Failed |
| Bug report | BUG-048 |

## TC-EA-008

**Verify the manager can't edit account that he is not associate with**

| Field | Details |
|---|---|
| Description | Verify that a manager cannot edit an account belonging to another manager's customers |
| Precondition | You should be logged in as a manager and in the edit account tab<br>Account exists and isn't associated with the manager |
| Steps | 1- Enter valid account number from the test data<br>2- Click Submit |
| Test data | Account No = 185917 |
| Expected result | System displays an error and prevents access to the account editing form. |
| Actual result, V2 | System navigate me to a not working page |
| Actual result, V3 | System navigate me to a not working page |
| Severity | High |
| Status | Failed |
| Bug report | BUG-049 |

## TC-EA-009

**Verify that clicking Reset clears the Account Number field**

| Field | Details |
|---|---|
| Description | Verify that clicking Reset clears the Account Number field. |
| Precondition | You should be logged in as a manager and in the edit account tab |
| Steps | 1- Enter account number<br>2-Click Reset |
| Test data | Account No =1234 |
| Expected result | The account Number field is cleared |
| Actual result, V2 | The account Number field is cleared |
| Actual result, V3 | The account Number field is cleared |
| Severity | Low |
| Status | Passed |

## TC-EA-010

**Verify Account Type Dropdown Options**

| Field | Details |
|---|---|
| Description | Verify that the Account Type dropdown contains the two specified account types |
| Precondition | You should be logged in as a manager and in the edit account tab<br>Account exists and is associated with the manager |
| Steps | 1- Enter valid account number from the test data<br>2- Click Submit<br>3- click the Account type dropdown<br>4-verify the options |
| Test data | Account No = 123 |
| Expected result | Dropdown contains Saving and Current as the available account types |
| Severity | High |
| Status | Blocked |

## TC-EA-011

**Change Account Type in the edit account tab to current**

| Field | Details |
|---|---|
| Description | Verify that the manager can change an account type from Saving to Current |
| Precondition | You should be logged in as a manager and in the edit account tab<br>A saving Account exists and is associated with the manager |
| Steps | 1- Enter valid account number from the test data<br>2- Click Submit<br>3- select current from account Type dropdown<br>4 - click Submit |
| Test data | Account No =123 |
| Expected result | Account type is successfully updated to Current |
| Severity | Medium |
| Status | Blocked |

## TC-EA-012

**Change Account Type in the edit account tab to saving**

| Field | Details |
|---|---|
| Description | Verify that the manager can change an account type from current to saving |
| Precondition | You should be logged in as a manager and in the edit account tab<br>A current Account exists and is associated with the manager |
| Steps | 1- Enter valid account number from the test data<br>2- Click Submit<br>3- select Saving from account Type dropdown<br>4 - click Submit |
| Test data | Account No =111 |
| Expected result | Account type is successfully updated to Saving |
| Severity | Medium |
| Status | Blocked |

## TC-EA-013

**Verify Edit Account form displays all required fields after submit**

| Field | Details |
|---|---|
| Description | Verify that after submitting a valid Account Number, the Edit Account form displays Customer Id, Account Type, Balance, Submit, and Reset fields |
| Precondition | Manager is logged in and on the Edit Account page.<br>A valid Account Number associated with the manager exists. |
| Steps | 1. Enter valid Account Number associated with the manager.<br>2. Click Submit.<br>3. Observe the displayed Edit Account form fields. |
| Test data | Account Number: 123 |
| Expected result | Customer Id, Account Type dropdown, Balance, Submit button, and Reset button should be displayed on the form. |
| Severity | High |
| Status | Blocked |

## TC-EA-014

**Verify Customer ID field is disabled/read-only on Edit Account form**

| Field | Details |
|---|---|
| Description | Verify that the Customer ID field cannot be edited or modified on the Edit Account details form |
| Precondition | Manager is logged in and on the Edit Account details form for a valid account. |
| Steps | 1. Enter valid Account Number and click Submit.<br>2. Attempt to click, edit, or enter text in the Customer ID field. |
| Test data | Account Number: 123 |
| Expected result | The Customer ID field should be read-only/disabled and cannot be modified. |
| Severity | High |
| Status | Blocked |

## TC-EA-015

**Verify Balance field is disabled/read-only on Edit Account form**

| Field | Details |
|---|---|
| Description | Verify that the Balance field cannot be edited or modified on the Edit Account details form |
| Precondition | Manager is logged in and on the Edit Account details form for a valid account. |
| Steps | 1. Enter valid Account Number and click Submit.<br>2. Attempt to click, edit, or enter text in the Balance field. |
| Test data | Account Number: 123 |
| Expected result | The Balance field should be read-only/disabled and cannot be modified directly in Edit Account. |
| Severity | High |
| Status | Blocked |

## TC-EA-016

**Verify Reset button restores original values on Edit Account form**

| Field | Details |
|---|---|
| Description | Verify that clicking the Reset button on the Edit Account form reverts any changes made to the Account Type dropdown back to its initial value |
| Precondition | Manager is logged in and on the Edit Account details form for a valid account. |
| Steps | 1. Enter valid Account Number and click Submit.<br>2. Note the initial Account Type.<br>3. Change Account Type to the other option in dropdown.<br>4. Click Reset button.<br>5. Verify the selected Account Type. |
| Test data | Account Number: 123 |
| Expected result | The Account Type dropdown should revert back to its original/initial value prior to modification. |
| Severity | Medium |
| Status | Blocked |

## TC-EA-017

**Verify submitting Edit Account form with unchanged data**

| Field | Details |
|---|---|
| Description | Verify system behavior when the manager clicks Submit on the Edit Account form without modifying any field values |
| Precondition | Manager is logged in and on the Edit Account details form for a valid account. |
| Steps | 1. Enter valid Account Number and click Submit.<br>2. Without changing Account Type or any other field, click Submit. |
| Test data | Account Number: 123 |
| Expected result | The system should process successfully or alert that no changes were made, and account details remain intact without error. |
| Severity | Low |
| Status | Blocked |

## TC-EA-018

**Verify confirmation message and details displayed after successful Account update**

| Field | Details |
|---|---|
| Description | Verify that after successfully updating the account details, the system displays a confirmation message and the updated account summary |
| Precondition | Manager is logged in and on the Edit Account details form for a valid account. |
| Steps | 1. Enter valid Account Number and click Submit.<br>2. Select a different Account Type from the dropdown.<br>3. Click Submit.<br>4. Verify the confirmation message and account details displayed. |
| Test data | Account Number: 123 |
| Expected result | The system should display success message "Account details updated Successfully!!!" along with updated account details (Account ID, Customer ID, Account Type, Balance). |
| Severity | High |
| Status | Blocked |

## TC-EA-019

**Verify clicking Submit multiple times does not cause duplicate updates**

| Field | Details |
|---|---|
| Description | Verify that rapidly clicking the Submit button on the Edit Account form does not create duplicate update requests or cause system error |
| Precondition | Manager is logged in and on the Edit Account details form for a valid account. |
| Steps | 1. Enter valid Account Number and click Submit.<br>2. Change Account Type.<br>3. Click Submit button multiple times rapidly. |
| Test data | Account Number: 123<br>Submit Action: Click Submit multiple times quickly |
| Expected result | The system should process only one update request without errors or duplicate transaction logs. |
| Severity | Medium |
| Status | Blocked |
