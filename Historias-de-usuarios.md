
# HU001  Registro, Autenticación y Recuperación de Contraseña

| HU001 | Registro, Autenticación y Recuperación de Contraseña | Responsable |
|-------|------------------|-------------|
| Elemento | Descripción | Lydia Sierra |
| Usuario | Como usuario quiero registrarme, iniciar sesión y recuperar mi contraseña para acceder al sistema de forma segura. | |
| Criterios de Aceptación | - Registro con validación de datos y roles<br> - Inicio de sesión con redirección según rol<br> - Recuperación de contraseña vía correo<br> - Mensajes de error claros y sesión persistente | |
| Prototipo |-Encabezado:Pantalla de inicio de sesión con campos de usuario, contraseña e imagen institucional.<br>-Descripción general: Acceso seguro al sistema mediante validación de credenciales y recuperación por correo.<br>-Servicios y funcionalidades: Registro, inicio de sesión, recuperación de contraseña, redirección por rol.<br>-Información visual: Formulario con íconos, mensajes de validación y diseño responsive.<br>-Calificaciones y opiniones: No aplica.<br>-Información de contacto: Soporte técnico vía correo institucional.<br>-Botón de acción:Iniciar sesión y ¿Olvidaste tu contraseña?. |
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
| Prototipo | -Encabezado: Panel de administración con tabla de usuarios y menú de acciones.<br>-Descripción general: Control de acceso mediante creación, edición y asignación de roles.<br>-Servicios y funcionalidades: CRUD de usuarios, filtros, historial de cambios, buscador universal.<br>-Información visual: Tabla editable, formulario lateral, íconos de rol y filtros dinámicos.<br>-Calificaciones y opiniones: No aplica.<br>-Información de contacto: Administrador del sistema.<br>-Botón de acción: Crear usuario y Asignar rol.| 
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
| Prototipo |-Encabezado: Vista de fichas con código, nombre y estado.<br>-Descripción general: Organización de grupos de formación y asignación de instructores.<br>-Servicios y funcionalidades: CRUD de fichas, asignación de instructores, visualización de aprendices.<br>-Información visual: Tabla con filtros, formulario emergente, selector de instructores.<br>-Calificaciones y opiniones: No aplica.<br>-Información de contacto: Coordinador académico.<br>-Botón de acción: Crear ficha y Asignar instructor. |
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
| Prototipo | -Encabezado: Panel de dependencias con nombre, responsable e ícono de estado.<br>-Descripción general: Estructura organizacional editable.<br>-Servicios y funcionalidades: CRUD de dependencias, asignación de aprendiz responsable.<br>-Información visual: Tabla con filtros, formulario de edición, validaciones de estado.<br>-Calificaciones y opiniones: No aplica.<br>-Información de contacto: Administrador o instructor.<br>-Botón de acción: Crear dependencia.<br> Interfaz de configuración de series con árbol jerárquico|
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
| Prototipo | -Encabezado: Explorador documental con árbol de carpetas y series.<br>-Descripción general: Organización jerárquica de documentos conforme a normativa.<br>-Servicios y funcionalidades: CRUD de carpetas, series y subseries, validación de jerarquía.<br>-Información visual: Árbol interactivo, drag & drop, panel de configuración.<br>-Calificaciones y opiniones: No aplica.<br>-Información de contacto: Responsable documental.<br>-Botón de acción: Crear serie documenta. |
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
| Prototipo |-Encabezado: Interfaz de carga con barra de progreso y campos de metadatos.<br>-Descripción general: Subida y clasificación de documentos con trazabilidad.<br>-Servicios y funcionalidades: Validación de duplicados, conversión a PDF/A, organización en TRD.<br>-Información visual: Drag & drop, formulario de metadatos, vista previa.<br>-Calificaciones y opiniones: No aplica.<br>-Información de contacto: Dependencia responsable.<br>-Botón de acción: Subir documento. |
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
| Prototipo | -Encabezado: Panel de plazos con códigos de color y formulario de acta.<br>-Descripción general: Control de tiempos de respuesta y generación de actas normativas.<br>-Servicios y funcionalidades: Establecer/modificar plazos, generar actas PDF, exportar TRD.<br>-Información visual: Dropdown de plazos, formulario HTML, visor de actas.<br>-Calificaciones y opiniones: No aplica.<br>-Información de contacto: Instructor o dependencia.<br>-Botón de acción: Generar acta.|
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
| Prototipo |-Encabezado: Bandeja de entrada de PQRS con tarjetas informativas.<br>-Descripción general: Recepción, clasificación y respuesta a solicitudes ciudadanas.<br>-Servicios y funcionalidades: CRUD de PQRS, filtros, asignación, contestación por correo.<br>-Información visual: Tarjetas, vista detallada, adjuntos, campo de respuesta.<br>-Calificaciones y opiniones: No aplica.<br>-Información de contacto: Ventanilla única o dependencia.<br>-Botón de acción: Responder PQRS. |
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
| Prototipo |-Encabezado: Buscador universal con visor PDF y gestor de descargas.<br>-Descripción general: Acceso rápido a documentos mediante búsqueda y filtros.<br>-Servicios y funcionalidades: Descarga individual, múltiple y masiva, filtros avanzados.<br>-Información visual: Visor PDF, menú contextual.<br>-Calificaciones y opiniones: No aplica.<br>-Información de contacto: Soporte documental.<br>-Botón de acción: Descargar documentos. |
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
| Prototipo | -Encabezado: Vista de papelera con tabla, filtros, y opciones de restauración.<br>-Descripción general: Gestión de documentos eliminados con trazabilidad.<br>-Información visual: Tabla con filtros, menú contextual, modal de confirmación..<br>-Botón de acción: Restaurar documento. |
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
| Prototipo |-Encabezado: Panel de automatismos Icono de campana con reglas y disparadores.<br>-Descripción general: Automatización de tareas y envío de notificaciones.<br>-Servicios y funcionalidades: Configuración de reglas, envío automático de correos, alertas.<br>-Información visual: Tabla de reglas, formulario de configuración, historial de notificaciones.<br>-Calificaciones y opiniones: No aplica.<br>-Información de contacto: Administrador.<br>-Botón de acción: Crear automatismo.|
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
| Prototipo |- Plantilla de acta en PDF con encabezado institucional, tabla de documentos, radicado y firma digital|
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
| Prototipo |- Menú contextual con opciones de descarga, selector múltiple y barra de progreso para generación de ZIP|
| Notas Técnicas |- Descarga individual mediante menú contextual o botón directo<br> - Generación de ZIP<br> - Notificación al completar descarga | |
| Criterio | Revisión | |
| Independiente | Funciona sin depender de otros módulos | |
| Negociable |formatos de descarga según normativa | |
| Valiosa | Garantiza evidencia legal y cumplimiento normativo | |
| Estimable | Medible en esfuerzo de desarrollo y pruebas | |
| Pequeña | Implementable en un sprint | |
| Comprobable | Validable descargando ZIP| |

---

