# NexBank Homepage – Detailed Test Cases

- **Document version:** 1.0
- **Last updated:** 2026-12-04
- **Status:** Draft – source-derived test design
- **Application page:** `NexBank.Web/Public/Home.aspx`
- **Code-behind:** `NexBank.Web/Public/Home.aspx.cs`
- **Execution status:** All cases Not Executed

## Scope and source evidence

The cases are based on the actual homepage markup and code-behind. Verified page elements include the main navigation, hero CTAs, services cards, dynamic active-branch repeater, four portal links, trust section, final sign-in CTA and footer.

The code-behind calls `BindActiveBranches()` only when `!IsPostBack`. Its SQL query selects rows from `dbo.Branches` where `IsActive = 1`, orders by `State`, `City`, `BranchName`, and substitutes fallback strings for blank/NULL phone and email. On exception, it shows a generic branch-unavailable message. Repeater values use `<%#: Eval(...) %>` data-binding syntax, which HTML-encodes output.

## Test cases

### HOME-001 – Open homepage

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify homepage availability
- **Preconditions:** Web application deployed; database available
- **Test data:** GET ~/Public/Home.aspx
- **Steps:** Open homepage URL
- **Expected result:** Homepage renders without an unhandled error
- **Actual result:** Not Executed
- **Priority:** Critical
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-002 – Verify page title

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify browser title
- **Preconditions:** Homepage loaded
- **Test data:** N/A
- **Steps:** Inspect document title
- **Expected result:** NexBank | Banking with confidence
- **Actual result:** Not Executed
- **Priority:** Low
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-003 – Verify main logo

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Check brand logo visibility
- **Preconditions:** Homepage loaded
- **Test data:** N/A
- **Steps:** Inspect #mainlogo
- **Expected result:** Logo is visible with NexBank alternative text
- **Actual result:** Not Executed
- **Priority:** Medium
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-004 – Click NexBank logo

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify home navigation
- **Preconditions:** Homepage loaded
- **Test data:** N/A
- **Steps:** Click #home-nav
- **Expected result:** Navigates to ~/Public/Home.aspx
- **Actual result:** Not Executed
- **Priority:** High
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-005 – Verify main navigation

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Check navigation links
- **Preconditions:** Homepage loaded
- **Test data:** N/A
- **Steps:** Inspect main navigation
- **Expected result:** Personal, Services, Branches, About, Contact and Sign in are present
- **Actual result:** Not Executed
- **Priority:** Medium
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-006 – Click Personal

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify in-page anchor
- **Preconditions:** Homepage loaded
- **Test data:** N/A
- **Steps:** Click Personal link
- **Expected result:** Navigates to #personal section
- **Actual result:** Not Executed
- **Priority:** Medium
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-007 – Click Services

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify services anchor
- **Preconditions:** Homepage loaded
- **Test data:** N/A
- **Steps:** Click Services link
- **Expected result:** Navigates to #personal section containing services
- **Actual result:** Not Executed
- **Priority:** Medium
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-008 – Click Branches

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify branch anchor
- **Preconditions:** Homepage loaded
- **Test data:** N/A
- **Steps:** Click Branches link
- **Expected result:** Navigates to #branches section
- **Actual result:** Not Executed
- **Priority:** Medium
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-009 – Click About

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify About navigation
- **Preconditions:** Homepage loaded
- **Test data:** N/A
- **Steps:** Click About
- **Expected result:** Navigates to ~/Public/About.aspx
- **Actual result:** Not Executed
- **Priority:** High
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-010 – Click Contact

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify Contact navigation
- **Preconditions:** Homepage loaded
- **Test data:** N/A
- **Steps:** Click Contact
- **Expected result:** Navigates to ~/Public/Contact.aspx
- **Actual result:** Not Executed
- **Priority:** High
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-011 – Click Sign in

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify customer sign-in CTA
- **Preconditions:** Homepage loaded
- **Test data:** N/A
- **Steps:** Click #sign-in
- **Expected result:** Navigates to ~/Public/Login.aspx
- **Actual result:** Not Executed
- **Priority:** Critical
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-012 – Click Access your account

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify hero CTA
- **Preconditions:** Homepage loaded
- **Test data:** N/A
- **Steps:** Click #acess-your-acct
- **Expected result:** Navigates to ~/Public/Login.aspx
- **Actual result:** Not Executed
- **Priority:** Critical
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-013 – Click Explore banking

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify explore CTA
- **Preconditions:** Homepage loaded
- **Test data:** N/A
- **Steps:** Click #explore-bank
- **Expected result:** Navigates to ~/Public/Contact.aspx
- **Actual result:** Not Executed
- **Priority:** Medium
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-014 – Verify service cards

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Check displayed service categories
- **Preconditions:** Homepage loaded
- **Test data:** N/A
- **Steps:** Inspect services section
- **Expected result:** Everyday banking, Payments and transfers, Loans and plans appear
- **Actual result:** Not Executed
- **Priority:** Medium
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-015 – Verify active branch listing

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Check active branch filtering
- **Preconditions:** DB has active and inactive branches
- **Test data:** Synthetic active/inactive branch rows
- **Steps:** Load homepage and inspect branch cards
- **Expected result:** Only IsActive=1 branches are displayed
- **Actual result:** Not Executed
- **Priority:** High
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-016 – Verify branch count

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Check displayed count
- **Preconditions:** Known number of active test branches
- **Test data:** 5 active branches
- **Steps:** Compare litBranchCount with rendered cards
- **Expected result:** Count equals number of active rows returned
- **Actual result:** Not Executed
- **Priority:** High
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-017 – Verify branch details

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Check displayed branch fields
- **Preconditions:** Active branch exists
- **Test data:** Synthetic branch with all fields populated
- **Steps:** Inspect branch card
- **Expected result:** Name, code, address, city, state, postal code, phone and email display
- **Actual result:** Not Executed
- **Priority:** High
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-018 – Verify inactive branch exclusion

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Ensure inactive branches are hidden
- **Preconditions:** DB contains inactive branch
- **Test data:** IsActive=0 branch
- **Steps:** Load homepage; search for branch
- **Expected result:** Inactive branch is not displayed
- **Actual result:** Not Executed
- **Priority:** High
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-019 – Verify branch sorting

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Check SQL ordering
- **Preconditions:** Several active branches exist
- **Test data:** Different State, City and BranchName values
- **Steps:** Load homepage and inspect order
- **Expected result:** Rows sorted ascending by State, City, BranchName
- **Actual result:** Not Executed
- **Priority:** Medium
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-020 – Phone is NULL

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Check phone fallback
- **Preconditions:** Active branch exists
- **Test data:** Phone=NULL
- **Steps:** Load homepage; inspect phone
- **Expected result:** Contact branch for details is displayed
- **Actual result:** Not Executed
- **Priority:** Medium
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-021 – Phone is empty

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Check empty phone fallback
- **Preconditions:** Active branch exists
- **Test data:** Phone=''
- **Steps:** Load homepage; inspect phone
- **Expected result:** Contact branch for details is displayed
- **Actual result:** Not Executed
- **Priority:** Medium
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-022 – Email is NULL

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Check email fallback
- **Preconditions:** Active branch exists
- **Test data:** Email=NULL
- **Steps:** Load homepage; inspect email
- **Expected result:** Email not available is displayed
- **Actual result:** Not Executed
- **Priority:** Medium
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-023 – Email is empty

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Check empty email fallback
- **Preconditions:** Active branch exists
- **Test data:** Email=''
- **Steps:** Load homepage; inspect email
- **Expected result:** Email not available is displayed
- **Actual result:** Not Executed
- **Priority:** Medium
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-024 – No active branches

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Check empty-state message
- **Preconditions:** DB reachable; no active branch records
- **Test data:** Zero rows with IsActive=1
- **Steps:** Load homepage
- **Expected result:** No active branches are currently available message appears
- **Actual result:** Not Executed
- **Priority:** High
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-025 – Branch query failure

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Check exception handling
- **Preconditions:** Test DB environment permits controlled failure
- **Test data:** Simulated SQL connection/query exception
- **Steps:** Load homepage while query fails
- **Expected result:** Warning panel displays generic temporary-unavailable message; no stack trace
- **Actual result:** Not Executed
- **Priority:** Critical
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-026 – Customer Login portal

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify customer portal link
- **Preconditions:** Homepage loaded
- **Test data:** N/A
- **Steps:** Click Customer Login
- **Expected result:** Navigates to ~/Public/Login.aspx
- **Actual result:** Not Executed
- **Priority:** Critical
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-027 – Staff Login portal

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify staff portal link
- **Preconditions:** Homepage loaded
- **Test data:** N/A
- **Steps:** Click CSE / Teller / BM
- **Expected result:** Navigates to ~/Public/StaffLogin.aspx
- **Actual result:** Not Executed
- **Priority:** Critical
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-028 – Admin Login portal

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify admin portal link
- **Preconditions:** Homepage loaded
- **Test data:** N/A
- **Steps:** Click Admin Login
- **Expected result:** Navigates to ~/Public/AdminLogin.aspx
- **Actual result:** Not Executed
- **Priority:** Critical
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-029 – CEO / Executive portal

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify executive portal link
- **Preconditions:** Homepage loaded
- **Test data:** N/A
- **Steps:** Click CEO / Executive
- **Expected result:** Navigates to ~/Public/CEOLogin.aspx
- **Actual result:** Not Executed
- **Priority:** Critical
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-030 – Talk to our team

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify contact CTA
- **Preconditions:** Homepage loaded
- **Test data:** N/A
- **Steps:** Click #talk-to-nexbank
- **Expected result:** Navigates to ~/Public/Contact.aspx
- **Actual result:** Not Executed
- **Priority:** Medium
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-031 – Sign in securely

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify final CTA
- **Preconditions:** Homepage loaded
- **Test data:** N/A
- **Steps:** Click #public-login-two
- **Expected result:** Navigates to ~/Public/Login.aspx
- **Actual result:** Not Executed
- **Priority:** High
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-032 – Footer About and Contact

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify footer navigation
- **Preconditions:** Homepage loaded
- **Test data:** N/A
- **Steps:** Click footer About and Contact separately
- **Expected result:** About.aspx and Contact.aspx open respectively
- **Actual result:** Not Executed
- **Priority:** Medium
- **Test type:** Functional
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-DB-001 – Multiple active branches

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify repeater binding
- **Preconditions:** DB reachable
- **Test data:** 5 active branch rows
- **Steps:** Load homepage
- **Expected result:** All 5 returned active branch cards render
- **Actual result:** Not Executed
- **Priority:** High
- **Test type:** Database/Integration
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-DB-002 – Mixed active/inactive rows

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify active filter
- **Preconditions:** DB reachable
- **Test data:** 3 active, 2 inactive
- **Steps:** Load homepage
- **Expected result:** Only 3 active branch cards render
- **Actual result:** Not Executed
- **Priority:** High
- **Test type:** Database/Integration
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-DB-003 – Zero active rows

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify empty state
- **Preconditions:** DB reachable
- **Test data:** No active rows
- **Steps:** Load homepage
- **Expected result:** Empty-state panel is visible
- **Actual result:** Not Executed
- **Priority:** High
- **Test type:** Database/Integration
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-DB-004 – Special characters in branch fields

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify HTML encoding
- **Preconditions:** Synthetic branch inserted in test DB
- **Test data:** BranchName contains < and > characters
- **Steps:** Load homepage and inspect DOM/text
- **Expected result:** Values render as encoded text, not executable markup
- **Actual result:** Not Executed
- **Priority:** High
- **Test type:** Database/Integration
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-DB-005 – Large active branch result set

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify multiple-row binding
- **Preconditions:** Disposable DB only
- **Test data:** Large synthetic set
- **Steps:** Load homepage and inspect cards/count
- **Expected result:** All returned rows bind; page remains usable
- **Actual result:** Not Executed
- **Priority:** Medium
- **Test type:** Database/Integration
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-DB-006 – Postback behavior

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify Page_Load guard
- **Preconditions:** Homepage has a controlled postback trigger in test harness
- **Test data:** Existing branch data
- **Steps:** Trigger postback; monitor data binding
- **Expected result:** BindActiveBranches is not called again on postback
- **Actual result:** Not Executed
- **Priority:** Medium
- **Test type:** Database/Integration
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-UI-001 – Desktop 1920x1080

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Desktop layout
- **Preconditions:** Homepage loaded
- **Test data:** 1920x1080
- **Steps:** Open homepage and inspect sections
- **Expected result:** No unintended overlap or horizontal overflow
- **Actual result:** Not Executed
- **Priority:** Medium
- **Test type:** Responsive UI
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-UI-002 – Laptop 1366x768

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Laptop layout
- **Preconditions:** Homepage loaded
- **Test data:** 1366x768
- **Steps:** Inspect nav, hero, cards and footer
- **Expected result:** Content remains visible and usable
- **Actual result:** Not Executed
- **Priority:** Medium
- **Test type:** Responsive UI
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-UI-003 – Tablet 768x1024

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Tablet layout
- **Preconditions:** Homepage loaded
- **Test data:** 768x1024
- **Steps:** Inspect navigation and grids
- **Expected result:** Layout adapts without overlapping content
- **Actual result:** Not Executed
- **Priority:** Medium
- **Test type:** Responsive UI
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-UI-004 – Mobile 375x812

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Mobile layout
- **Preconditions:** Homepage loaded
- **Test data:** 375x812
- **Steps:** Inspect all sections
- **Expected result:** Content fits viewport width and remains readable
- **Actual result:** Not Executed
- **Priority:** High
- **Test type:** Responsive UI
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-UI-005 – Mobile navigation toggle

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify collapse menu
- **Preconditions:** Mobile viewport
- **Test data:** N/A
- **Steps:** Tap #btn-mainNavigation twice
- **Expected result:** Menu opens and closes; aria-expanded reflects state
- **Actual result:** Not Executed
- **Priority:** High
- **Test type:** Responsive UI
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-UI-006 – Mobile service cards

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify card stacking
- **Preconditions:** Mobile viewport
- **Test data:** N/A
- **Steps:** Scroll to services
- **Expected result:** Cards stack without clipping
- **Actual result:** Not Executed
- **Priority:** Medium
- **Test type:** Responsive UI
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-UI-007 – Mobile branch cards

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify branch card layout
- **Preconditions:** Mobile viewport; branches exist
- **Test data:** Synthetic branch rows
- **Steps:** Scroll to branches
- **Expected result:** Branch details remain readable without horizontal page scroll
- **Actual result:** Not Executed
- **Priority:** Medium
- **Test type:** Responsive UI
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-UI-008 – Mobile footer

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify footer usability
- **Preconditions:** Mobile viewport
- **Test data:** N/A
- **Steps:** Scroll to footer
- **Expected result:** Footer links remain visible and tappable
- **Actual result:** Not Executed
- **Priority:** Medium
- **Test type:** Responsive UI
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-UI-009 – Browser zoom 200%

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify zoom behavior
- **Preconditions:** Homepage loaded
- **Test data:** 200% zoom
- **Steps:** Set browser zoom to 200%
- **Expected result:** Text and controls remain usable; no content becomes inaccessible
- **Actual result:** Not Executed
- **Priority:** Medium
- **Test type:** Responsive UI
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-UI-010 – Keyboard navigation

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Verify keyboard operation
- **Preconditions:** Homepage loaded
- **Test data:** Keyboard only
- **Steps:** Tab through links and activate selected controls
- **Expected result:** Interactive elements can be reached and activated; focus visible
- **Actual result:** Not Executed
- **Priority:** High
- **Test type:** Responsive UI
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-SEC-001 – HTML-like branch name

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Check encoded data rendering
- **Preconditions:** Disposable QA DB
- **Test data:** Branch name with HTML metacharacters
- **Steps:** Load homepage and inspect rendered output
- **Expected result:** Branch value is HTML encoded by <%#: Eval(...) %>
- **Actual result:** Not Executed
- **Priority:** High
- **Test type:** Security
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-SEC-002 – Script-like branch content

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Check script injection resistance
- **Preconditions:** Disposable QA DB
- **Test data:** Harmless script-like string in branch field
- **Steps:** Load homepage; observe execution and DOM
- **Expected result:** Script does not execute; value displayed as text
- **Actual result:** Not Executed
- **Priority:** Critical
- **Test type:** Security
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-SEC-003 – Inspect page source

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Check server secret exposure
- **Preconditions:** Homepage loaded
- **Test data:** N/A
- **Steps:** View page source and network responses
- **Expected result:** No DB credentials, passwords or connection strings exposed
- **Actual result:** Not Executed
- **Priority:** Critical
- **Test type:** Security
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-SEC-004 – Public branch information scope

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Check public data minimization
- **Preconditions:** Synthetic branch data exists
- **Test data:** Only intended public branch fields
- **Steps:** Inspect response and rendered cards
- **Expected result:** Only fields selected by homepage query are exposed
- **Actual result:** Not Executed
- **Priority:** High
- **Test type:** Security
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-SEC-005 – CDN unavailable

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Check dependency failure behavior
- **Preconditions:** Network interception available
- **Test data:** Block Bootstrap CDN
- **Steps:** Load homepage and inspect layout/navigation
- **Expected result:** No server failure; impact of unavailable CSS/JS is documented
- **Actual result:** Not Executed
- **Priority:** Medium
- **Test type:** Security
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-ACC-001 – Logo alternative text

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Check image accessible name
- **Preconditions:** Homepage loaded
- **Test data:** N/A
- **Steps:** Inspect logo image alt attribute
- **Expected result:** Main logo has meaningful alt text
- **Actual result:** Not Executed
- **Priority:** Low
- **Test type:** Accessibility
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-ACC-002 – Navigation label

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Check accessible navigation name
- **Preconditions:** Homepage loaded
- **Test data:** N/A
- **Steps:** Inspect nav aria-label
- **Expected result:** Main navigation has accessible label
- **Actual result:** Not Executed
- **Priority:** Medium
- **Test type:** Accessibility
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-ACC-003 – Menu expanded state

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Check aria-expanded
- **Preconditions:** Mobile viewport
- **Test data:** N/A
- **Steps:** Toggle navigation open/closed
- **Expected result:** aria-expanded updates to true/false
- **Actual result:** Not Executed
- **Priority:** Medium
- **Test type:** Accessibility
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-ACC-004 – Keyboard-only operation

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Check keyboard access
- **Preconditions:** Homepage loaded
- **Test data:** N/A
- **Steps:** Navigate links using keyboard
- **Expected result:** Links/buttons operable and focus indication visible
- **Actual result:** Not Executed
- **Priority:** High
- **Test type:** Accessibility
- **Automation status:** Candidate
- **Execution status:** Not Executed

### HOME-ACC-005 – Color contrast

- **Requirement ID:** REQ-HOME-001
- **Module:** Public Homepage
- **Objective:** Check text contrast
- **Preconditions:** Homepage loaded
- **Test data:** Rendered color combinations
- **Steps:** Run accessibility contrast audit
- **Expected result:** Text meets WCAG target agreed for project
- **Actual result:** Not Executed
- **Priority:** Medium
- **Test type:** Accessibility
- **Automation status:** Candidate
- **Execution status:** Not Executed

## Source references

- `NexBank.Web/Public/Home.aspx`
- `NexBank.Web/Public/Home.aspx.cs`
- `NexBank.Web/Public/Home.aspx.designer.cs`

## Source-derived observations

1. The navigation link labelled Services points to `#personal`, the same anchor as Personal. This is current markup behavior; confirm whether intentional.
2. Branch list is read directly from `dbo.Branches`; no separate service layer is used in this page's code-behind.
3. The branch query filters active records and sorts by State, City and BranchName.
4. Branch phone/email fallback strings are supplied by SQL `ISNULL(NULLIF(...))`.
5. The catch block displays a generic warning; verify that no exception detail leaks.
6. `Page_Load` binds branches only on initial load; it does not refresh them on postback.
7. Bootstrap CSS, Bootstrap Icons CSS and Bootstrap JS are loaded from CDN references.
8. Destination page functionality should be covered by separate page-specific suites.
