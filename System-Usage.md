# Main Use Cases

The following use cases represent the most relevant interactions between system actors and its functionalities, aligned with user stories HU001–HU013:

## Administrator

- Identity Management: Register users, authenticate them, and recover passwords (HU001).
- Access Control: Manage users, roles, and granular permissions with auditing (HU002).
- Regulatory Configuration: Define the hierarchy of Document Series and Subseries (HU003).
- Governance and Deadlines: Establish submission deadlines and supervise the automatic generation of records with Unique Registration Numbers (HU006, HU007).
- Group Management: Manage training groups and associate documents with specific groups (HU011).
- Maintenance: Manage the recycle bin, restore files, and perform consultations (HU010, HU012).

## Standard User (Apprentice and Instructor)

- Upload Operations: Upload documents with hash validation, metadata processing, and automatic conversion to PDF/A (HU005).
- Information Retrieval: Perform advanced searches using filters by series, date, or training group (HU008).
- File Management: Organize documents into folders and download files in ZIP format (HU004, HU009).
- Tracking: Receive automatic notifications for deadlines and successful uploads (HU013).


# System Flows

Flows describe step by step how actors interact with the system during key processes:

## Access, Security, and Recovery (HU001)

- Authentication: The user enters their credentials; the system validates the identity and generates a secure session token.
- Account Recovery: If the password is forgotten, the system sends a temporary token to the registered email to allow a secure password reset.

## User, Role, and Permission Management (HU002)

- Profile Administration: The Super Administrator creates or edits users by assigning them to a Department and a specific Role.
- Selective Activation: Deactivate users without losing their action history within the system.
- Permission Synchronization: Any change in a user’s role is immediately reflected in their navigation panel and capabilities within the platform.

## Document Structure Configuration (HU003, HU004)

- Regulatory Definition: The Administrator creates Series and Subseries, assigning unique codes and descriptions.
- Folder Hierarchy: A hierarchical file-explorer–type structure is built, where folders are linked to the defined series/subseries.
- Classification Inheritance: Documents uploaded to these folders automatically inherit the classification and access permissions from the parent folder.

## Upload, Preservation, and Registration (HU005, HU007)

- Integrity Validation: When uploading a PDF, the system verifies that it is not a duplicate.
- Automatic Conversion: An asynchronous process converts the original file into the long-term preservation format PDF/A.
- Registration Assignment: After a successful upload, the system automatically generates a Record with a Unique Sequential Registration Number, serving as legal evidence of the event.

## Deadline Control and Notifications (HU006, HU013)

- Deadline Setting: The Administrator assigns submission deadlines to specific folders or training groups.
- Preventive Alerts: The notification engine automatically sends alerts to the user days before the deadline.
- Cycle Closure: Once the deadline expires, the system automatically blocks the upload of new files.

## Search, Filters, and Bulk Download (HU008, HU009)

- Advanced Query: The user locates information by applying combined filters based on training group, series, date range, or content.
- Hierarchy Preservation: Bulk downloads maintain exactly the same folder structure defined in the system to facilitate access.

## Training Group and Cohort Management (HU011)

- Logistical Grouping: The administrator creates Training Group records, allowing all technical and administrative documentation to be associated with this identifying code.


## Traceability and Recycle Bin (HU010, HU012)

- Deletion Cycle: Deleted documents are moved to a Recycle Bin.
- Restoration: The system allows the file to be recovered with all its metadata intact.