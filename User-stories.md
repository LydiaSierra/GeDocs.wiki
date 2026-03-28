# HU001  Registration, Authentication, and Password Recovery

| HU001 | Registration, Authentication, and Password Recovery | Responsible |
|-------|------------------|-------------|
| Element | Description | Lydia Sierra |
| User | As a user, I want to register, log in, and recover my password to securely access the system. | |
| Acceptance Criteria | - Registration with data and role validation<br> - Login with role-based redirection<br> - Password recovery via email<br> - Clear error messages and persistent session | |
| Prototype | <img width="800" height="303" alt="Screenshot 2026-03-26 163537" src="https://github.com/user-attachments/assets/fd1f679e-5827-4cae-8d22-cd4a37a801cb" /> |
| Technical Notes | - Required fields: document type, number, name, email, role, dependency, password<br> - Validation for empty fields, duplicate emails, and weak passwords<br> - Automatic redirection based on role (Learner, Instructor, Admin, Single Window)<br> - Password recovery with token sent via email<br> - Integration with Laravel Breeze for authentication<br> - Responsive interface for mobile devices | |
| Criterion | Review | |
| Independent | Functions without depending on other modules | |
| Negotiable | Design or flow can be adjusted as needed | |
| Valuable | Enables secure and personalized access | |
| Estimable | Measurable in development and testing effort | |
| Small | Implementable within a sprint | |
| Verifiable | Validatable through login and recovery tests | |

---

# HU002  User and Role Management

| HU002 | User and Role Management | Responsible |
|-------|-------------------------------|-------------|
| Element | Description | Julio Alexis Hoyos |
| User | As an administrator, I want to create, edit, delete, and assign roles to users to control access and responsibilities within the system. | |
| Acceptance Criteria | - User CRUD with roles: User, Instructor, Learner, Special Roles (Single Window, Treasury, etc.), Administrator<br> - Permission assignment and access validation<br> - Change history tracking<br> - Search filters and universal search bar<br> - Activation/deactivation of users<br> - Export list to Excel<br> - Deletion of users or sheets | |
| Prototype | <img width="1919" height="300" alt="Screenshot 2026-03-26 233341" src="https://github.com/user-attachments/assets/ae96260c-04c0-4319-9578-5751b8d4bce2" /> |
| Technical Notes | - Interface located in the dashboard, visible only to administrators<br> - Roles must take effect within the system<br> - API protected for role changes, accessible only by administrators<br> - Universal search bar with queries and filters applied to the users section<br> - Full user data view and complete profile editing<br> - Field validation: document type, number, name, email, role, dependency, password<br> - Preserve change history | |
| Criterion | Review | |
| Independent | Functions without depending on other modules | |
| Negotiable | Roles and permissions adjustable | |
| Valuable | Access control, security, and traceability | |
| Estimable | Measurable in development, testing, and role validation effort | |
| Small | Implementable within a sprint | |
| Verifiable | Validatable by creating, editing, filtering, and deleting users with access control | |

---

# HU003  Course Sheets and Instructor Management

| HU003 | Course Sheets and Instructor Management | Responsible |
|-------|----------------------------------------|-------------|
| Element | Description | Sebastian Castellanos / Juan Manuel Velez |
| User | As an administrator, I want to create, edit, and delete course sheets, and assign instructors to organize the training system by groups. | |
| Acceptance Criteria | - Complete CRUD of course sheets with validation<br> - Assignment of one or more instructors per sheet<br> - View learners by sheet<br> - Deletion only if no associated data<br> - Filters and universal search | |
| Prototype | <img width="1917" height="250" alt="Screenshot 2026-03-26 234627" src="https://github.com/user-attachments/assets/6454c5cf-5c99-47f7-b6b4-d321bcbe2c8e" /> |
| Technical Notes | - Complete CRUD with unique code validation<br> - Assignment of instructors via protected API<br> - Role validation: only administrators can create and assign<br> - Full view of sheet data (name, code, dependency, learners)<br> - Universal search bar with filters applied to the sheets section<br> - Instructors can accept learners in their sheets | |
| Criterion | Review | |
| Independent | Functions without depending on other modules | |
| Negotiable | Sheet fields adjustable | |
| Valuable | Allows organizing the training system and assigning responsible instructors per group | |
| Estimable | Measurable in development and testing effort | |
| Small | Implementable within a sprint | |
| Verifiable | Validatable by creating, editing, assigning, and deleting sheets with instructors, documents, and filters | |

---
# HU004  Management of Dependencies (Documentary Series and Subseries)

| HU004 | Management of Dependencies (Documentary Series and Subseries) | Responsible |
|-------|--------------------------------------|-------------|
| Element | Description | Julio Alexis Hoyos / Juan Manuel Velez |
| User | As an administrator or instructor, I want to create, edit, and delete dependencies (series and subseries) to classify documents according to archival standards. | |
| Acceptance Criteria | - Complete CRUD of dependencies and subseries with multiple hierarchy<br> - Unique code validation per series<br> - Tree-like hierarchical view<br> - Assign a learner per dependency<br> - Rename dependencies<br> - Deletion only if the dependency is empty<br> - Role-based permission validation | |
| Prototype | <img width="1205" height="200" alt="Screenshot 2026-03-27 035806" src="https://github.com/user-attachments/assets/27620853-bcdc-420b-9244-6dfc16d96b6e" /> |
| Technical Notes | - Dependencies can be freely created and deleted according to the structure<br> - Starts with a standard editable structure<br> - CRUD accessible to instructors and administrators<br> - Validation to prevent deletion if associated data exists<br> - Assign learner as responsible | |
| Criterion | Review | |
| Independent | Works independently of other modules | |
| Negotiable | Fields and validations adjustable | |
| Valuable | Allows adaptation of organizational structure and assignment of responsible persons per area | |
| Estimable | Measurable in development and testing effort | |
| Small | Implementable in a sprint | |
| Verifiable | Validatable by creating, modifying, and deleting dependencies (series and subseries) with validations | |

---

# HU005  Hierarchical Folder Structure

| HU005 | Hierarchical Folder Structure | Responsible |
|-------|-------------------------------|-------------|
| Element | Description | Julio Alexis Hoyos |
| User | As an instructor or administrator, I want to create folders, sections, series, and subseries to organize documents hierarchically according to applicable regulations. | |
| Acceptance Criteria | - Complete CRUD of folders, series, and subseries<br> - Hierarchy validation and deletion restrictions<br> - Initial structure editable per course sheet<br> - Clear hierarchical view | |
| Prototype | <img width="1917" height="300" alt="Screenshot 2026-03-27 040429" src="https://github.com/user-attachments/assets/ca571696-27aa-49ff-afbd-2524c82a1a1f" /> |
| Technical Notes | - Series include name, code, description, and applicable regulations<br> - Unique code validation per series<br> - Series editable or deletable<br> - Configuration screen with editable form and list<br> - Independent structure adjustable per current regulations<br> - Documents inherit folder classification | |
| Criterion | Review | |
| Independent | Works independently of other modules | |
| Negotiable | Fields and validations adjustable per regulation | |
| Valuable | Organizes documents in a structured, compliant manner | |
| Estimable | Measurable in development and testing effort | |
| Small | Implementable in a sprint with functional tests | |
| Verifiable | Validatable by creating, editing, and deleting folders, series, and subseries | |

---

# HU006  Document Upload and Classification

| HU006 | Document Upload and Classification | Responsible |
|-------|----------------------------------------|-------------|
| Element | Description | Julio Alexis Hoyos / Luisa Coy |
| User | As a learner, instructor, or dependency, I want to upload PDFs with automatic validation to ensure traceability and digital preservation. | |
| Acceptance Criteria | - Upload PDF files<br> - Duplicate validation via hash<br> - Automatic conversion to PDF/A<br> - Complete metadata registration (user, date, dependency, series/subseries)<br> - Organized in TRD (Document Retention Table)<br> - TRD exportable to Excel<br> - Delivery deadline validation | |
| Prototype | <img width="809" height="158" alt="Screenshot 2026-03-27 042737" src="https://github.com/user-attachments/assets/a955bae3-de34-4ca5-a0d1-e72e2108fa65" /> |
| Technical Notes | - Drag-and-drop or button upload<br> - Duplicate validation using hash<br> - Automatic PDF/A conversion<br> - Metadata registration: user, date, dependency, series/subseries<br> - TRD organization exportable to Excel<br> - Learners can upload files related to PQRS and their dependency<br> - Instructors and dependencies can manage internal files<br> - Deadline control | |
| Criterion | Review | |
| Independent | Works independently of other modules | |
| Negotiable | Metadata fields adjustable per regulation | |
| Valuable | Ensures traceability and document preservation | |
| Estimable | Measurable in development and testing effort | |
| Small | Implementable in a sprint | |
| Verifiable | Validatable by uploading, classifying, and exporting documents with full metadata | |

---

---

# HU007  Deadline Management and Act Generation

| HU007 | Deadline Management and Act Generation | Responsible |
|-------|------------------------|-------------|
| Element | Description | Juan Manuel Rios / Lydia Sierra |
| User | As an administrator, instructor, or dependency, I want to set response deadlines and generate official acts to ensure compliance and traceability of PQRS. | |
| Acceptance Criteria | - Set response deadlines<br> - Modify deadlines if necessary<br> - View deadlines with color codes (green: active, yellow: upcoming, red: expired)<br> - Generate acts in PDF format<br> - Export TRD to Excel<br> - Validate deadlines before archiving PQRS<br> - Automatic block upon expired deadlines | |
| Prototype | <img width="1206" height="543" alt="Screenshot 2026-03-27 041502" src="https://github.com/user-attachments/assets/c2beaa20-f709-4921-bf45-35f13943258e" /> |
| Technical Notes | - Color codes for compliance status<br> - Fillable templates for acts<br> - Automatic conversion of acts to PDF<br> - TRD export to Excel<br> - Admin and instructors can set and modify PQRS deadlines<br> - Mandatory deadline validation before archiving communications<br> - Consolidated act generation including all submitted documents<br> - Notification system | |
| Criterion | Review | |
| Independent | Works independently of other modules | |
| Negotiable | Deadlines and act formats adjustable per regulation | |
| Valuable | Ensures regulatory compliance and document traceability | |
| Estimable | Measurable in development and testing effort | |
| Small | Implementable in a sprint | |
| Verifiable | Validatable by setting deadlines, generating acts, and exporting TRD | |

---

# HU008  PQRS Management

| HU008 | PQRS Management | Responsible |
|-------|-----------------------------------|-------------|
| Element | Description | Luisa Coy |
| User | As a dependency or single-window service, I want to accept, reject, classify, and filter PQRS to manage requests according to regulations. | |
| Acceptance Criteria | - Inbox reception of PQRS<br> - PQRS statuses: Unread, Read, Archived<br> - CRUD operations on PQRS (create, update status, archive)<br> - Respond via email with attachments<br> - Assign PQRS to dependencies from single-window service<br> - Return PQRS if assigned incorrectly<br> - Filters by status, dependency, and date<br> - Guests can create PQRS and check status<br> - Learners can view PQRS of their dependency and request review<br> - Instructors can modify PQRS status and set response deadlines | |
| Prototype | <img width="1080" height="400" alt="Screenshot 2026-03-27 042508" src="https://github.com/user-attachments/assets/56e40909-c85a-45dd-9a7b-19e222133d3f" /> |
| Technical Notes | - Inbox interface connected to database<br> - Mobile responsive<br> - Validated CRUD forms<br> - Email responses recorded in communication thread<br> - Dropdown to assign dependency with confirmation modal<br> - Button to return PQRS with “wrong assignment” label<br> - Role validation: admin and instructors see only assigned sheets; single-window sees all<br> - Universal filters applied (status, dependency, date)<br> - Learners can upload files related to PQRS<br> - Guests limited to creation and status check | |
| Criterion | Review | |
| Independent | Works independently of other modules | |
| Negotiable | Classification and assignment rules adjustable per regulation | |
| Valuable | Efficient and regulatory-compliant management of citizen requests | |
| Estimable | Measurable in development and testing effort | |
| Small | Implementable in a sprint | |
| Verifiable | Validatable by creating, assigning, replying, returning, and filtering PQRS with state control | |

---

# HU009  Document Search and Download

| HU009 | Document Search and Download | Responsible |
|-------|-------------------------------|-------------|
| Element | Description | Julio Alexis Hoyos |
| User | As a user or dependency, I want to search documents with multiple filters and download them for quick access. | |
| Acceptance Criteria | - Simple and advanced search<br> - Custom filters for folders, acts, and documents<br> - Individual file download<br> - Multiple file download via Ctrl+Click<br> - Bulk folder download as ZIP<br> - PDF viewer with metadata | |
| Prototype | <img width="782" height="377" alt="Screenshot 2026-03-27 043021" src="https://github.com/user-attachments/assets/eb13276c-facf-4707-82eb-86bd6bf40f8c" /> |
| Technical Notes | - Universal search bar with filters<br> - Individual download via context menu or direct click<br> - Multiple selection with Ctrl+Click<br> - Bulk folder download in ZIP<br> - PDF viewer with metadata (user, date, dependency, series/subseries)<br> - All roles can access search and download | |
| Criterion | Review | |
| Independent | Works independently of other modules | |
| Negotiable | Filters and download formats adjustable | |
| Valuable | Fast and efficient access to documents | |
| Estimable | Measurable in development and testing effort | |
| Small | Implementable in a sprint | |
| Verifiable | Validatable by searching, filtering, viewing, and downloading documents | |

---

# HU010  Document Deletion and Restoration

| HU010 | Document Deletion and Restoration | Responsible |
|-------|------------------------|-------------|
| Element | Description | Julio Alexis Hoyos |
| User | As an administrator or instructor, I want to delete and restore documents to maintain order without losing traceability. | |
| Acceptance Criteria | - Move documents to trash with deletion act<br> - Restore with original metadata and act<br> - Trash view with filters<br> - Unarchive communications and return to inbox if needed | |
| Prototype | <img width="1488" height="240" alt="Screenshot 2026-03-27 043332" src="https://github.com/user-attachments/assets/5bdc394b-4f3d-488f-9667-b2887943a97c" /> |
| Technical Notes | - “Return to single-window” button with confirmation modal<br> - “Unarchive” button for archived communications | |
| Criterion | Review | |
| Independent | Works independently of other modules | |
| Negotiable | Deletion and restoration rules adjustable per regulation | |
| Valuable | Maintains full traceability and prevents accidental loss | |
| Estimable | Measurable in development and testing effort | |
| Small | Implementable in a sprint | |
| Verifiable | Validatable by deleting, restoring, returning, and unarchiving documents and communications | |

---

# HU011  Notifications and Automation

| HU011 | Notifications and Automation | Responsible |
|-------|------------------------|-------------|
| Element | Description | Julio Alexis Hoyos / Juan Manuel Rios / Johan Alexis Rendon |
| User | As an administrator, I want to manage notifications to stay informed about deadlines and actions. | |
| Acceptance Criteria | - CRUD of sheets with validation<br> - Assign instructors to sheets<br> - View learners per sheet<br> - Deletion only if no data associated<br> - Filters and universal search<br> - Notifications for upcoming deadlines<br> - Notifications for successful uploads<br> - Notifications for act generation<br> - Notifications for role or permission assignment | |
| Prototype | <img width="1916" height="279" alt="Screenshot 2026-03-27 045915" src="https://github.com/user-attachments/assets/45a23969-78e8-423a-8374-63d1b98a149c" /> |
| Technical Notes | - CRUD with soft-delete<br> - Notification center with full history<br> - Protected API for instructor assignment<br> - User-configurable notifications (email, frequency)<br> - Role validation for admin-only actions<br> - Full sheet data view<br> - Instructors can manage learners if approved | |
| Criterion | Review | |
| Independent | Works independently of other modules | |
| Negotiable | Types and frequency of notifications adjustable | |
| Valuable | Keeps users informed of important events | |
| Estimable | Measurable in development and testing effort | |
| Small | Implementable in a sprint | |
| Verifiable | Validatable by receiving notifications from various events | |

---

# HU012  Automatic Generation of Acts and Radicados

| HU012 | Automatic Generation of Acts and Radicados | Responsible |
|-------|------------------------|-------------|
| Element | Description | Luisa Coy / Juan Manuel Rios / Lydia Sierra |
| User | As a system, I want to automatically generate acts with unique radicados to maintain legal evidence of important events. | |
| Acceptance Criteria | - Generate act upon deadline expiration with consolidated document list<br> - Generate act when deleting a document<br> - Assign unique consecutive radicado<br> - Include metadata: date/time, document ID, name, number of pages, law code<br> - Automatic PDF conversion<br> - Permanent act storage<br> - Automatic email to responsible parties | |
| Prototype | <img width="208" height="436" alt="Screenshot 2026-03-25 132856" src="https://github.com/user-attachments/assets/3ceeeb29-6936-47a5-97d0-59b26e84ca42" /> |
| Technical Notes | - Editable HTML templates<br> - Consecutive numbering with transaction lock in DB<br> - Separate repository for acts<br> - PDF conversion library<br> - Email sending with attachment<br> - Acts immutable once generated | |
| Criterion | Review | |
| Independent | Works automatically without manual intervention | |
| Negotiable | Format and content adjustable per regulation | |
| Valuable | Ensures legal evidence and compliance | |
| Estimable | Measurable in development and testing effort | |
| Small | Implementable in a sprint | |
| Verifiable | Validatable by checking automatic generation of acts on deletion and expired deadlines | |

---

# HU013  Document Download

| HU013 | Document Download | Responsible |
|-------|------------------------|-------------|
| Element | Description | Julio Alexis Hoyos |
| User | As a user with permissions, I want to download documents individually or in bulk to access offline files. | |
| Acceptance Criteria | - Individual download in PDF/A<br> - Multiple selection via checkboxes or Ctrl+Click<br> - Download entire folders as ZIP<br> - Maintain folder structure in ZIP | |
| Prototype | <img width="1496" height="300" alt="Screenshot 2026-03-27 045200" src="https://github.com/user-attachments/assets/5b1dbead-de31-42a8-b85e-20cc12235312" /> |
| Technical Notes | - Individual download via context menu or direct button<br> - ZIP generation<br> - Completion notification | |
| Criterion | Review | |
| Independent | Works independently of other modules | |
| Negotiable | Download formats adjustable per regulation | |
| Valuable | Ensures legal evidence and compliance | |
| Estimable | Measurable in development and testing effort | |
| Small | Implementable in a sprint | |
| Verifiable | Validatable by downloading single or multiple documents and folders | |

---