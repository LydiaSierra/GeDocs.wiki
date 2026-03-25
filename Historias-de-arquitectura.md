# Backlog de arquitectura.

### Base de Datos (MySQL)
- [x] Definir modelo entidad-relación completo. 
    
![base de datos](https://github.com/user-attachments/assets/31dffca7-c6cb-4f75-aa6c-5dafd6695d5d)

### Servicios Externos

- [x] Integrar servicio de notificaciones externas (correo).   

<img width="308" height="636" alt="Captura de pantalla 2026-03-25 132856" src="https://github.com/user-attachments/assets/e6491f0b-8ddc-47c9-8e77-a6c17c6094eb" />

### Documentación

- [X] Crear diagramas de componentes.

 <img width="741" height="281" alt="Diagrama de componentes drawio" src="https://github.com/user-attachments/assets/9badb810-a7a7-4296-ba4d-bcf3dd960d62" /> 

- [X] Redactar glosario de términos técnicos.  

<img width="611" height="595" alt="Captura de pantalla 2026-03-25 132118" src="https://github.com/user-attachments/assets/29e0f939-c2be-4eda-a1c4-1cc2128e3464" />


# Historias implementadas.

### Autenticación y seguridad
- **HU001**: Registro, autenticación y recuperación de contraseña  
  Estado: Implementada 

### Gestión de usuarios y organización
- **HU002**: Gestión de usuarios y roles  
  Estado: Implementada 
- **HU003**: Gestión de fichas e instructores  
  Estado: Implementada 
- **HU004**: Gestión de dependencias  
  Estado: Implementada 

### Documentos y estructura
- **HU005**: Estructura jerárquica de carpetas y series  
  Estado: Implementada 
- **HU006**: Carga y clasificación de documentos  
  Estado: Implementada 

### Normativa y trazabilidad
- **HU007**: Gestión de plazos y generación de actas  
  Estado: Implementada 
- **HU008**: Gestión de PQRS  
  Estado: Implementada 

### Acceso y control documental
- **HU009**: Búsqueda y descarga de documentos  
  Estado: Implementada 
- **HU010**: Eliminación y restauración de documentos  
  Estado: Implementada 

### Automatización y comunicaciones
- **HU011**: Notificaciones y automatismos  
  Estado: Implementada 
- **HU012**: Gestión de comunicaciones archivadas  
  Estado: Implementada 


# Impacto de la seguridad/rendimiento/disponibilidad.


| Historia | Módulo / Funcionalidad                  | Impacto en Seguridad  | Impacto en Rendimiento  | Impacto en Disponibilidad |
|----------|-----------------------------------------|-------------------------|---------------------------|------------------------------|
| HU001    | Registro, Autenticación y Recuperación  | Control de acceso, validación de credenciales, recuperación segura | Sesiones persistentes optimizadas | Alta disponibilidad del login y recuperación |
| HU002    | Gestión de Usuarios y Roles             | Roles y permisos, trazabilidad de cambios | CRUD eficiente con filtros | Dashboard accesible siempre |
| HU003    | Gestión de Fichas e Instructores        | Validación de roles en asignación | CRUD con soft-delete optimizado | Gestión continua de fichas |
| HU004    | Gestión de Dependencias                 | Permisos según rol, validación de eliminación | CRUD rápido con filtros | Estructura organizacional disponible |
| HU005    | Estructura Jerárquica de Carpetas/Series| Validación normativa y jerarquía | Árbol de carpetas eficiente | Organización documental estable |
| HU006    | Carga y Clasificación de Documentos     | Validación de duplicados con hash, metadatos seguros | Conversión PDF/A automatizada | Repositorio accesible y confiable |
| HU007    | Gestión de Plazos y Actas               | Validación obligatoria de plazos | Generación de actas rápida | Cumplimiento normativo garantizado |
| HU008    | Gestión de PQRS                         | Control de roles y estados | Inbox optimizado, filtros avanzados | PQRS disponible en tiempo real |
| HU009    | Búsqueda y Descarga de Documentos       | Control de acceso a descargas | Índices en BD para búsquedas rápidas | Descarga masiva estable |
| HU010    | Eliminación y Restauración de Documentos| Auditoría de acciones, trazabilidad | Papelera eficiente con filtros | Restauración y eliminación disponibles |
| HU011    | Notificaciones y Automatismos           | Seguridad en envío de alertas | Motor de notificaciones eficiente | Alertas disponibles en todo momento |
| HU012    | Comunicaciones Archivadas               | Validación de plazos, auditoría | Archivar/desarchivar optimizado | Bandeja de archivados siempre accesible |
