# Change Password (Customer): test cases

11 test cases: 9 passed, 2 failed, 0 blocked.

| ID | Title | Requirement | Priority | Status | Bug |
|---|---|---|---|---|---|
| [TC-CP-001](#tc-cp-001) | Verify Change Password exists and clickable | - | High | Failed | BUG-050, BUG-065 |
| [TC_CP_002](#tc_cp_002) | Verify Change Password Fields exists | - | High | Passed | - |
| [TC_CP_003](#tc_cp_003) | Verify Old Password must not be blank | T97 | High | Passed | - |
| [TC_CP_004](#tc_cp_004) | Verify new Password must not be blank | T98 | High | Passed | - |
| [TC_CP_005](#tc_cp_005) | Verify confirm Password must not be blank | T102 | High | Passed | - |
| [TC_CP_006](#tc_cp_006) | Verify the new password contains 1 numeric value at least | T99 | High | Passed | - |
| [TC_CP_007](#tc_cp_007) | Verify the new password contains 1 special character at least | T100 | High | Passed | - |
| [TC_CP_008](#tc_cp_008) | Verify the change password work | - | High | Passed | - |
| [TC_CP_009](#tc_cp_009) | Verify password doesn't change when the new password doesn't match the confirm password | T103 | High | Passed | - |
| [TC_CP_010](#tc_cp_010) | Verify password doesn't change when the new password match the old password | T103 | High | Failed | BUG-090 |
| [TC_CP_011](#tc_cp_011) | Verify password doesn't change when the old password match the account password | F37 | High | Passed | - |

## TC-CP-001

**Verify Change Password exists and clickable**

| Field | Details |
|---|---|
| Description | Verify that Change Password tab exists in the side bar and clickable |
| Precondition | User should be logged in |
| Steps | 1- observe the side bar on the left<br>2- look for Change Password tab |
| Expected result | The Change Password should exist in the side bar and when clicked navigates the user to the Change Password tab |
| Actual result, V2 | The Change Password doesn't exist in the side bar |
| Actual result, V3 | The tab exists and works but there is space missing in ChangePassword |
| Severity | High |
| Status | Failed |
| Bug report | BUG-050, BUG-065 |

## TC_CP_002

**Verify Change Password Fields exists**

| Field | Details |
|---|---|
| Description | Verify Change Password Fields exists<br>Old Password<br>New Password<br>Confirm Password<br>Submit<br>Reset |
| Precondition | You should be logged in |
| Steps | 1-Click the Change Password tab on the sidebar<br>2- Observe the fields |
| Test data | Login username = User123<br>login password= Pass1234@<br>New Password = Pass123@<br>Confirm Password = Pass123@ |
| Expected result | The user should see Old Password<br>New Password<br>Confirm Password<br>Submit<br>Reset<br>Fields in the tab |
| Actual result, V2 | Blocked |
| Actual result, V3 | The user sees Old Password<br>New Password<br>Confirm Password<br>Submit<br>Reset<br>Fields in the tab |
| Severity | High |
| Status | Passed |

## TC_CP_003

**Verify Old Password must not be blank**

| Field | Details |
|---|---|
| Description | Trying to change the password without filling in the old password with any data |
| Precondition | User Must be logged in and in the change password tab |
| Steps | 1- leave old password blank<br>2 - enter New Password<br>3 - enter confirm Password<br>4- click Submit |
| Test data | Login username = User123<br>login password= Pass1234@<br>New Password = Pass123@<br>Confirm Password = Pass123@ |
| Expected result | User should get error message (You need to enter the old password) |
| Actual result, V2 | Blocked |
| Actual result, V3 | User get error message (You need to enter the old password) |
| Severity | High |
| Status | Passed |

## TC_CP_004

**Verify new Password must not be blank**

| Field | Details |
|---|---|
| Description | Trying to change the password without filling in the new password with any data |
| Precondition | User Must be logged in and in the change password tab |
| Steps | 1- leave new password blank<br>2 - enter old Password<br>3 - enter confirm Password<br>4- click Submit |
| Test data | Login username = User123<br>login password= Pass1234@<br>old Password = Pass1234@<br>Confirm Password = Pass123@ |
| Expected result | User should get error message (You need to enter the new password) |
| Actual result, V2 | Blocked |
| Actual result, V3 | User get error message (You need to enter the new password) |
| Severity | High |
| Status | Passed |

## TC_CP_005

**Verify confirm Password must not be blank**

| Field | Details |
|---|---|
| Description | Trying to change the password without filling in the confirm password with any data |
| Precondition | User Must be logged in and in the change password tab |
| Steps | 1- leave confirm password blank<br>2 - enter old Password<br>3 - enter new Password<br>4- click Submit |
| Test data | Login username = User123<br>login password= Pass1234@<br>old Password = Pass1234@<br>new Password = Pass123@ |
| Expected result | User should get error message (You need to enter the confirm password) |
| Actual result, V2 | Blocked |
| Actual result, V3 | User get error message (You need to enter the confirm password) |
| Severity | High |
| Status | Passed |

## TC_CP_006

**Verify the new password contains 1 numeric value at least**

| Field | Details |
|---|---|
| Description | Trying to change the password without putting any numeric values in the new password |
| Precondition | User Must be logged in and in the change password tab |
| Steps | 1 - enter old Password<br>2 - enter new Password<br>3- enter confirm Password<br>4- click Submit |
| Test data | Login username = User123<br>login password= Pass1234@<br>old Password = Pass1234@<br>new Password = Password@<br>confirm Password = Password@ |
| Expected result | User should get error message (password must have numric values) |
| Actual result, V2 | Blocked |
| Actual result, V3 | User get error message (password must have numric values) |
| Severity | Medium |
| Status | Passed |

## TC_CP_007

**Verify the new password contains 1 special character at least**

| Field | Details |
|---|---|
| Description | Verify that a customer can change the password of their own account |
| Precondition | User Must be logged in and in the change password tab |
| Steps | 1 - enter old Password<br>2 - enter new Password<br>3- enter confirm Password<br>4- click Submit |
| Test data | Login username = User123<br>login password= Pass1234@<br>old Password = Pass1234@<br>new Password = Pass123<br>confirm Password = Pass123 |
| Expected result | User should get error message (password must have special characters) |
| Actual result, V2 | Blocked |
| Actual result, V3 | User should get error message (password must have special characters) |
| Severity | Medium |
| Status | Passed |

## TC_CP_008

**Verify the change password work**

| Field | Details |
|---|---|
| Description | Verify that change password work when filling in valid data |
| Precondition | User Must be logged in with this creditionals in the test data and in the change password tab |
| Steps | 1 - enter old Password<br>2 - enter new Password<br>3- enter confirm Password<br>4- click Submit |
| Test data | Login username = User123<br>login password= Pass1234@<br>old Password = Pass1234@<br>new Password = Pass123@<br>confirm Password = Pass123@ |
| Expected result | User should get a pop-up message that password was changed successfully and be logged out and able to login again with the new password |
| Actual result, V2 | Blocked |
| Actual result, V3 | User should get a pop-up message that password was changed successfully and be logged out and able to login again with the new password |
| Severity | High |
| Status | Passed |

## TC_CP_009

**Verify password doesn't change when the new password doesn't match the confirm password**

| Field | Details |
|---|---|
| Description | Validating that the change password doesn't work when the new password doesn't match the confirm password |
| Precondition | User Must be logged in and in the change password tab |
| Steps | 1 - enter old Password<br>2 - enter new Password<br>3- enter confirm Password<br>4- click Submit |
| Test data | Login username = User123<br>login password= Pass1234@<br>old Password = Pass1234@<br>new Password = Pass123@<br>confirm Password = Pass123# |
| Expected result | User should get error message (new password doesn't match confirm password |
| Actual result, V2 | Blocked |
| Actual result, V3 | User should get error message (new password doesn't match confirm password |
| Severity | High |
| Status | Passed |

## TC_CP_010

**Verify password doesn't change when the new password match the old password**

| Field | Details |
|---|---|
| Description | Validating that the change password doesn't work when the new password match the old password |
| Precondition | User Must be logged in and in the change password tab |
| Steps | 1 - enter old Password<br>2 - enter new Password<br>3- enter confirm Password<br>4- click Submit |
| Test data | Login username = User123<br>login password= Pass1234@<br>old Password = Pass1234@<br>new Password = Pass1234@<br>confirm Password = Pass1234@ |
| Expected result | User should get error message (new password matches old password |
| Actual result, V2 | Blocked |
| Actual result, V3 | User got a pop-up message that password was changed successfully and be logged out and able to login again with the new password |
| Severity | High |
| Status | Failed |
| Bug report | BUG-090 |

## TC_CP_011

**Verify password doesn't change when the old password match the account password**

| Field | Details |
|---|---|
| Description | Validating that the change password doesn't work when the old password doesn't match the account password |
| Precondition | User Must be logged in and in the change password tab |
| Steps | 1 - enter old Password<br>2 - enter new Password<br>3- enter confirm Password<br>4- click Submit |
| Test data | Login username = User123<br>login password= Pass1234@<br>old Password = Pass12@<br>new Password = Pass12345@<br>confirm Password = Pass12345@ |
| Expected result | User should get error message ( the old password in incorrect |
| Actual result, V2 | Blocked |
| Actual result, V3 | User should get error message ( the old password in incorrect |
| Severity | High |
| Status | Passed |
