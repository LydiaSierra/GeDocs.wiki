# Architecture Backlog.

### Database (MySQL)
- [x] Define complete entity-relationship model. 
  
![diagrama base de datos](https://github.com/user-attachments/assets/e94bed1d-8a1f-47ab-9a7e-2ebbb3dfe71a)


### External Services

- [x] Integrate external notification service (email).   

<img width="308" height="636" alt="Screenshot 2026-03-25 132856" src="https://github.com/user-attachments/assets/e6491f0b-8ddc-47c9-8e77-a6c17c6094eb" />

### Documentation

- [X] Create component diagrams.

<img width="1047" height="448" alt="Captura de pantalla 2026-03-30 122714" src="https://github.com/user-attachments/assets/fd83a6e4-909f-48d0-ba02-9cd2b34c7e4f" />


- [X] Write glossary of technical terms.  
---

Term | Definition
-- | --
# Glossary of Technical Terms

| Term           | Definition                                                                 |
|----------------|-----------------------------------------------------------------------------|
| PQR            | Petitions, Complaints, Claims, and Suggestions.                            |
| GeDocs         | Document Management System for SENA.                                       |
| TRD            | Records Retention Table. Classifies documents according to their retention period. |
| Inertia.js     | Library that connects Laravel controllers with React components without a separate REST API. |
| Sanctum        | Laravel package for API token-based authentication.                        |
| Spatie         | Laravel library for advanced role and permission management.               |
| SPA            | Single Page Application. The page does not fully reload; content updates dynamically. |
| MVC            | Model-View-Controller. Software architecture pattern.                      |
| Eloquent       | Laravel ORM to interact with the database using PHP.                       |
| PDF/A          | ISO format for long-term preservation of electronic documents.             |
| Soft-delete    | Logical deletion: the record is not physically removed but marked as deleted. |
| Training Group | SENA learning group composed of instructors and learners.                  |
| Dependency     | Organizational unit to which users and PQRs are assigned.                  |
| Single Window  | Role responsible for receiving all PQRs and assigning them to the corresponding dependency. |
| SENA           | National Learning Service. Institution for which the platform is developed. |


---


# Implemented User Stories

| Story  | Module / Functionality                  | Implementation Status |
|--------|------------------------------------------|-----------------------|
| HU001  | Registration, Authentication, and Password Recovery | Implemented |
| HU002  | User and Role Management                 | Implemented |
| HU003  | Course Sheets and Instructor Management  | Implemented |
| HU004  | Dependency Management (Series/Subseries) | Implemented |
| HU005  | Hierarchical Folder Structure            | Implemented |
| HU006  | Document Upload and Classification       | Implemented |
| HU007  | Deadline Management and Act Generation   | Implemented |
| HU008  | PQRS Management                          | Implemented |
| HU009  | Document Search and Download             | Implemented |
| HU010  | Document Deletion and Restoration        | Implemented |
| HU011  | Notifications and Automation             | Implemented |
| HU012  | Automatic Generation of Acts and Radicados | Implemented |
| HU013  | Document Download                        | Implemented |


# Impact on Security/Performance/Availability.

# Impact on Security / Performance / Availability

| Story  | Module / Functionality                  | Security Impact                                      | Performance Impact                        | Availability Impact                          |
|--------|------------------------------------------|------------------------------------------------------|--------------------------------------------|----------------------------------------------|
| HU001  | Registration, Authentication, and Recovery | Access control, credential validation, secure recovery | Optimized persistent sessions              | High availability of login and recovery       |
| HU002  | User and Role Management                 | Roles and permissions, change traceability           | Efficient CRUD with filters                | Dashboard always accessible                   |
| HU003  | Course Sheets and Instructor Management  | Role validation in assignments                       | CRUD with optimized soft-delete            | Continuous group management                   |
| HU004  | Dependency Management (Series/Subseries) | Role-based permissions, deletion validation          | Fast CRUD with filters                     | Organizational structure available            |
| HU005  | Hierarchical Folder Structure            | Regulatory validation and hierarchy                  | Efficient folder tree                      | Stable document organization                  |
| HU006  | Document Upload and Classification       | Duplicate validation via hash, secure metadata       | Automated PDF/A conversion                 | Repository accessible and reliable            |
| HU007  | Deadline Management and Act Generation   | Mandatory deadline validation                        | Fast act generation                        | Regulatory compliance guaranteed              |
| HU008  | PQRS Management                          | Role and status control                              | Optimized inbox, advanced filters          | PQRS available in real time                   |
| HU009  | Document Search and Download             | Access control on downloads                          | DB indexes for fast searches               | Stable bulk download                          |
| HU010  | Document Deletion and Restoration        | Action audit, traceability                           | Efficient trash with filters               | Restoration and deletion available            |
| HU011  | Notifications and Automation             | Security in alert delivery                           | Efficient notification engine              | Alerts available at all times                 |
| HU012  | Automatic Generation of Acts and Radicados | Legal evidence, immutable records, audit trail       | Optimized act generation and storage       | Acts permanently available                    |
| HU013  | Document Download                        | Access control, compliance validation                | Optimized ZIP generation and downloads     | Offline access guaranteed                     |
