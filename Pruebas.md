# Types of Tests Performed and Tools Used

- Black Box Functional Tests — Functional (P-01 - P-12)
  - File uploads
  - PQRS integration
  - Queries
  -  UX / interface

- White Box Unit Tests — Backend (PU-01 - PU-48) PEST

  - Controllers
  - Validations
  - Roles
  - PDF generation
  - Electronic index
  - Security

- White Box Unit Tests — Frontend (PF-01 - PF-14) VITE

  - Forms
  - UI rendering
  - Visual states
  - Role-based restrictions
  - Shared components

# Test Plan – Document Management (GeDocs)

This plan details the tests required to validate the functionalities of sequential registration, SHA256 hash generation, and metadata visualization in the GeDocs system.

---

# Black Box Tests — Functional

## 1. File Upload Module (Explorer)

| ID | Test Case | Steps | Expected Result |
---|---|---|---
P-01 | File Upload | 1. Go to the Explorer.<br>2. Select a folder.<br>3. Upload a PDF file. | The file uploads correctly. The "Uploading..." button is unlocked once the process finishes.
P-02 | Sequential Generation | 1. Upload a file in a training group.<br>2. Observe the file_code. | The code must be 001 (or the next one after the last existing file).
P-03 | Hash Generation | 1. Upload a file.<br>2. Verify the "Hash" field. | A SHA256 hash must be displayed (truncated in the UI) and fully visible when hovering the mouse.
P-04 | Name Format | 1. Upload a file documento.pdf. | The name in the explorer must be similar to 2026-Ex-001-008-a1b2c3d4e5-documento.

---

## 2. Integration with PQR

 ID | Test Case | Steps | Expected Result 
---|---|---|---
 **P-05** | PQR Response with Saving | 1. Respond to a PQR.<br>2. Select destination folder.<br>3. Finish response. | A [File](file:///c:/Users/julio/Documents/GitHub/GeDocs/resources/js/Components/ArchiveExplorer/FileExplorer.jsx#10-131) record is generated with the PQR Registration code as `file_code`. 
 **P-06** | Sequence Continuity | 1. Submit PQR (Registration `007`).<br>2. Upload a new file manually. | The new file must obtain code `008`. 

---

## 3. Visualization and Queries

 ID | Test Case | Steps | Expected Result 
---|---|---|---
 **P-07** | List View | 1. Change explorer to list view. | The `file_code` codes and the hashes `[a1b2c3d4]` must be visible next to the name. 
 **P-08** | Electronic Index | 1. Go to the "Electronic Index" tab.<br>2. Select training group and year. | The "Hash" column must display the file's SHA256 value and not its physical path. 
 **P-09** | Search Filters | 1. Use the explorer search bar. | Files must be filterable by name and correctly display their hash metadata. 

---

## 4. Interface Tests (UX)

 ID | Test Case | Steps | Expected Result 
---|---|---|---
 **P-10** | Empty State Centering | 1. Enter an empty folder. | The image and the "No files available" text must be perfectly centered on all screens. 
 **P-11** | "Uploading..." State | 1. Perform an upload.<br>2. Close the modal.<br>3. Try uploading again. | The "Upload" button must be enabled again and must not remain stuck on "Uploading...". 
 **P-12** | Table Scroll | 1. Load a training group with >20 files. | The electronic index table header must remain fixed while scrolling (Sticky header). 

# White Box Tests — Backend

## 1- Administrator User (Admin)

### File: ArchiveTest.php


ID | Test Case | Input Data | Expected Result
-- | -- | -- | --
PU-01 | List archived PQRS | query param archived=true | The administrator can list all archived PQRS without restriction.
PU-02 | Unarchive PQR | PATCH payload archived=false | The PQR correctly changes to a non-archived status.


### File: DashboardTest.php

ID | Test Case | Input Data | Expected Result
-- | -- | -- | --
PU-03 | List all PQRS | GET /api/pqrs | All registered PQRS are displayed.
PU-04 | View detailed thread | PQR id | The complete history is displayed correctly.
PU-05 | Respond to PQR and generate PDF | response payload + PDF data | The PQR is completed and the PDF is generated in the explorer.

### File: DependenceTest.php

ID | Test Case | Input Data | Expected Result
-- | -- | -- | --
PU-06 | Create dependence | name, sheet_number_id, folder_code | The dependence and folders are created automatically.
PU-07 | Prevent duplicate name | duplicate name | The system blocks the creation.
PU-08 | Update dependence | new name | It updates correctly.
PU-09 | Block renaming Single Window | restricted name | Operation rejected.

### File: LoginTest.php

ID | Test Case | Input Data | Expected Result
-- | -- | -- | --
PU-10 | Successful login | valid email, password | Access granted.
PU-11 | Invalid password | incorrect credentials | Authentication rejected.
PU-12 | Non-existent email | invalid email | Access denied.
PU-13 | Required fields | empty email/password | Required validation activated.

### File: NotificationsTest.php

ID | Test Case | Input Data | Expected Result
-- | -- | -- | --
PU-14 | Filter notifications | unread/read filter | Notifications filtered correctly.
PU-15 | Update user status | id + valid status | Status updated.
PU-16 | Invalid status | incorrect status | Operation rejected.

### File: SheetModuleTest.php

ID | Test Case | Input Data | Expected Result
-- | -- | -- | --
PU-17 | Block non-admin actions | non-admin user | Access denied.
PU-18 | Create training group | number | Dependences are created automatically.
PU-19 | Prevent duplicate training group | duplicate number | Creation blocked.
PU-20 | Edit training group | number, state | Correct update.

### File: UserProfileTest.php

ID | Test Case | Input Data | Expected Result
-- | -- | -- | --
PU-21 | Update profile | name, email | Data updated.
PU-22 | Delete account | correct password | Account deleted successfully.

## 2- Apprentice User (Apprentice)

### File: LoginTest.php

ID | Test Case | Input Data | Expected Result
-- | -- | -- | --
PU-23 | Approved login | approved user | Access allowed.
PU-24 | Pending login | status pending | Access blocked.
PU-25 | Invalid password | incorrect credentials | Authentication failed.
PU-26 | Non-existent email | invalid email | Access denied.

### File: RegistrationTest.php

ID | Test Case | Input Data | Expected Result
-- | -- | -- | --
PU-27 | Apprentice registration | valid data | User remains in pending status.
PU-28 | Instructor notification | same payload | Instructor receives notification.

### File: SentTest.php

| ID | Test Case | Expected Result |
|---|---| -- 
| PU-29 | View own archived PQRS | Only views its own dependence. 
| PU-30 | Restriction of other dependences | Does not view external PQRS. 

## 3- Instructor User

### File: LoginTest.php

 ID | Test Case | Expected Result 
---|---|--
 PU-31 | Approved login | Access allowed. 
 PU-32 | Pending login | Access blocked. 

### File: NotificationsTest.php

 ID | Test Case | Expected Result 
---|---|--
 PU-33 | Filter notifications | Correct filtering. 
 PU-34 | Update apprentice status | Status updated. 
 PU-35 | Invalid status | Operation rejected. 

## 4- Shared Backend Tests

### File: CreatePqrsdTest.php

 ID | Test Case | Expected Result 
---|---|--
 PU-36 | Validate required fields | Validation active. 
 PU-37 | Inactive training group | Creation blocked. 
 PU-38 | Validate attachments | Type and size controlled. 
 PU-39 | Create valid PQR | Successful record creation. 

### File: ElectronicIndexTest.php

 ID | Test Case | Expected Result 
---|---
 PU-40 | Create automatic yearly folder | Folder created correctly. 
 PU-41 | List files by year | Files returned correctly. 

### File: ExplorerPdfTest.php

 ID | Test Case | Expected Result 
---|---|--
 PU-42 | Generate PDF | Document stored correctly. 
 PU-43 | Associate document type | Correct final name. 
 PU-44 | Apprentice restriction | Generation blocked. 

### File: ExcelGenerateTest.php

 ID | Test Case | Expected Result 
---|---|--
 PU-45 | Retrieve received PQRS | Correct data. 
 PU-46 | Map sent PQRS | Correct fields. 
 PU-47 | Failure handling | Controlled error. 

### File: UserManagementTest.php

 ID | Test Case | Expected Result 
---|---|-- 
 PU-48 | List users by role | Permissions respected. 


# White Box Tests — Frontend

## 1- Authentication

ID | Test Case | Expected Result
-- | -- | --
PF-01 | Render login form | Fields visible
PF-02 | Empty fields validation | Error messages
PF-03 | Successful login | POST request sent
PF-04 | Invalid login | Error message displayed

## 2- Dashboard

ID | Test Case | Expected Result
-- | -- | --
PF-05 | Render dashboard | Components loaded
PF-06 | Data loading | Information visible
PF-07 | Role restriction | Hidden menus

## 3- Explorer

ID | Test Case | Expected Result
-- | -- | --
PF-08 | Navigate folders | Updated view
PF-09 | File upload UI | “Uploading…” state visible
PF-10 | Display hash | Hash rendered correctly
PF-11 | Empty state | Centered message

## 4- Shared Components

ID | Test Case | Expected Result
-- | -- | --
PF-12 | Notifications | Rendered list
PF-13 | Electronic index | Visible table
PF-14 | Forms | Active validations
---

# Testing Process Context

## Execution Context

The GeDocs system testing process was carried out under a Quality Assurance (QA) approach, combining functional, unit, and manual testing.

The tests were executed in a controlled development environment using an iterative methodology and version control through Git, enabling the progressive identification and correction of issues before the final deployment.

The main objective was to validate:

- Proper operation of the document management system.
- Integrity of archival records.
- Compliance with business rules.
- User experience and visual behavior.

---

## Manual Testing

During this phase, manual reviews were conducted on the main system modules, identifying issues related to:

- Visual adjustments (UI/UX)
- Form validations
- Responsive behaviors
- Role-based access control

The detected issues were recorded, corrected, and revalidated until full functional stability was achieved.
---

## Results

| Evaluated Aspect | Result |
|---|---|
| Overall functionality | Approved |
| System validations | Correct |
| Role-based security | Verified |
| Module integration | Stable |
| User experience | Optimized |

---


# Performance and Accessibility Testing

These tests correspond to the non-functional evaluation of the GeDocs system, focused on measuring performance, resource optimization, and application accessibility.

---

## Performance Results

The following findings were identified:

- High initial load times (LCP).
- Main thread blocking caused by prolonged JavaScript execution.
- Use of non-optimized images.
- Loading of unnecessary resources within the application.
- Latency in server response.

---

## Accessibility Results

Opportunities for improvement were identified in:

- Images without **ALT** attributes.
- Form elements without associated **labels**.
- Low contrast in texts and buttons, affecting readability.
- Interactive components without accessible names for assistive technologies.

## Evaluated Modules

Performance tests were applied to the following system modules:

- Login
- Registration
- Dashboard
- File Explorer
- PQR
- User Profile
- Electronic Index
- Departments
- Requests

---

The tests confirm that the GeDocs system meets the defined functional and technical criteria, ensuring stable behavior prior to its final deployment.

**Annexes:** The complete evidence of test execution is documented in the project's PDF annexes.
