# Casos de uso principales 

Los siguientes casos de uso representan las interacciones más relevantes entre los actores del sistema y sus funcionalidades, alineados con las historias de usuario HU001–HU012:

### Usuario general (Aprendiz, Instructor, Dependencia)
- **Autenticarse en el sistema** (HU001)  
- **Recuperar contraseña** (HU001)  
- **Subir y clasificar documentos** (HU006)  
- **Buscar y descargar documentos** (HU009)  
- **Visualizar PQRS asignadas** (HU008)  
- **Archivar y desarchivar comunicaciones** (HU012)  

### Administrador
- **Gestionar usuarios y roles** (HU002)  
- **Crear fichas e instructores** (HU003)  
- **Configurar dependencias** (HU004)  
- **Definir estructura documental (TRD)** (HU005)  
- **Establecer plazos y generar actas** (HU007)  
- **Eliminar y restaurar documentos** (HU010)  
- **Configurar notificaciones y automatismos** (HU011)  

### Ventanilla Única
- **Recibir y clasificar PQRS** (HU008)  
- **Asignar PQRS a dependencias** (HU008)  
- **Devolver PQRS mal asignadas** (HU008)  

### Invitado
- **Radicar PQRS** (HU008)  
- **Consultar estado de PQRS** (HU008)  


# Flujos del sistema

Los flujos describen paso a paso cómo interactúan los actores con el sistema en los procesos clave:

### Autenticación (HU001)
1. Usuario ingresa credenciales en la pantalla de login.  
2. El sistema valida datos y rol.  
3. Redirección automática al dashboard correspondiente (Aprendiz, Instructor, Admin, Ventanilla Única).  
4. En caso de error: mensaje de validación o recuperación de contraseña vía correo.  

### Gestión de Usuarios y Roles (HU002)
1. Administrador accede al módulo de usuarios.  
2. CRUD de usuarios (crear, editar, eliminar).  
3. Asignación de roles y permisos.  
4. Registro en auditoría de cambios.  

### Carga y Clasificación de Documentos (HU006)
1. Usuario selecciona archivo.  
2. Validación de duplicados mediante hash.  
3. Conversión automática a PDF/A.  
4. Registro de metadatos (usuario, fecha, dependencia, serie/subserie).  
5. Organización en TRD y disponibilidad para búsqueda.  

### Gestión de PQRS (HU008)
1. Invitado o dependencia radica PQRS.  
2. Ventanilla Única recibe y clasifica.  
3. Asignación a dependencia correspondiente.  
4. Dependencia responde y genera acta si aplica.  
5. Estado de PQRS actualizado (No leído, Leído, Archivado).  

### Búsqueda y Descarga (HU009)
1. Usuario ingresa criterios en la barra de búsqueda.  
2. El sistema aplica filtros (estado, dependencia, fecha, carpeta).  
3. Visualización en visor PDF con metadatos.  
4. Descarga individual, múltiple o masiva (ZIP).  

### Eliminación y Restauración (HU010)
1. Documento enviado a papelera con acta de eliminación.  
2. Restauración con metadatos originales.  
3. Eliminación definitiva.  
4. Auditoría registra todas las acciones.  

### Notificaciones y Automatismos (HU011)
1. Evento disparador (ej. nueva PQRS, vencimiento de plazo).  
2. Motor de notificaciones genera alerta.  
3. Envío vía correo o panel interno.  
4. Registro en auditoría.  

### Comunicaciones Archivadas (HU012)
1. Dependencia/instructor selecciona comunicación.  
2. Validación de plazo obligatorio.  
3. Archivar con confirmación.  
4. Visualización en bandeja de archivadas.  


# Demostraciones Captura de pantalla
<img width="1067" height="549" alt="Captura de pantalla 2026-03-21 031706" src="https://github.com/user-attachments/assets/5d50689c-6073-4cb6-9fe8-c93cb596c02a" />
