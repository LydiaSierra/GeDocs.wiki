
# HU001  Registro, Autenticación y Recuperación de Contraseña

| HU001 | Registro, Autenticación y Recuperación de Contraseña | Responsable |
|-------|------------------|-------------|
| Elemento | Descripción | Lydia Sierra |
| Usuario | Como usuario quiero registrarme, iniciar sesión y recuperar mi contraseña para acceder al sistema de forma segura. | |
| Criterios de Aceptación | - Registro con validación de datos y roles<br> - Inicio de sesión con redirección según rol<br> - Recuperación de contraseña vía correo<br> - Mensajes de error claros y sesión persistente | |
| Prototipo | <img width="1914" height="503" alt="Captura de pantalla 2026-03-26 163537" src="https://github.com/user-attachments/assets/fd1f679e-5827-4cae-8d22-cd4a37a801cb" /> |
| Notas Técnicas | - Campos obligatorios: tipo de documento, número, nombre, email, rol, dependencia, contraseña<br> - Validación de campos vacíos, correos repetidos y contraseñas inseguras<br> - Redirección automática según rol (Aprendiz, Instructor, Admin, Ventanilla Única)<br> - Recuperación de contraseña con token enviado por correo<br> - Integración con Laravel Breeze para autenticación<br> - Interfaz responsive para dispositivos móviles | |
| Criterio | Revisión | |
| Independiente | Funciona sin depender de otros módulos | |
| Negociable | Se puede ajustar el diseño o flujo según las necesidades | |
| Valiosa | Permite acceso seguro y personalizado | |
| Estimable | Medible en esfuerzo de desarrollo y pruebas | |
| Pequeña | Implementable en un sprint | |
| Comprobable | Validable mediante pruebas de inicio de sesión y recuperación | |

---

# HU002  Gestión de Usuarios y Roles

| HU002 | Gestión de Usuarios y Roles | Responsable |
|-------|-------------------------------|-------------|
| Elemento | Descripción | Julio Alexis Hoyos |
| Usuario | Como administrador quiero crear, editar, eliminar y asignar roles a los usuarios para controlar el acceso y responsabilidades en el sistema. | |
| Criterios de Aceptación | - CRUD de usuarios con roles: Usuario, Instructor, Aprendiz, roles Especiales (Ventanilla Única, Tesorería, etc.), Administrador<br> - Asignación de permisos y validación de acceso<br> - Historial de cambios<br> - Filtros de búsqueda y barra de búsqueda universal<br> - Activación/desactivación de usuarios <br> - Exportación de listado en Excel  <br>- Eliminación de usuarios o fichas. | |
| Prototipo | <img width="1919" height="500" alt="Captura de pantalla 2026-03-26 233341" src="https://github.com/user-attachments/assets/ae96260c-04c0-4319-9578-5751b8d4bce2" /> | 
| Notas Técnicas | - Interfaz ubicada en el dashboard, visible solo para administradores<br> - Roles deben empezar a hacer efecto en el sistema<br> - API protegida para cambio de roles, accesible solo por administradores<br> - Search bar universal con queries y filtros aplicados a la sección de usuarios<br> - Visualización completa de datos del usuario y edición total de su perfil<br> - Validación de campos: tipo de documento, número, nombre, email, rol, dependencia, contraseña<br>  - preservar historial| |
| Criterio | Revisión | |
| Independiente | Funciona sin depender de otros módulos | |
| Negociable | Roles y permisos ajustables| |
| Valiosa | Control de acceso, seguridad y trazabilidad | |
| Estimable | Medible en esfuerzo de desarrollo, pruebas y validación de roles | |
| Pequeña | Implementable en un sprint | |
| Comprobable | Validable creando, editando, filtrando y eliminando usuarios con control de acceso | |

---

# HU003  Gestión de Fichas e Instructores

| HU003 | Gestión de Fichas e Instructores | Responsable |
|-------|----------------------------------|-------------|
| Elemento | Descripción | Sebastian Castellanos / Juan Manuel Velez |
| Usuario | Como administrador quiero crear, editar y eliminar fichas, y asignar instructores para organizar el sistema de formación por grupos. | |
| Criterios de Aceptación | - CRUD completo de fichas con validación<br> - Asignación de uno o más instructores por ficha<br> - Visualización de aprendices por ficha<br> - Eliminación solo si no hay datos asociados<br> - Filtros y buscador universal | |
| Prototipo | <img width="1917" height="450" alt="Captura de pantalla 2026-03-26 234627" src="https://github.com/user-attachments/assets/6454c5cf-5c99-47f7-b6b4-d321bcbe2c8e" /> |
| Notas Técnicas | - CRUD completo de fichas con validación de código únicos<br> - Asignación de instructores mediante API protegida<br> - Validación de roles: solo administradores pueden crear y asignar<br> - Visualización completa de datos por ficha (nombre, código, dependencia, aprendices)<br> - Search bar universal con filtros aplicados a la sección de fichas<br> - Instructores pueden aceptar aprendices en sus fichas | |
| Criterio | Revisión | |
| Independiente | Funciona sin depender de otros módulos | |
| Negociable | Campos de ficha ajustables | |
| Valiosa | Permite organizar el sistema de formación y asignar responsables por grupo | |
| Estimable | Medible en esfuerzo de desarrollo y pruebas | |
| Pequeña | Implementable en un sprint | |
| Comprobable | Validable creando, editando, asignando y eliminando fichas con instructores, documentos y filtros | |

---

# HU004  Gestión de Dependencias (Series y Subseries Documentales)

| HU004 | Gestión de Dependencias Series y Subseries Documentales| Responsable |
|-------|--------------------------------------|-------------|
| Elemento | Descripción | Julio Alexis Hoyos / Juan Manuel Velez |
| Usuario | Como administrador o instructor quiero crear, editar y eliminar dependencias (Series y Subseries Documentales) para clasificar documentos según normativa archivística. | |
| Criterios de Aceptación | - CRUD completo de dependencias y  subseries con jerarquía múltiple<br> - Validación de códigos únicos por serie<br> - Visualización jerárquica tipo árbol<br>  - Asignación de un aprendiz por dependencia<br> - Modificación del nombre de la dependencia<br> - Eliminación solo si la dependencia está vacía<br> - Validación de permisos según rol | |
| Prototipo | <img width="1205" height="300" alt="Captura de pantalla 2026-03-27 035806" src="https://github.com/user-attachments/assets/27620853-bcdc-420b-9244-6dfc16d96b6e" /> |
| Notas Técnicas | - Las dependencias pueden crearse y borrarse libremente según la estructura<br> - Se inicia con una estructura estándar editable<br> - CRUD accesible por instructores y administradores<br> - Validación para impedir eliminación si hay datos asociados<br> - Asignación de aprendiz como responsable | |
| Criterio | Revisión | |
| Independiente | Funciona sin depender de otros módulos | |
| Negociable | Campos y validaciones ajustables | |
| Valiosa | Permite adaptar la estructura organizacional y asignar responsables por área | |
| Estimable | Medible en esfuerzo de desarrollo y pruebas | |
| Pequeña | Implementable en un sprint | |
| Comprobable | Validable creando, modificando y eliminando dependencias (series y subseries) con validaciones | |

---

# HU005  Estructura Jerárquica de carpetas

| HU005 | Estructura Jerárquica de carpetas| Responsable |
|-------|-------------------------------|-------------|
| Elemento | Descripción | Julio Alexis Hoyos |
| Usuario | Como instructor o administrador quiero crear carpetas, secciones, series y subseries para organizar los documentos de forma jerárquica y conforme a la normativa aplicable. | |
| Criterios de Aceptación | - CRUD completo de carpetas, series y subseries<br> - Validación de jerarquía y restricciones de eliminación<br> - Estructura inicial editable por cada ficha<br> - Visualización clara de la jerarquía documental | |
| Prototipo | <img width="1917" height="500" alt="Captura de pantalla 2026-03-27 040429" src="https://github.com/user-attachments/assets/ca571696-27aa-49ff-afbd-2524c82a1a1f" /> |
| Notas Técnicas | - Las series documentales incluyen nombre, código, descripción y normativa aplicable<br> - Validación de códigos únicos por serie<br> - Las series pueden editarse o eliminarse <br> - Pantalla de configuración de series con formulario y listado editable<br> - La estructura funciona de forma independiente y puede ajustarse según normativa vigente<br> - Los documentos heredan automáticamente la clasificación de su carpeta | |
| Criterio | Revisión | |
| Independiente | Funciona sin depender de otros módulos | |
| Negociable | Campos y validaciones ajustables según normativa vigente | |
| Valiosa | Permite organizar documentos de forma estructurada y conforme a la ley | |
| Estimable | Medible en esfuerzo de desarrollo y pruebas | |
| Pequeña | Implementable en un sprint con pruebas funcionales | |
| Comprobable | Validable creando, editando y eliminando carpetas, series y subseries | |

---

# HU006  Carga y Clasificación de Documentos

| HU006 | Carga y Clasificación de Documentos | Responsable |
|-------|----------------------------------------|-------------|
| Elemento | Descripción | Julio Alexis Hoyos / Luisa Coy |
| Usuario | Como aprendiz, instructor o dependencia quiero cargar documentos PDF con validación automática para garantizar trazabilidad y preservación digital. | |
| Criterios de Aceptación | - Subida de archivos en formatos PDF<br> - Validación de duplicados mediante hash<br> - Conversión automática a PDF/A<br> - Registro de metadatos completos (usuario, fecha, dependencia, serie/subserie)<br> - Organización en la TRD (Tabla de Retención Documental)<br> - Exportación de TRD en Excel<br>  - Validación de plazo de entrega | |
| Prototipo | <img width="809" height="158" alt="Captura de pantalla 2026-03-27 042737" src="https://github.com/user-attachments/assets/a955bae3-de34-4ca5-a0d1-e72e2108fa65" />|
| Notas Técnicas | - Subida de archivos mediante drag y drop o botón<br> - Validación de duplicados con hash<br> - Conversión automática a PDF/A para preservación<br> - Registro de metadatos: usuario, fecha, dependencia, serie/subserie<br> - Organización en TRD exportable en Excel<br> - Aprendiz puede subir archivos relacionados con PQRS y su dependencia<br> - Instructor y dependencia pueden gestionar archivos internos asociados<br> - Control de plazo. | |
| Criterio | Revisión | |
| Independiente | Funciona sin depender de otros módulos | |
| Negociable | Campos de metadatos ajustables según normativa | |
| Valiosa | Garantiza trazabilidad y preservación documental | |
| Estimable | Medible en esfuerzo de desarrollo y pruebas | |
| Pequeña | Implementable en un sprint | |
| Comprobable | Validable subiendo, clasificando y exportando documentos con metadatos completos | |

---

# HU007  Gestión de Plazos y Generación de Actas

| HU007 | Gestión de Plazos y Generación de Actas | Responsable |
|-------|------------------------|-------------|
| Elemento | Descripción | Juan Manuel Rios / Lydia Sierra |
| Usuario | Como administrador, instructor o dependencia quiero establecer plazos de respuesta y generar actas para garantizar el cumplimiento normativo y la trazabilidad de las PQRS. | |
| Criterios de Aceptación | - Establecer plazos de respuesta<br> - Modificar plazos según necesidad<br> - Visualización de plazos con códigos de color  (verde: vigente, amarillo: próximo, rojo: vencido)<br> - Generación de actas en formato PDF<br> - Exportación de TRD en Excel<br> - Validación de plazos antes de archivar PQRS <br> - Bloqueo automático al vencer plazo | |
| Prototipo | <img width="1206" height="843" alt="Captura de pantalla 2026-03-27 041502" src="https://github.com/user-attachments/assets/c2beaa20-f709-4921-bf45-35f13943258e" /> |
| Notas Técnicas |  - Códigos de color para estados de cumplimiento<br> - Plantillas rellenables para actas<br> - Conversión automática de actas a PDF<br> - Exportación de TRD en Excel<br> - administrador y instructor pueden establecer y modificar plazos de PQRS<br> - Validación obligatoria de plazo antes de archivar comunicaciones<br> - Generación de acta consolidada con todos los documentos entregados<br> - Sistema de notificaciones | |
| Criterio | Revisión | |
| Independiente | Funciona sin depender de otros módulos | |
| Negociable | Plazos y formatos de actas ajustables según normativa | |
| Valiosa | Garantiza cumplimiento normativo y trazabilidad documental | |
| Estimable | Medible en esfuerzo de desarrollo y pruebas | |
| Pequeña | Implementable en un sprint | |
| Comprobable | Validable estableciendo plazos, generando actas y exportando TRD | |

---

# HU008  Gestión de PQRS

| HU008 | Gestión de PQRS | Responsable |
|-------|-----------------------------------|-------------|
| Elemento | Descripción | Luisa Coy |
| Usuario | Como dependencia o ventanilla única quiero aceptar, rechazar, clasificar y filtrar PQRS para gestionar solicitudes conforme a normativa. | |
| Criterios de Aceptación | - Recepción de PQRS en la bandeja de entrada (Inbox)<br> - Estados de PQRS: No leído, Leído, Archivado<br> - CRUD de PQRS desde formulario (crear, actualizar estado, archivar)<br> - Contestación de PQRS vía correo electrónico con adjuntos<br> - Asignación de PQRS a dependencias desde ventanilla única<br> - Devolución de PQRS a ventanilla única en caso de asignación incorrecta<br> - Filtros por estado, dependencia y fecha<br> - Invitado puede crear PQRS y consultar estado<br> - Aprendiz puede visualizar PQRS de su dependencia y solicitar revisión<br> - Instructor puede modificar estado de PQRS y establecer plazos de respuesta | |
| Prototipo | <img width="1080" height="700" alt="Captura de pantalla 2026-03-27 042508" src="https://github.com/user-attachments/assets/56e40909-c85a-45dd-9a7b-19e222133d3f" /> |
| Notas Técnicas | - Conexión de la interfaz Inbox a la base de datos para recibir PQRS<br> - Responsive optimizado para dispositivos móviles<br> - CRUD de PQRS con formulario validado<br> - Contestación enviada como correo y registrada como hilo en la comunicación<br> - Dropdown para asignar dependencia con modal de confirmación<br> - Botón para devolver PQRS a ventanilla única con etiqueta de “asignación equivocada”<br> - Validación de roles: admin e instructores solo ven las fichas asignadas, ventanilla única ve todas<br> - Filtros universales aplicados a PQRS (estado, dependencia, fecha)<br> - Aprendiz puede subir archivos relacionados con PQRS<br> - Invitado limitado a creación y consulta de estado | |
| Criterio | Revisión | |
| Independiente | Funciona sin depender de otros módulos | |
| Negociable | Reglas de clasificación y asignación ajustables según normativa | |
| Valiosa | Gestión eficiente y normativa de solicitudes ciudadanas | |
| Estimable | Medible en esfuerzo de desarrollo y pruebas | |
| Pequeña | Implementable en un sprint | |
| Comprobable | Validable creando, asignando, contestando, devolviendo y filtrando PQRS con control de estados | |

---

# HU009  Búsqueda y Descarga de Documentos

| HU09 | Búsqueda y Descarga de Documentos | Responsable |
|-------|-------------------------------|-------------|
| Elemento | Descripción | Julios Alexis Hoyos |
| Usuario | Como usuario o dependencia quiero buscar documentos con múltiples filtros para localizar información  y descargar documentos para acceder rápidamente a la información. | |
| Criterios de Aceptación | - Búsqueda simple y avanzada<br> - Filtros personalizados aplicados a carpetas, actas y documentos<br> - Descarga individual de archivos<br> - Descarga múltiple mediante selección ctrl+click<br> - Descarga masiva de carpetas enteras en formato ZIP<br> - Visualización en visor PDF con metadatos | |
| Prototipo |<img width="782" height="577" alt="Captura de pantalla 2026-03-27 043021" src="https://github.com/user-attachments/assets/eb13276c-facf-4707-82eb-86bd6bf40f8c" /> |
| Notas Técnicas | - Search bar universal con queries y filtros aplicados a carpetas, actas y documentos<br> - Descarga individual mediante menú contextual o selección directa<br> - Descarga múltiple  ctrl+click<br> - Descarga masiva de carpetas en formato ZIP<br> - Visualización de documentos en visor PDF con metadatos asociados (usuario, fecha, dependencia, serie/subserie)<br> - Todos los roles pueden acceder a la búsqueda y descarga de documentos | |
| Criterio | Revisión | |
| Independiente | Funciona sin depender de otros módulos | |
| Negociable | Filtros y formatos de descarga ajustables según normativa o necesidades del usuario | |
| Valiosa | Acceso rápido y eficiente a la información documental | |
| Estimable | Medible en esfuerzo de desarrollo y pruebas | |
| Pequeña | Implementable en un sprint | |
| Comprobable | Validable buscando, filtrando, visualizando y descargando documentos en diferentes modalidades | |

---

# HU010  Eliminación y Restauración de Documentos

| HU010 | Eliminación y Restauración de Documentos | Responsable |
|-------|------------------------|-------------|
| Elemento | Descripción | Julios Alexis Hoyos |
| Usuario | Como administrador y instructor quiero eliminar y restaurar documentos para mantener el orden documental sin pérdida de trazabilidad. | |
| Criterios de Aceptación | - Envío de documentos a papelera con acta de eliminación<br> - Restauración con metadatos originales y acta<br> - Visualización de papelera con filtros<br> - Desarchivar comunicaciones y devolverlas a la inbox en caso de error | |
| Prototipo | <img width="1488" height="240" alt="Captura de pantalla 2026-03-27 043332" src="https://github.com/user-attachments/assets/5bdc394b-4f3d-488f-9667-b2887943a97c" /> |
| Notas Técnicas | - Botón en menú de opciones para “Devolver a ventanilla única” con modal de confirmación<br> - Botón en menú de opciones de comunicaciones archivadas para “Desarchivar”  | |
| Criterio | Revisión | |
| Independiente | Funciona sin depender de otros módulos | |
| Negociable | Reglas de eliminación y restauración ajustables según normativa | |
| Valiosa | Mantiene trazabilidad completa en procesos de depuración documental, flujo de comunicaciones y  previene pérdida accidental | |
| Estimable | Medible en esfuerzo de desarrollo y pruebas | |
| Pequeña | Implementable en un sprint | |
| Comprobable | Validable eliminando, restaurando, devolviendo y desarchivando documentos y comunicaciones | |

---

# HU011  Notificaciones y Automatismos

| HU011 | Notificaciones y Automatismos | Responsable |
|-------|------------------------|-------------|
| Elemento | Descripción | Julios Alexis Hoyos / Juan Manuel Rios / Johan Alexis Rendon |
| Usuario | Como administrador quiero crear, editar y eliminar fichas, asignar instructores para organizar el sistema de formación por grupos y recibir notificaciones de eventos importantes para estar informado de plazos y acciones. | |
| Criterios de Aceptación | - CRUD completo de fichas con validación<br> - Asignación de instructores a las fichas<br> - Visualización de aprendices por ficha<br> - Eliminación solo si no hay datos asociados<br> - Filtros y buscador universal <br> Notificaciones de plazos próximos a vencer <br>- Notificación de carga exitosa de documentos <br>- Notificación de generación de actas <br>- Notificación de asignación de permisos o roles| |
| Prototipo | <img width="1488" height="271" alt="Captura de pantalla 2026-03-27 043332" src="https://github.com/user-attachments/assets/3e636b8c-c159-4f5b-ae64-2ae5a7d13f99" /> |
| Notas Técnicas | - CRUD con soft-delete para fichas<br> - Centro de notificaciones con historial completo<br> - Asignación de instructores mediante API protegida<br>- Configuración por usuario: activar/desactivar email, frecuencia<br>  - Validación de roles: solo administradores pueden crear y asignar<br> - Visualización completa de datos por ficha (nombre, código, dependencia, aprendices)<br> - Search bar universal con filtros aplicados a la sección de fichas<br> - Instructores aceptados por el administrador pueden gestionar aprendices en sus fichas | |
| Criterio | Revisión | |
| Independiente | Funciona sin depender de otros módulos | |
| Negociable | Tipos y frecuencia de notificaciones ajustables| |
| Valiosa | Mantiene usuarios informados de eventos importantes | |
| Estimable | Medible en esfuerzo de desarrollo y pruebas | |
| Pequeña | Implementable en un sprint | |
| Comprobable | Validable recibiendo notificaciones de diferentes eventos | |

---

# HU012  Generación Automática de Actas y Radicados

| HU012 | Generación Automática de Actas y Radicados | Responsable |
|-------|------------------------|-------------|
| Elemento | Descripción | Luisa Coy / Juan Manuel Rios / Lydia Sierra |
| Usuario | Como Sistema quiero generar automáticamente actas con radicados únicos para mantener evidencia legal de eventos importantes. | |
| Criterios de Aceptación | - Generación de acta al vencer plazo con listado consolidado de documentos <br> - Generación de acta al eliminar documento<br> - Asignación de radicado único correlativo<br> - Inclusión de metadatos: fecha/hora, ID documento, nombre, número de páginas, código de ley<br> - Conversión automática de acta a PDF<br> - Almacenamiento permanente de actas<br> - Envío automático por email a responsables | |
| Prototipo | <img width="308" height="636" alt="Captura de pantalla 2026-03-25 132856" src="https://github.com/user-attachments/assets/3ceeeb29-6936-47a5-97d0-59b26e84ca42" /> | 
| Notas Técnicas |- Plantillas HTML editables para actas<br> - Numeración correlativa con bloqueo de transacción en base de datos<br> - Almacenamiento en repositorio específico de actas separado <br> - Conversión a PDF con librería específica <br> - Envío de email con adjunto  <br> - Actas inmutables una vez generadas  | |
| Criterio | Revisión | |
| Independiente | Funciona automáticamente sin intervención manual | |
| Negociable |Formato y contenido de actas ajustables según normativa | |
| Valiosa | Garantiza evidencia legal y cumplimiento normativo | |
| Estimable | Medible en esfuerzo de desarrollo y pruebas | |
| Pequeña | Implementable en un sprint | |
| Comprobable | Validable verificando generación automática de actas al eliminar y vencer plazos | |

---

# HU013  Descarga de Documentos

| HU013 | Descarga de Documentos | Responsable |
|-------|------------------------|-------------|
| Elemento | Descripción | Julio Alexis Hoyos |
| Usuario | Como Usuario con permisos quiero descargar documentos individual o masivamente para acceder a archivos offline. | |
| Criterios de Aceptación | - Descarga individual en formato PDF/A <br> - Selección múltiple con checkbox o Ctrl+Click <br> - Descarga de carpetas completas en ZIP <br> - Mantenimiento de estructura de carpetas en ZIP  | |
| Prototipo | <img width="1496" height="573" alt="Captura de pantalla 2026-03-27 045200" src="https://github.com/user-attachments/assets/5b1dbead-de31-42a8-b85e-20cc12235312" /> |
| Notas Técnicas |- Descarga individual mediante menú contextual o botón directo<br> - Generación de ZIP<br> - Notificación al completar descarga | |
| Criterio | Revisión | |
| Independiente | Funciona sin depender de otros módulos | |
| Negociable |formatos de descarga según normativa | |
| Valiosa | Garantiza evidencia legal y cumplimiento normativo | |
| Estimable | Medible en esfuerzo de desarrollo y pruebas | |
| Pequeña | Implementable en un sprint | |
| Comprobable | Validable descargando ZIP| |

---

