# Login and Logout (Manager): test cases

6 test cases: 5 passed, 0 failed, 0 blocked, 1 not run.

| ID | Title | Requirement | Priority | Status | Bug |
|---|---|---|---|---|---|
| [TC_LL_001](#tc_ll_001) | Verify Login with Valid Credentials | - | High | Passed | - |
| [TC_LL_002](#tc_ll_002) | Verify failed login with Empty User ID | T92 | High | Passed | - |
| [TC_LL_003](#tc_ll_003) | Verify failed login with Empty Password | T93 | High | Passed | - |
| [TC_LL_004](#tc_ll_004) | Verify failed Login with Invalid User ID | - | High | Passed | - |
| [TC_LL_005](#tc_ll_005) | Verify failed Login with a valid User ID and an invalid Password | - | High | Not run | - |
| [TC_LL_006](#tc_ll_006) | Verify Logout functionality | - | High | Passed | - |

## TC_LL_001

**Verify Login with Valid Credentials**

| Field | Details |
|---|---|
| Description | Verify that the manager can log in using valid credentials |
| Precondition | Manager account exists |
| Steps | 1. Navigate to Login page<br>2. Enter valid User ID<br>3. Enter valid Password<br>4. Click Login |
| Test data | A valid manager test account |
| Expected result | Manager successfully logs in and is redirected to the Manager homepage |
| Actual result, V2 | Manager successfully logged in and is redirected to the Manager homepage. |
| Actual result, V3 | Manager successfully logged in and is redirected to the Manager homepage. |
| Severity | High |
| Status | Passed |

## TC_LL_002

**Verify failed login with Empty User ID**

| Field | Details |
|---|---|
| Description | Verify that the User ID field cannot be left blank |
| Precondition | Navigate to log in Page |
| Steps | 1. Leave User ID empty<br>2. Enter Password<br>3. Click Login |
| Test data | Password = Password123@ |
| Expected result | System should display error message (User ID must not be blank) |
| Actual result, V2 | System displayed error message (User ID must not be blank) |
| Actual result, V3 | System displayed error message (User ID must not be blank) |
| Severity | Medium |
| Status | Passed |

## TC_LL_003

**Verify failed login with Empty Password**

| Field | Details |
|---|---|
| Description | Verify that the Password field cannot be left blank. |
| Precondition | Navigate to log in Page |
| Steps | 1. Leave Password empty<br>2. Enter User ID<br>3. Click Login |
| Test data | User ID = manager1 |
| Expected result | System should display error message (Password must not be blank) |
| Actual result, V2 | System displayed error message (Password must not be blank) |
| Actual result, V3 | System displayed error message (Password must not be blank) |
| Severity | Medium |
| Status | Passed |

## TC_LL_004

**Verify failed Login with Invalid User ID**

| Field | Details |
|---|---|
| Description | Verify that the system rejects an unregistered User ID |
| Precondition | Navigate to log in Page |
| Steps | 1. Enter User Id<br>2. Enter Password<br>3. Click Login |
| Test data | User ID: 999999999999999<br>Password: Password123@ |
| Expected result | System should display error message (user-id is invalid) |
| Actual result, V2 | System displayed error message (user-id is invalid) |
| Actual result, V3 | System displayed error message (user-id is invalid) |
| Severity | High |
| Status | Passed |

## TC_LL_005

**Verify failed Login with a valid User ID and an invalid Password**

| Field | Details |
|---|---|
| Description | Verify that the system rejects a registered User ID when the password is wrong |
| Precondition | Manager account exists<br>Navigate to log in Page |
| Steps | 1. Enter a valid User ID<br>2. Enter an incorrect Password<br>3. Click Login |
| Test data | User ID: a valid manager test account<br>Password: any incorrect password |
| Expected result | System should display an error message and the user stays logged out |
| Severity | High |
| Status | Not run |

## TC_LL_006

**Verify Logout functionality**

| Field | Details |
|---|---|
| Description | Verify that the manager can log out from the system |
| Precondition | Manager is logged in |
| Steps | 1- Click on the log out tab in the sidebar |
| Expected result | System should display "You Have Succesfully Logged Out!!" message and log out the user and navigates him to the log in page |
| Actual result, V2 | System displayed "You Have Succesfully Logged Out!!" message and log out the user and navigates him to the log in page |
| Actual result, V3 | System displayed "You Have Succesfully Logged Out!!" message and log out the user and navigates him to the log in page |
| Severity | High |
| Status | Passed |
