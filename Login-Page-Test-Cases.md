# NexBank — Customer Login Page Test Cases

**Document type:** QA test case specification  
**Application:** NexBank  
**Module:** Public Login  
**Source files reviewed:**
- `NexBank/NexBank.Web/Public/Login.aspx`
- `NexBank/NexBank.Web/Public/Login.aspx.cs`
- `NexBank/NexBank.Web/Public/Login.aspx.designer.cs`

**Test execution status:** Not Executed  
**Automation status:** Candidate — automation has not been implemented or run.

---

## 1. Scope

This document covers the customer-facing login page at `~/Public/Login.aspx`, including:

- Login page rendering and controls
- Username and password input behaviour
- Required-field validation
- Login submission and authentication outcomes
- Error-message handling
- Session/authentication behaviour
- Must-change-password redirection
- Role/permission-based dashboard redirection
- Navigation to Home and Forgot Password
- Basic security, accessibility, and responsive checks

This document does **not** treat the separate `StaffLogin.aspx`, `AdminLogin.aspx`, or `CEOLogin.aspx` pages as part of this test scope.

## 2. Source-derived implementation summary

| Area | Observed implementation |
|---|---|
| Page title | `NexBank - Secure Login` |
| Form | ASP.NET Web Forms server form (`form1`) |
| Username | `txtUsername`, maximum length 50, `autocomplete="username"` |
| Password | `txtPassword`, `TextMode="Password"`, maximum length 100, `autocomplete="current-password"` |
| Validation | `RequiredFieldValidator` for username and password |
| Submit | `btnLogin`, text `Sign In`, click handler `btnLogin_Click` |
| Error display | `pnlError` and `litError`; panel initially hidden |
| Home link | `Home.aspx` |
| Forgot password | `~/Public/ForgotPassword.aspx` |
| Authentication service | `AuthService.Login(request)` |
| Login request metadata | Username, password, client IP address, and user agent |
| Successful login | `SessionHelper.SetAuthenticatedUser(result.User)` |
| Forced password change | Redirects to `~/Public/ChangePassword.aspx?mustchange=1` when `MustChangePassword` is true |
| Role-based redirects | CEO/Executive, Admin, Branch Manager, Employee, Customer, or fallback Employee dashboard |
| Existing authenticated session | On initial page load, authenticated users are redirected through `RedirectToDashboard` |
| Error handling | Error text is HTML-encoded using `Server.HtmlEncode(message)` |

**Important source boundary:** The login page delegates credential verification to `AuthService`. The internal password verification rules, account lockout policy, rate limiting, MFA behaviour, and exact authentication cookie/session configuration are not established by these three page files. Test those behaviours only after reviewing the relevant service and configuration code.

## 3. Preconditions and test data

### 3.1 General preconditions

1. NexBank web application is deployed to a test environment.
2. The login page is reachable at `~/Public/Login.aspx`.
3. Test database and authentication dependencies are available for positive authentication tests.
4. Test accounts are created through an approved test-data process.
5. Tests use synthetic accounts and non-production credentials.
6. Browser developer tools or application logs may be used where needed, without exposing real credentials.

### 3.2 Suggested synthetic test data

| Data ID | Username | Password | Account condition | Expected use |
|---|---|---|---|---|
| LOGIN-DATA-001 | `qa.customer.active` | `<valid test password>` | Active customer account | Successful customer login |
| LOGIN-DATA-002 | `qa.customer.invalid` | `<incorrect test password>` | Existing username with incorrect password | Invalid credentials |
| LOGIN-DATA-003 | `qa.user.unknown` | `<any test password>` | Username does not exist | Unknown username |
| LOGIN-DATA-004 | `qa.customer.mustchange` | `<valid test password>` | `MustChangePassword = true` | Forced password change |
| LOGIN-DATA-005 | `qa.ceo.active` | `<valid test password>` | Has CEO role or `DASH.CEO` permission | Executive redirect |
| LOGIN-DATA-006 | `qa.admin.active` | `<valid test password>` | Has `APP_ADMIN`/`SYS_ADMIN` role or `ADMIN.USERS` permission | Admin redirect |
| LOGIN-DATA-007 | `qa.branchmgr.active` | `<valid test password>` | Has `BRANCH_MGR` role | Branch Manager redirect |
| LOGIN-DATA-008 | `qa.employee.active` | `<valid test password>` | Has `TELLER`/`CSE` role or `DASH.BRANCH` permission | Employee redirect |
| LOGIN-DATA-009 | `qa.customer.nopermission` | `<valid test password>` | Customer user type or `DASH.CUSTOMER` permission | Customer redirect |
| LOGIN-DATA-010 | `qa.user.otherrole` | `<valid test password>` | Authenticated user with no earlier matching role/permission | Fallback Employee redirect |

Do not put actual passwords, connection strings, tokens, or production account details in this document or in test reports.

---

## 4. Functional test cases

| Test Case ID | Scenario | Preconditions / Test Data | Steps | Expected result | Priority |
|---|---|---|---|---|---|
| LOGIN-001 | Open the login page | Application is available | Navigate to `~/Public/Login.aspx` | Login page loads without an unhandled error | High |
| LOGIN-002 | Verify page title | Login page is open | Inspect browser title | Title is `NexBank - Secure Login` | Low |
| LOGIN-003 | Verify NexBank branding | Login page is open | Inspect logo and header text | NexBank logo is displayed with alt text `NexBank`; header says `Secure Banking Portal` | Medium |
| LOGIN-004 | Verify username field | Login page is open | Locate Username field | Username textbox is visible with placeholder `Enter username` | High |
| LOGIN-005 | Verify password field | Login page is open | Locate Password field | Password textbox is visible with placeholder `Enter password` | High |
| LOGIN-006 | Verify password masking | Login page is open | Type a test password | Password characters are masked | High |
| LOGIN-007 | Verify username maximum length | Login page is open | Attempt to enter more than 50 characters | Username input does not accept more than 50 characters through the rendered control | Medium |
| LOGIN-008 | Verify password maximum length | Login page is open | Attempt to enter more than 100 characters | Password input does not accept more than 100 characters through the rendered control | Medium |
| LOGIN-009 | Submit with both fields empty | Login page is open | Click Sign In without entering values | Required validation messages appear for username and password; authentication is not submitted | High |
| LOGIN-010 | Submit with username empty | Login page is open | Enter password only; click Sign In | Username required message appears; authentication is not submitted | High |
| LOGIN-011 | Submit with password empty | Login page is open | Enter username only; click Sign In | Password required message appears; authentication is not submitted | High |
| LOGIN-012 | Submit with valid credentials | Active test account exists (`LOGIN-DATA-001`) | Enter valid username and password; click Sign In | Authentication succeeds and user is redirected according to their user type, roles, or permissions | Critical |
| LOGIN-013 | Submit with incorrect password | Existing test username (`LOGIN-DATA-002`) | Enter username and incorrect password; click Sign In | Login does not succeed; an error message is displayed; password field is cleared | Critical |
| LOGIN-014 | Submit with unknown username | Unknown test username (`LOGIN-DATA-003`) | Enter unknown username and a test password; click Sign In | Login does not succeed; an error message is displayed; password field is cleared | High |
| LOGIN-015 | Verify error panel initial state | Open a fresh login page | Inspect error area before submitting | Error panel is hidden initially | Medium |
| LOGIN-016 | Verify error panel after failed login | Use invalid credentials | Submit the login form | Error panel becomes visible and displays the authentication result message | High |
| LOGIN-017 | Verify error text is HTML-encoded | Authentication test setup can return a controlled error string containing HTML-like characters | Cause the controlled error response | Error content is rendered as text; injected markup/script is not interpreted as HTML | Critical |
| LOGIN-018 | Verify password cleared after failed login | Use invalid credentials | Submit the login form; inspect password field | Password textbox is empty after the failed attempt | High |
| LOGIN-019 | Verify username is retained after failed login | Use invalid credentials | Submit the login form; inspect username field | Username remains populated unless another application-level behaviour changes it | Low |
| LOGIN-020 | Verify Home navigation | Login page is open | Click Home | Browser navigates to `Home.aspx` | Medium |
| LOGIN-021 | Verify Forgot Password navigation | Login page is open | Click Forgot password? | Browser navigates to `~/Public/ForgotPassword.aspx` | Medium |
| LOGIN-022 | Verify already-authenticated user redirect | User has an authenticated session | Open Login.aspx in the same authenticated session | On initial page load, user is redirected through the role-based dashboard routing logic | High |
| LOGIN-023 | Verify login on postback does not run initial-load redirect | User is not authenticated | Submit the login form | Authentication click handler is processed; initial-load-only authenticated-session check is not re-run as a first-load operation | Medium |
| LOGIN-024 | Verify forced password change redirect | Account has `MustChangePassword = true` (`LOGIN-DATA-004`) | Log in with valid credentials | User is redirected to `ChangePassword.aspx?mustchange=1` instead of a dashboard | Critical |
| LOGIN-025 | Verify CEO permission redirect | Account has `DASH.CEO` permission | Log in | User is redirected to `~/Executive/CEODashboard.aspx` | High |
| LOGIN-026 | Verify CEO role redirect | Account has one of `CEO`, `CFO`, or `COO` roles | Log in | User is redirected to `~/Executive/CEODashboard.aspx` | High |
| LOGIN-027 | Verify Admin permission redirect | Account has `ADMIN.USERS` permission | Log in | User is redirected to `~/Admin/Dashboard.aspx` | High |
| LOGIN-028 | Verify Admin role redirect | Account has `APP_ADMIN` or `SYS_ADMIN` role | Log in | User is redirected to `~/Admin/Dashboard.aspx` | High |
| LOGIN-029 | Verify Branch Manager redirect | Account has `BRANCH_MGR` role | Log in | User is redirected to `~/Branch/Dashboard.aspx` | High |
| LOGIN-030 | Verify Employee permission/role redirect | Account has `DASH.BRANCH`, `TELLER`, or `CSE` | Log in | User is redirected to `~/Employee/Dashboard.aspx` | High |
| LOGIN-031 | Verify Customer redirect by user type | Account has `UserType = Customer` | Log in | User is redirected to `~/Customer/Dashboard.aspx` | High |
| LOGIN-032 | Verify Customer redirect by permission | Account has `DASH.CUSTOMER` permission | Log in | User is redirected to `~/Customer/Dashboard.aspx` | High |
| LOGIN-033 | Verify fallback dashboard redirect | Account is authenticated but matches none of the earlier role/permission conditions and is not a customer | Log in | User is redirected to `~/Employee/Dashboard.aspx` | Medium |
| LOGIN-034 | Verify null authenticated user handling | Exercise `RedirectToDashboard` with a null user through an approved test seam | Invoke the routing method through the test seam | User is redirected to `~/Public/Login.aspx` | Medium |

## 5. Validation and input-handling test cases

| Test Case ID | Scenario | Steps | Expected result | Priority |
|---|---|---|---|---|
| LOGIN-035 | Username with leading/trailing spaces | Enter a valid username with surrounding spaces and valid password; submit | Code trims username before sending it to `AuthService`; authentication outcome matches the trimmed username | High |
| LOGIN-036 | Password with leading/trailing spaces | Enter a password with surrounding spaces; submit | Password is passed as entered; it is not trimmed by the page code | High |
| LOGIN-037 | Username with mixed case | Submit a username using different letter casing | Result follows the authentication service/database username comparison rules; document actual behaviour after service review | Medium |
| LOGIN-038 | Special characters in username | Enter permitted special characters and submit | Page handles input without an unhandled exception; authentication result is safely handled | Medium |
| LOGIN-039 | Very long pasted username | Paste a string longer than the allowed length | Browser control enforces `MaxLength=50`; server-side/service validation must also be verified independently | Medium |
| LOGIN-040 | Very long pasted password | Paste a string longer than the allowed length | Browser control enforces `MaxLength=100`; server-side/service validation must also be verified independently | Medium |
| LOGIN-041 | SQL injection-style username input | Enter a harmless SQL injection test string in username and submit | No SQL execution or authentication bypass occurs; service/data layer must use safe parameterized database access | Critical |
| LOGIN-042 | Script-like input in username | Enter a script-like string and submit | No script executes; any returned error is rendered safely | Critical |
| LOGIN-043 | Repeated Sign In clicks | Enter test credentials and click Sign In repeatedly | No duplicate or inconsistent authenticated state is created; actual behaviour must be verified in the running application | Medium |

## 6. Security test cases

| Test Case ID | Scenario | Steps | Expected result | Priority |
|---|---|---|---|---|
| LOGIN-SEC-001 | Password is not displayed in clear text | Enter a password | Password field uses password input mode and masks the value | High |
| LOGIN-SEC-002 | Password is not exposed in page markup after submission | Submit invalid credentials; inspect rendered page and DOM | Password value is not repopulated into the rendered password field | High |
| LOGIN-SEC-003 | Error message does not allow reflected XSS | Use a controlled error message containing HTML/script payload | Message is HTML-encoded by the page and no script executes | Critical |
| LOGIN-SEC-004 | Authentication cannot be bypassed by changing client-side values | Attempt to manipulate form fields or client-side validation | Server-side authentication remains authoritative; client-side validation alone must not grant access | Critical |
| LOGIN-SEC-005 | Protected dashboard cannot be accessed without authentication | Open each relevant dashboard URL in a fresh unauthenticated session | Protected pages enforce authorization and redirect/deny access; verify against each dashboard's implementation | Critical |
| LOGIN-SEC-006 | Role-based access is enforced after redirect | Log in using a lower-privilege test account and manually navigate to a higher-privilege dashboard | Server-side authorization denies access to unauthorized roles | Critical |
| LOGIN-SEC-007 | Session fixation resistance | Establish a pre-login session, authenticate, and compare session identifiers using approved test methods | Session identifier handling meets the application's security requirements; implementation must be verified in session/authentication helpers | High |
| LOGIN-SEC-008 | Session expiry | Authenticate, allow session to expire under configured test conditions, then request a protected page | Expired session is not treated as authenticated; actual timeout is configuration-dependent | High |
| LOGIN-SEC-009 | Transport security | Open the login page in the deployed test environment and inspect the URL/response | Credentials are submitted only over HTTPS in environments handling real credentials; current page source alone does not establish HTTPS enforcement | Critical |
| LOGIN-SEC-010 | Brute-force/rate-limit control | Execute controlled repeated failed attempts against a test account | Any configured throttling, lockout, or alert policy works as specified; no such policy is established by the reviewed page files | High |
| LOGIN-SEC-011 | CSRF protection | Assess login form submission against the application's documented CSRF policy | Protection matches the application's security design; the reviewed page markup does not show an explicit anti-CSRF token | High |
| LOGIN-SEC-012 | Authentication secrets are not logged or exposed | Submit a test login and inspect approved logs/network output | Password is not exposed in logs, URLs, client-side scripts, or error output | Critical |

## 7. UI, responsive, and accessibility test cases

| Test Case ID | Scenario | Steps | Expected result | Priority |
|---|---|---|---|---|
| LOGIN-UI-001 | Desktop layout | Open page at a desktop viewport | Login card is centered and controls are visible without unintended overlap | Medium |
| LOGIN-UI-002 | Tablet layout | Open page at a tablet viewport | Login card adapts to the viewport and remains usable | Medium |
| LOGIN-UI-003 | Mobile layout | Open page at a narrow mobile viewport | Username, password, Sign In, Home, and Forgot Password remain usable without horizontal page overflow | High |
| LOGIN-UI-004 | Browser zoom at 200% | Set browser zoom to 200% | Form remains readable and operable; controls do not overlap or become inaccessible | Medium |
| LOGIN-UI-005 | Keyboard-only operation | Navigate using Tab, Shift+Tab, Enter, and Space | User can reach and operate all interactive controls in a logical order | High |
| LOGIN-UI-006 | Username label association | Inspect label/control association and use screen reader | Username label identifies `txtUsername` | Medium |
| LOGIN-UI-007 | Password label association | Inspect label/control association and use screen reader | Password label identifies `txtPassword` | Medium |
| LOGIN-UI-008 | Error announcement | Trigger a failed login and inspect assistive-technology announcement | Error is exposed through the alert region (`role="alert"`) | High |
| LOGIN-UI-009 | Required validation visibility | Submit empty form | Validation messages are visible and associated clearly enough with the relevant fields | High |
| LOGIN-UI-010 | External stylesheet/CDN failure | Block Bootstrap CSS/Icons CDN in a controlled test | Core login fields and submission remain usable; visual degradation is recorded | Medium |

## 8. Integration and negative test cases

| Test Case ID | Scenario | Steps | Expected result | Priority |
|---|---|---|---|---|
| LOGIN-INT-001 | Authentication service returns failure | Configure a controlled authentication failure | Page displays the returned message safely and clears password | High |
| LOGIN-INT-002 | Authentication service dependency unavailable | Simulate database/authentication dependency failure | Application handles the failure without exposing stack traces or sensitive details; exact handling depends on `AuthService` and global error handling | Critical |
| LOGIN-INT-003 | Authentication service returns success with user | Authenticate with valid synthetic account | Authenticated user is stored through `SessionHelper.SetAuthenticatedUser` | Critical |
| LOGIN-INT-004 | Successful login with `MustChangePassword` false | Use valid account with flag false | User is routed to the appropriate dashboard | High |
| LOGIN-INT-005 | Successful login with `MustChangePassword` true | Use valid account with flag true | User is routed to Change Password page before dashboard routing | Critical |
| LOGIN-INT-006 | Verify login request metadata | Submit login in a controlled test and inspect service-level test instrumentation | Request contains trimmed username, entered password, client IP, and user-agent values as assembled by the page | Medium |

## 9. Playwright automation mapping

Suggested automation candidates using Playwright JavaScript and the Page Object Model. These are proposed tests, not executed tests.

| Automation ID | Related test cases | Suggested automation |
|---|---|---|
| AUTO-LOGIN-001 | LOGIN-001, LOGIN-002 | Open login page and assert page title |
| AUTO-LOGIN-002 | LOGIN-004, LOGIN-005, LOGIN-006 | Assert username/password controls and password input type |
| AUTO-LOGIN-003 | LOGIN-009 to LOGIN-011 | Submit empty/partial form and assert required validation |
| AUTO-LOGIN-004 | LOGIN-013, LOGIN-014, LOGIN-016, LOGIN-018 | Submit invalid credentials and assert safe error display and cleared password |
| AUTO-LOGIN-005 | LOGIN-020, LOGIN-021 | Verify Home and Forgot Password destinations |
| AUTO-LOGIN-006 | LOGIN-012, LOGIN-024 to LOGIN-033 | Verify success and role-based redirects using isolated synthetic accounts |
| AUTO-LOGIN-007 | LOGIN-035, LOGIN-036 | Verify username trimming and password preservation through a controlled test environment |
| AUTO-LOGIN-008 | LOGIN-UI-001 to LOGIN-UI-005 | Run responsive and keyboard usability checks |
| AUTO-LOGIN-009 | LOGIN-SEC-003, LOGIN-SEC-005, LOGIN-SEC-006 | Verify error encoding and protected-page authorization |
| AUTO-LOGIN-010 | LOGIN-INT-002 | Verify safe handling of authentication dependency failure |

### 9.1 Suggested Page Object responsibilities

`LoginPage` should encapsulate:
- Navigation to the login URL
- Username and password locators
- Sign In action
- Required-field validation locators
- Error alert locator and text
- Home and Forgot Password links
- Helpers for submitting credentials

Keep credentials in environment variables or a dedicated test-secret mechanism. Do not hardcode real credentials in test files or commit them to Git.

### 9.2 Locator guidance

Prefer accessible role/label locators where supported by the rendered page:

- Username: `getByLabel('Username')`
- Password: `getByLabel('Password')`
- Sign In: `getByRole('button', { name: 'Sign In' })`
- Home: `getByRole('link', { name: /Home/ })`
- Forgot Password: `getByRole('link', { name: 'Forgot password?' })`
- Error: locator for `#pnlError` or its rendered alert role

Confirm the final rendered selectors in the browser before implementing the Page Object.

## 10. Traceability

| Requirement ID | Requirement / behaviour | Related test cases |
|---|---|---|
| REQ-LOGIN-001 | Login page renders and presents the expected controls | LOGIN-001 to LOGIN-008 |
| REQ-LOGIN-002 | Username and password are mandatory | LOGIN-009 to LOGIN-011 |
| REQ-LOGIN-003 | Credentials are authenticated through AuthService | LOGIN-012 to LOGIN-014, LOGIN-INT-001 to LOGIN-INT-003 |
| REQ-LOGIN-004 | Failed login displays a safe error and clears password | LOGIN-013 to LOGIN-018 |
| REQ-LOGIN-005 | Home and Forgot Password navigation works | LOGIN-020, LOGIN-021 |
| REQ-LOGIN-006 | Existing authenticated session is redirected | LOGIN-022 |
| REQ-LOGIN-007 | Password-change requirement is enforced | LOGIN-024, LOGIN-INT-004, LOGIN-INT-005 |
| REQ-LOGIN-008 | Role/permission determines landing dashboard | LOGIN-025 to LOGIN-034 |
| REQ-LOGIN-009 | User input is safely handled | LOGIN-035 to LOGIN-042 |
| REQ-LOGIN-010 | Login page is usable across viewports and assistive technologies | LOGIN-UI-001 to LOGIN-UI-010 |
| REQ-LOGIN-011 | Authentication and protected pages meet security requirements | LOGIN-SEC-001 to LOGIN-SEC-012 |

## 11. Source observations and items requiring further verification

1. The login page applies `RequiredFieldValidator` controls, and the click handler checks `Page.IsValid` before calling the authentication service.
2. The username is trimmed before it is passed to `AuthService`; the password is passed as entered.
3. Failed authentication displays `result.Message`, HTML-encoded through `Server.HtmlEncode`, and clears the password textbox.
4. Successful authentication stores the returned user through `SessionHelper.SetAuthenticatedUser`.
5. `MustChangePassword` is checked before role-based dashboard redirection.
6. Dashboard routing is based on permissions, roles, and user type, with an Employee dashboard fallback.
7. The page source does not establish the internal password hashing/verification algorithm, account lockout rules, MFA, rate limiting, anti-CSRF implementation, session timeout, or HTTPS enforcement. These require review of the relevant service, helper, configuration, and dashboard authorization code.
8. The page uses Bootstrap 5.3.3 and Bootstrap Icons 1.11.3 from CDN. CDN failure behaviour should be checked in the deployed test environment.
9. The separate staff, admin, and CEO login pages are outside this document's scope.

## 12. Execution record template

Record execution results in the test management system or a separate execution report. Do not mark a case Passed until it has actually been run and its evidence reviewed.

| Field | Value |
|---|---|
| Build / release | TBD |
| Environment | TBD |
| Browser and version | TBD |
| Operating system | TBD |
| Tester | TBD |
| Execution date | TBD |
| Total cases | 71 |
| Passed | Not Executed |
| Failed | Not Executed |
| Blocked | Not Executed |
| Not Executed | 71 |

### Defect report minimum fields

- Defect ID
- Related Test Case ID
- Summary
- Environment/build
- Preconditions and test data reference
- Steps to reproduce
- Expected result
- Actual result
- Severity and priority
- Screenshot/video/log evidence (sanitized)
- Status and retest result

---

**Document status:** Draft test specification based on the three customer login page source files listed at the beginning. Update the TBD items and extend service/security coverage after reviewing `AuthService`, `SessionHelper`, authentication configuration, and protected dashboard authorization.
