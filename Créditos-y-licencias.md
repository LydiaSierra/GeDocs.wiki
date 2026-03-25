# Equipo de desarrollo 

# GRUPO 1
|Nombre                       |Rol                    |
|-----------------------------|-----------------------|  
|Genesis Elizabeth Navas Lara |Documentación          |
|Juan Manuel Velez            |BackEnd                |
|Lydia Sierra                 |Scrum Master/fronEnd   |
|Luisa Coy                    |Frontend               |
|Sebastian Catellanos         |BackEnd                |
|Johan Alexis Rendón          |Scrum Master/Back End  |
|Juan Camilo Sanchez Fernandez|BackEnd                |
|Juan Manuel Rios Ricaurte    |frontEnd               |
|Julio Alexis Hoyos           |frontEnd               |

# Licencias del proyecto

### Licencia principal
  - El proyecto se distribuye bajo licencia MIT, que permite:
  - Uso libre del software para cualquier propósito.
  - Modificación y redistribución del código.
  - Inclusión en proyectos comerciales o privados.
  - Obligación de mantener el aviso de copyright y la licencia.

### Licencias de dependencias
- **React** – MIT License  
- **Tailwind CSS** – MIT License  
- **Laravel** – MIT License  
- **MySQL** – GPL (General Public License)  
- **OAuth2 / JWT** – Apache 2.0 License  
- **Docker** – Apache 2.0 License  
- **GitHub Actions** – MIT License  


### Consideraciones normativas
- Cumplimiento con la Ley 594 de 2000 (Ley General de Archivos en Colombia).  
- Referencia a estándares internacionales como ISO 15489 (gestión documental) y ISO 14721 OAIS (preservación digital).  
- Las licencias de software se alinean con la normativa de preservación y acceso documental.


# Referencias y proyectos relacionados

### Referencias normativas y técnicas

- **ISO 15489** – Gestión de documentos.  
- **ISO 14721 (OAIS)** – Modelo de referencia para preservación digital.  
- **Ley 594 de 2000 (Colombia)** – Ley General de Archivos.  
- **Directrices del Archivo General de la Nación** sobre Tablas de Retención Documental (TRD).  
- Documentación oficial de:
  - React y Tailwind CSS   
  - Laravel (arquitectura modular y APIs REST)  
  - MySQL  (normalización y seguridad)  
  - OAuth2/JWT (autenticación)  
  - Servicios de notificaciones (correo electrónico, alertas)


### Proyectos relacionados

- **ORFEO** 
  Sistema de gestión documental de código abierto, utilizado en entidades públicas de Colombia.  
  Referencia clave por su cumplimiento con la Ley 594 de 2000 y las directrices del Archivo General de la Nación.  
  Funcionalidades: radicación de comunicaciones, gestión de expedientes, TRD, trazabilidad documental.
- **Sistemas de PQRS institucionales**  
  Ejemplos de plataformas de atención ciudadana en entidades públicas.  

- **Gestión documental en universidades y centros de formación**  
  Casos de uso de TRD y preservación digital aplicados en entornos académicos.  

- **Repositorios institucionales**  
  Implementaciones de almacenamiento en NAS o nube para documentos oficiales.  
  

---

### Observación
Esta sección permite contextualizar el proyecto dentro de estándares internacionales, normativas nacionales y experiencias previas, fortaleciendo la documentación y la trazabilidad del sistema.

## Glosario de términos

### Arquitectura y componentes
- **Frontend**: Parte visible del sistema, desarrollada en React y Tailwind CSS, donde interactúa el usuario.  
- **Backend**: Lógica del sistema implementada en Laravel, que gestiona procesos, reglas de negocio y conexión con la base de datos.  
- **Base de Datos**: Almacén estructurado de información, con tablas de usuarios, roles, documentos, metadatos, PQRS, actas y auditorías.  
- **Repositorio de Archivos**: Espacio de almacenamiento para documentos originales, convertidos a PDF/A y adjuntos de PQRS.  
- **Servicios Externos**: Sistemas externos de autenticación y notificaciones (correo electrónico, alertas).


### Funcionalidades clave
- **PQRS**: Peticiones, Quejas, Reclamos y Sugerencias gestionadas dentro del sistema.  
- **TRD (Tabla de Retención Documental)**: Instrumento archivístico que define tiempos de conservación y disposición final de documentos.  
- **Ingesta**: Proceso de carga masiva de documentos al sistema, con validación de duplicados y extracción de metadatos.  
- **Conversión PDF/A**: Transformación de documentos a un formato estándar para preservación digital.  
- **Buscador universal**: Herramienta que permite localizar documentos y metadatos en todo el sistema.  


### Roles de usuario
- **Aprendiz**: Usuario que consulta documentos y presenta PQRS.  
- **Instructor**: Usuario que gestiona fichas y dependencias asociadas.  
- **Dependencia**: Área administrativa responsable de documentos y procesos específicos.  
- **SuperAdministrador**: Usuario con control total sobre la configuración, seguridad y auditoría del sistema.


### Herramientas de desarrollo
- **Visual Studio Code**: Editor de código utilizado para el desarrollo.  
- **GitHub**: Plataforma de control de versiones y colaboración.  

