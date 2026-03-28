# Architecture Backlog.

### Database (MySQL)
- [x] Define complete entity-relationship model. 
   
![database](https://github.com/user-attachments/assets/31dffca7-c6cb-4f75-aa6c-5dafd6695d5d)

### External Services

- [x] Integrate external notification service (email).   

<img width="308" height="636" alt="Screenshot 2026-03-25 132856" src="https://github.com/user-attachments/assets/e6491f0b-8ddc-47c9-8e77-a6c17c6094eb" />

### Documentation

- [X] Create component diagrams.

<img width="1048" height="446" alt="Captura de pantalla 2026-03-28 151755" src="https://github.com/user-attachments/assets/cc27a677-e62b-480f-9d2f-7ac9ff9bb5c1" />


- [X] Write glossary of technical terms.  
---

Term | Definition
-- | --
PQR | Petitions, Complaints, Claims, and Suggestions.
GeDocs | Document Management System.
TRD | Records Retention Table. Classifies documents by retention period.
Inertia.js | Library that connects Laravel controllers with React components without a separate REST API.
Sanctum | Laravel package for API token-based authentication.
Spatie | Laravel library for advanced role and permission management.
SPA | Single Page Application. The page does not fully reload; content updates dynamically.
MVC | Model-View-Controller. Software architecture pattern.
Eloquent | Laravel ORM to interact with the database using PHP.
SHA-256 | Hash algorithm to detect duplicate documents when uploading files.
PDF/A | ISO format for long-term preservation of electronic documents.
Soft-delete | Logical deletion: the record is not physically removed but marked as deleted.
Ficha | Training group composed of instructors and learners.
Dependency | Organizational unit to which users and PQRs are assigned.
Ventanilla Única | Role that receives all PQRs and assigns them to the corresponding dependency.
SENA | National Learning Service. Institution for which the platform is developed.

---

# Implemented Stories.

### Authentication and Security
- **HU001**: Registration, Authentication, and Password Recovery  
  Status: Implemented 

### User and Organization Management
- **HU002**: User and Role Management  
  Status: Implemented 
- **HU003**: Groups and Instructors Management  
  Status: Implemented 
- **HU004**: Dependency Management  
  Status: Implemented 

### Documents and Structure
- **HU005**: Hierarchical Folder and Series Structure  
  Status: Implemented 
- **HU006**: Document Upload and Classification  
  Status: Implemented 

### Regulation and Traceability
- **HU007**: Deadline Management and Act Generation  
  Status: Implemented 
- **HU008**: PQRS Management  
  Status: Implemented 

### Document Access and Control
- **HU009**: Document Search and Download  
  Status: Implemented 
- **HU010**: Document Deletion and Restoration  
  Status: Implemented 

### Automation and Communications
- **HU011**: Notifications and Automation  
  Status: Implemented 
- **HU012**: Archived Communications Management  
  Status: Implemented 


# Impact on Security/Performance/Availability.

| Story | Module / Functionality                  | Security Impact  | Performance Impact  | Availability Impact |
|----------|-----------------------------------------|-------------------------|---------------------------|------------------------------|
| HU001    | Registration, Authentication, and Recovery  | Access control, credential validation, secure recovery | Optimized persistent sessions | High availability of login and recovery |
| HU002    | User and Role Management             | Roles and permissions, change traceability | Efficient CRUD with filters | Dashboard always accessible |
| HU003    | Groups and Instructors Management        | Role validation in assignments | CRUD with optimized soft-delete | Continuous group management |
| HU004    | Dependency Management                 | Role-based permissions, deletion validation | Fast CRUD with filters | Organizational structure available |
| HU005    | Hierarchical Folder/Series Structure| Regulatory validation and hierarchy | Efficient folder tree | Stable document organization |
| HU006    | Document Upload and Classification     | Duplicate validation via hash, secure metadata | Automated PDF/A conversion | Repository accessible and reliable |
| HU007    | Deadline Management and Acts               | Mandatory deadline validation | Fast act generation | Regulatory compliance guaranteed |
| HU008    | PQRS Management                         | Role and status control | Optimized inbox, advanced filters | PQRS available in real time |
| HU009    | Document Search and Download       | Access control on downloads | DB indexes for fast searches | Stable bulk download |
| HU010    | Document Deletion and Restoration| Action audit, traceability | Efficient trash with filters | Restoration and deletion available |
| HU011    | Notifications and Automation           | Security in alert delivery | Efficient notification engine | Alerts available at all times |
| HU012    | Archived Communications               | Deadline validation, audit | Optimized archiving/unarchiving | Archived inbox always accessible |