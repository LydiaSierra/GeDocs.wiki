# Development Team

| Name | Role |
|-----------------------------|-----------------------|  
|Genesis Elizabeth Navas Lara |Documentation          |
|Juan Manuel Velez            |Backend                |
|Lydia Sierra                 |Scrum Master           |
|Luisa Coy                    |Backend                |
|Sebastian Catellanos         |Frontend               |
|Johan Alexis Rendón Granada  |Pruebas                |
|Juan Camilo Sanchez Fernandez| Frontend / BackEnd    |
|Juan Manuel Rios Ricaurte    |frontEnd               |
|Julio Alexis Hoyos           |full stack             |

# Project Licenses

### Main License

- The project is distributed under the MIT License, which allows:
- Free use of the software for any purpose.
- Modification and redistribution of the code.
- Inclusion in commercial or private projects.
- Obligation to retain the copyright notice and the license.

### Dependency Licenses
- **React** – MIT License  
- **Tailwind CSS** – MIT License  
- **Laravel** – MIT License  
- **MySQL** – GPL (General Public License)  
- **OAuth2 / JWT** – Apache 2.0 License  
- **Docker** – Apache 2.0 License  
- **GitHub Actions** – MIT License  


### Regulatory Considerations

- Compliance with Law 594 of 2000 (General Archives Law of Colombia).
- Reference to international standards such as ISO 15489 (records management) and ISO 14721 OAIS (digital preservation).
- Software licenses are aligned with regulations on document preservation and access.


# References and Related Projects

### Regulatory and Technical References

- ISO 15489 – Records Management.
- ISO 14721 (OAIS) – Reference Model for Digital Preservation.
- Law 594 of 2000 (Colombia) – General Archives Law.
- Guidelines of the General Archive of the Nation regarding Records Retention Schedules (TRD).
- Official documentation for:
- React and Tailwind CSS
- Laravel (modular architecture and REST APIs)
- MySQL (normalization and security)
- OAuth2/JWT (authentication)
- Notification services (email, alerts)


### Related Projects

- ORFEO
Open-source document management system used in Colombian public institutions.
A key reference due to its compliance with Law 594 of 2000 and the guidelines of the General Archive of the Nation.
Features: correspondence registration, records management, TRD, and document traceability.
- Institutional PQRS Systems
Examples of citizen service platforms used in public entities.
- Document Management in Universities and Training Centers
Use cases of Records Retention Schedules (TRD) and digital preservation applied in academic environments.
- Institutional Repositories
Implementations of NAS or cloud storage for official documents.

---

### Note
This section provides context for the project within international standards, national regulations, and previous experiences, strengthening the system’s documentation and traceability.

## Glossary of Terms

### Architecture and Components

- Frontend: The visible part of the system, developed using React and Tailwind CSS, where users interact.
- Backend: System logic implemented in Laravel, responsible for managing processes, business rules, and database connectivity.
- Database: Structured information storage containing tables for users, roles, documents, metadata, PQRS, records, and audits.
- File Repository: Storage space for original documents, files converted to PDF/A, and PQRS attachments.
- External Services: External authentication and notification systems (email, alerts).


### Key Functionalities

- PQRS: Requests, Complaints, Claims, and Suggestions managed within the system.
- TRD (Records Retention Schedule): Archival instrument that defines document retention periods and final disposition.
- Ingestion: Process of bulk uploading documents into the system, including duplicate validation and metadata extraction.
- PDF/A Conversion: Transformation of documents into a standard format for digital preservation.
- Universal Search Engine: Tool that enables searching for documents and metadata across the entire system.


### User Roles

- Apprentice: User who consults documents and submits PQRS requests.
- Instructor: User who manages training groups and associated departments.
- Department: Administrative unit responsible for specific documents and processes.
- Administrator: User with full control over system configuration, security, and auditing.


## Development Tools

### Code Editor

- Visual Studio Code: Code editor used for development.

### Version Control and Collaboration

- GitHub: Version control and collaboration platform.

### Design

- Figma: UI/UX design and prototyping tool used to create the system mockups and interface designs.

### Database Management

- MySQL Workbench: Visual tool for database design, management, and query execution.

### API Testing

- Postman: Tool used for testing and validating API endpoints during development.

### Backend Tools

- Composer: PHP dependency manager used to install and manage backend packages.
- Laravel Breeze: Starter kit used as the base authentication scaffolding.
- Laravel Pint: PHP code formatter used to maintain consistent code style.
- Laravel Sail: Docker-based development environment for local setup.
- PEST PHP: Testing framework used for backend unit tests.

### Frontend Tools

- Node.js / npm: JavaScript runtime and package manager used to install and manage frontend dependencies.
- Vite: Frontend bundler and development server, also used for frontend unit testing.