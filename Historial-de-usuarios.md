
# HU001  Registro, Autenticación y Recuperación de Contraseña

| HU001 | Registro, Autenticación y Recuperación de Contraseña | Responsable |
|-------|------------------|-------------|
| Elemento | Descripción |  |
| Usuario                   | Como usuario quiero registrarme, iniciar sesión y recuperar mi contraseña para acceder al sistema de forma segura. |
| Criterios de Aceptación   | - Registro con validación de datos y roles<br>- Inicio de sesión con redirección según rol<br>- Recuperación de contraseña vía correo<br>- Mensajes de error claros y sesión persistente |
| Prototipo                 | Pantalla de inicio de sesión con campos de usuario, contraseña, recuperación y mensajes de validación |
| Notas Técnicas            | - Integración con Laravel Breeze<br>- Interfaz responsive para dispositivos móviles<br>- Validaciones de campos vacíos, correos repetidos y contraseñas inseguras<br>- Pruebas de recuperación de contraseña y manejo de errores |
| Criterio                  | Revisión |
| Independiente             | Funciona sin depender de otros módulos |
| Negociable                | Se puede ajustar el diseño o flujo según las necesidades |
| Valiosa                   | Permite acceso seguro y personalizado |
| Estimable                 | Medible en esfuerzo de desarrollo y pruebas |
| Pequeña                   | Implementable en un sprint |
| Comprobable               | Validable mediante pruebas de inicio de sesión y recuperación |
---
# HU002  Gestión de Usuarios y Roles

| HU002 | Gestión de Usuarios y Roles | Responsable |
|-------|-------------------------------|-------------|
| Elemento | Descripción |  |
| Usuario                   | Como administrador quiero crear, editar, eliminar y asignar roles a los usuarios para controlar el acceso y responsabilidades en el sistema. |
| Criterios de Aceptación   | - CRUD de usuarios con roles: Usuario, Instructor, Dependencia<br>- Asignación de permisos y validación de acceso<br>- Historial de cambios<br>- Filtros de búsqueda y barra de búsqueda universal<br>- Eliminación de usuarios en casos de emergencia |
| Prototipo                 | Dashboard de administración de usuarios con tabla, formulario, filtros, buscador y menú contextual |
| Notas Técnicas            | - Interfaz ubicada en el dashboard, visible solo para administradores<br>- Roles deben empezar a hacer efecto en el sistema<br>- API protegida para cambio de roles, accesible solo por administradores<br>- Search bar universal con queries y filtros aplicados a la sección de usuarios<br>- Visualización completa de datos del usuario y edición total de su perfil |
| Criterio                  | Revisión |
| Independiente             | Funciona sin depender de otros módulos |
| Negociable                | Roles y permisos ajustables por empresa |
| Valiosa                   | Control de acceso, seguridad y trazabilidad |
| Estimable                 | Medible en esfuerzo de desarrollo, pruebas y validación de roles |
| Pequeña                   | Implementable en un sprint |
| Comprobable               | Validable creando, editando, filtrando y eliminando usuarios con control de acceso |
---

# HU003  Gestión de Fichas e Instructores

| HU003 | Gestión de Fichas e Instructores | Responsable |
|-------|-------------------------------|-------------|
| Usuario                   | Como administrador quiero crear fichas y asignarlas a instructores para organizar grupos de trabajo y flujos documentales. |
| Criterios de Aceptación   | - CRUD completo de fichas (crear, mostrar, actualizar, eliminar con soft-delete)<br>- Asignación de uno o más instructores por ficha<br>- Visualización completa de datos de cada ficha<br>- Restauración de fichas eliminadas<br>- Validación de roles y permisos en cada acción |
| Prototipo                 | Dashboard de administración de fichas con tabla, formulario, filtros y selector de instructores |
| Notas Técnicas            | - Interfaz ubicada en el dashboard, visible solo para administradores<br>- Instructores de una misma ficha comparten visibilidad de archivos y PQRS<br>- API protegida para asignación de instructores, accesible solo por el admin y el instructor de esa ficha<br>- Sección de solicitudes para fichas en el dashboard, con selector para que el admin vea todas y el instructor solo las propias |
| Criterio                  | Revisión |
| Independiente             | Funciona sin depender de otros módulos |
| Negociable                | Estructura editable por ficha y reglas de asignación ajustables |
| Valiosa                   | Organización de trabajo por grupos y trazabilidad de asignaciones |
| Estimable                 | Medible en esfuerzo de desarrollo, pruebas y validación de roles |
| Pequeña                   | Implementable en un sprint |
| Comprobable               | Validable creando, asignando, restaurando y gestionando fichas con control de acceso |

---

# HU004  Gestión de Dependencias

| HU004 | Gestión de Dependencias| Responsable |
|-------|--------------------------------------|-------------|
| Elemento | Descripción |  |
| Usuario                   | Como administrador o instructor quiero crear, editar y eliminar dependencias para adaptar la estructura organizacional a cada empresa. |
| Criterios de Aceptación   | - CRUD completo de dependencias<br>- Asignación de un aprendiz por dependencia<br>- Modificación de nombre de la dependencia<br>- Eliminación solo si la dependencia está vacía<br>- Validación de permisos según rol |
| Prototipo                 | Interfaz de administración de dependencias con tabla, formulario, filtros y validaciones de estado |
| Notas Técnicas            | - Las dependencias pueden crearse y borrarse libremente según la estructura de cada empresa<br>- Se inicia con una estructura estándar editable<br>- CRUD accesible por instructores y administradores<br>- Validación para impedir eliminación si hay datos asociados<br>- Asignación de aprendiz como responsable inicial |
| Criterio                  | Revisión |
| Independiente             | Funciona sin depender de otros módulos |
| Negociable                | Reglas de edición y eliminación ajustables por empresa |
| Valiosa                   | Permite adaptar la estructura organizacional y asignar responsables por área |
| Estimable                 | Medible en esfuerzo de desarrollo y pruebas |
| Pequeña                   | Implementable en un sprint |
| Comprobable               | Validable creando, modificando y eliminando dependencias según condiciones |

---

# HU005  Estructura Jerárquica de carpetas y Series

| HU005 | CEstructura Jerárquica de carpetas y Series | Responsable |
|-------|-------------------------------|-------------|
| Elemento | Descripción |  |
| Usuario                   | Como instructor o administrador quiero crear carpetas, secciones, series y subseries para organizar los documentos de forma jerárquica y conforme a la normativa aplicable. |
| Criterios de Aceptación   | - CRUD completo de carpetas, series y subseries<br>- Validación de jerarquía y restricciones de eliminación<br>- Estructura inicial editable por cada ficha<br>- Visualización clara de la jerarquía documental |
| Prototipo                 | Interfaz tipo explorador de archivos con drag & drop, árbol de carpetas y panel de configuración de series documentales |
| Notas Técnicas            | - Las series documentales incluyen nombre, código, descripción y normativa aplicable<br>- Validación de códigos únicos por serie<br>- Las series pueden editarse o eliminarse si no tienen documentos asociados<br>- Pantalla de configuración de series con formulario y listado editable<br>- La estructura funciona de forma independiente y puede ajustarse según normativa vigente |
| Criterio                  | Revisión |
| Independiente             | Funciona sin depender de otros módulos |
| Negociable                | Campos y validaciones ajustables según normativa vigente |
| Valiosa                   | Permite organizar documentos de forma estructurada y conforme a la ley |
| Estimable                 | Medible en esfuerzo de desarrollo y pruebas |
| Pequeña                   | Implementable en un sprint con pruebas funcionales |
| Comprobable               | Validable creando, editando y eliminando carpetas, series y subseries |

---

# HU006  Carga y Clasificación de Documentos

| HU006 | Carga y Clasificación de Documentos | Responsable |
|-------|----------------------------------------|-------------|
| Elemento | Descripción |  |
| Usuario                   | Como usuario o dependencia quiero cargar documentos PDF y clasificarlos automáticamente para cumplir con la entrega documental. |
| Criterios de Aceptación   | - Solo permite PDF y XLS<br>- Clasificación automática por carpeta o serie documental<br>- Validación de duplicados mediante hash<br>- Conversión a PDF/A<br>- Captura de metadatos (fecha, usuario, páginas, tamaño, serie/subserie, código de ley)<br>- Subida de archivos mediante drag & drop o botón de carga |
| Prototipo                 | Interfaz de carga con validación, barra de progreso, metadatos y directorio seleccionable |
| Notas Técnicas            | - Hash SHA-256 para detección de duplicados<br>- Soporte para formatos PDF y XLS<br>- Subida de archivos tanto por arrastrar como por botón<br>- Directorio seleccionable para ubicar el archivo<br>- Generación automática de TRD en formato Excel, con periodos de tiempo seleccionables<br>- Plantilla TRD en HTML con tablas simples para exportación |
| Criterio                  | Revisión |
| Independiente             | Funciona sin depender de otros módulos |
| Negociable                | Validaciones y metadatos ajustables según normativa vigente |
| Valiosa                   | Garantiza entrega documental segura y trazable |
| Estimable                 | Medible en esfuerzo de desarrollo y pruebas |
| Pequeña                   | Implementable en un sprint |
| Comprobable               | Validable cargando, clasificando y exportando documentos con metadatos y TRD |

---

# HU007  Gestión de Plazos y Generación de Actas

| HU007 | Gestión de Plazos y Generación de Actas | Responsable |
|-------|------------------------|-------------|
| Elemento | Descripción |  |
| Usuario                   | Como dependencia o sistema quiero configurar plazos, generar actas y exportar TRD para garantizar cumplimiento normativo. |
| Criterios de Aceptación   | - Configuración de plazos de respuesta (10, 15 y 30 días hábiles)<br>- Códigos de color para plazos: verde >70%, amarillo >40%, rojo <40%<br>- Generación automática de actas en PDF con plantillas predefinidas<br>- Exportación de TRD en Excel<br>- Directorio configurable para almacenamiento de actas y TRD |
| Prototipo                 | Calendario de plazos con códigos de color, vista de actas con plantillas HTML rellenables y exportador de TRD |
| Notas Técnicas            | - Dropdown en sección de PQRS para asignar plazos de respuesta<br>- Plazos vinculados a cada PQRS con decremento automático de días<br>- Plantillas de actas en HTML plano (ejemplo: plantilla básica de Oriana)<br>- Campos rellenables en HTML para generar actas personalizadas<br>- Conversión de actas a PDF para impresión y archivo<br>- Exportación periódica de TRD en formato Excel con periodos seleccionables |
| Criterio                  | Revisión |
| Independiente             | Funciona sin depender de otros módulos |
| Negociable                | Campos de acta y plazos ajustables según normativa |
| Valiosa                   | Trazabilidad y cumplimiento legal en tiempos de respuesta y documentación |
| Estimable                 | Medible en esfuerzo de desarrollo y pruebas |
| Pequeña                   | Implementable en un sprint |
| Comprobable               | Validable configurando plazos, generando actas y exportando TRD en Excel |

---

# HU008  Gestión de PQRS

| HU008 | Gestión de PQRS | Responsable |
|-------|-----------------------------------|-------------|
| Elemento | Descripción |  |
| Usuario                   | Como dependencia o ventanilla única quiero aceptar, rechazar, clasificar y filtrar PQRS para gestionar solicitudes conforme a normativa. |
| Criterios de Aceptación   | - Recepción de PQRS en la bandeja de entrada (Inbox)<br>- Estados de PQRS: No leído, Leído, Archivado<br>- CRUD de PQRS desde formulario (creación, actualización de estado, archivado)<br>- Contestación de PQRS vía correo electrónico con adjuntos<br>- Asignación de PQRS a dependencias desde ventanilla única<br>- Devolución de PQRS a ventanilla única en caso de asignación incorrecta<br>- Filtros por estado, dependencia y fecha |
| Prototipo                 | Panel de PQRS con inbox responsive, tarjetas con información básica, vista detallada con adjuntos y campo de respuesta |
| Notas Técnicas            | - Conexión de la interfaz Inbox a la base de datos para recibir PQRS<br>- Responsive optimizado para dispositivos móviles<br>- CRUD de PQRS con formulario validado<br>- Contestación enviada como correo y registrada como hilo en la comunicación<br>- Dropdown para asignar dependencia con modal de confirmación<br>- Botón para devolver PQRS a ventanilla única con etiqueta de “asignación equivocada”<br>- Validación de roles: admin e instructores solo ven las fichas asignadas, ventanilla única ve todas<br>- Filtros universales aplicados a PQRS (estado, dependencia, fecha) |
| Criterio                  | Revisión |
| Independiente             | Funciona sin depender de otros módulos |
| Negociable                | Reglas de clasificación y asignación ajustables según normativa |
| Valiosa                   | Gestión eficiente y normativa de solicitudes ciudadanas |
| Estimable                 | Medible en esfuerzo de desarrollo y pruebas |
| Pequeña                   | Implementable en un sprint |
| Comprobable               | Validable creando, asignando, contestando y devolviendo PQRS con control de estados |

---

# HU009  Búsqueda y Descarga de Documentos

| HU09 | Búsqueda y Descarga de Documentos | Responsable |
|-------|-------------------------------|-------------|
| Elemento | Descripción |  |
| Usuario                   | Como usuario o dependencia quiero buscar, visualizar y descargar documentos para acceder rápidamente a la información. |
| Criterios de Aceptación   | - Búsqueda simple y avanzada<br>- Filtros personalizados aplicados a carpetas, actas y documentos<br>- Descarga individual de archivos<br>- Descarga múltiple mediante selección con checkbox o ctrl+click<br>- Descarga masiva de carpetas enteras en formato ZIP<br>- Visualización en visor PDF con metadatos |
| Prototipo                 | Campo de búsqueda universal con filtros, visor PDF integrado y gestor de descargas con opciones individuales, múltiples y masivas |
| Notas Técnicas            | - Search bar universal con queries y filtros aplicados a carpetas, actas y documentos<br>- Descarga individual mediante menú contextual o selección directa<br>- Descarga múltiple con checkbox o ctrl+click<br>- Descarga masiva de carpetas en formato ZIP<br>- Visualización de documentos en visor PDF con metadatos asociados (usuario, fecha, dependencia, serie/subserie) |
| Criterio                  | Revisión |
| Independiente             | Funciona sin depender de otros módulos |
| Negociable                | Filtros y formatos de descarga ajustables según normativa o necesidades del usuario |
| Valiosa                   | Acceso rápido y eficiente a la información documental |
| Estimable                 | Medible en esfuerzo de desarrollo y pruebas |
| Pequeña                   | Implementable en un sprint |
| Comprobable               | Validable buscando, filtrando, visualizando y descargando documentos en diferentes modalidades |

---

# HU010  Eliminación y Restauración de Documentos

| HU010 | Eliminación y Restauración de Documentos | Responsable |
|-------|------------------------|-------------|
| Elemento | Descripción |  |
| Usuario                   | Como administrador o sistema quiero eliminar, restaurar y auditar documentos para mantener el orden documental sin pérdida de trazabilidad. |
| Criterios de Aceptación   | - Envío de documentos a papelera con acta de eliminación<br>- Restauración con metadatos originales y acta<br>- Eliminación definitiva tras 30 días<br>- Visualización de papelera con filtros<br>- Devolución de PQR a ventanilla única en caso de asignación incorrecta<br>- Desarchivar comunicaciones y devolverlas a la inbox en caso de error |
| Prototipo                 | Vista de papelera con tabla, filtros, contador y opciones de restauración o eliminación definitiva; menú contextual con opciones de devolver o desarchivar |
| Notas Técnicas            | - Botón en menú de opciones para “Devolver a ventanilla única” con modal de confirmación<br>- Etiqueta automática de “asignación equivocada” al devolver PQR<br>- Botón en menú de opciones de comunicaciones archivadas para “Desarchivar” con modal de confirmación<br>- Validación para impedir restauración si faltan metadatos<br>- Auditoría de todas las acciones de eliminación, restauración y devolución |
| Criterio                  | Revisión |
| Independiente             | Funciona sin depender de otros módulos |
| Negociable                | Reglas de eliminación y restauración ajustables según normativa |
| Valiosa                   | Mantiene trazabilidad completa en procesos de depuración documental y flujo de comunicaciones |
| Estimable                 | Medible en esfuerzo de desarrollo y pruebas |
| Pequeña                   | Implementable en un sprint |
| Comprobable               | Validable eliminando, restaurando, devolviendo y desarchivando documentos y comunicaciones |

---

# HU011  Notificaciones y Automatismos

| HU011 | Notificaciones y Automatismos | Responsable |
|-------|------------------------|-------------|
| Elemento | Descripción |  |
| Usuario                   | Como administrador quiero administrar todas las fichas del sistema para organizar y asignar instructores de manera eficiente. |
| Criterios de Aceptación   | - CRUD completo de fichas (crear, mostrar, actualizar, eliminar con soft-delete)<br>- Visualización completa de datos de cada ficha<br>- Asignación de uno o más instructores a cada ficha<br>- Búsqueda y filtros aplicados a fichas<br>- Dashboard con listado de fichas y selector de instructores |
| Prototipo                 | Dashboard de fichas con tabla, formulario, filtros y buscador universal |
| Notas Técnicas            | - Interfaz ubicada en el dashboard, visible solo para administradores<br>- CRUD entero de fichas con validaciones de estado<br>- Asignación de instructores mediante API protegida<br>- Search bar universal con queries y filtros aplicados específicamente a la sección de fichas<br>- Visualización de fichas con todos sus datos y dependencias asociadas |
| Criterio                  | Revisión |
| Independiente             | Funciona sin depender de otros módulos |
| Negociable                | Reglas de asignación y filtros ajustables según normativa o necesidades del sistema |
| Valiosa                   | Permite organizar y controlar las fichas del sistema con trazabilidad completa |
| Estimable                 | Medible en esfuerzo de desarrollo y pruebas |
| Pequeña                   | Implementable en un sprint |
| Comprobable               | Validable creando, editando, filtrando y asignando instructores a fichas |

---

# HU012  Gestión de Comunicaciones Archivadas

| HU012 | Gestión de Comunicaciones Archivadas | Responsable |
|-------|------------------------|-------------|
| Elemento | Descripción |  |
| Usuario                   | Como dependencia quiero archivar y desarchivar comunicaciones para mantener el control del flujo de interacción con los usuarios. |
| Criterios de Aceptación   | - Botón en menú de opciones para "archivar comunicación"<br>- La comunicación desaparece de la inbox y aparece en la sección de archivados<br>- Para archivar, la comunicación debe tener un plazo de respuesta asignado (si no, mostrar error)<br>- Botón en menú de opciones para "desarchivar comunicación"<br>- Confirmación mediante modal antes de archivar o desarchivar<br>- Al desarchivar, la comunicación desaparece de archivados y reaparece en la inbox |
| Prototipo                 | Vista de inbox con menú contextual (3 puntos), opción de archivar/desarchivar y secciones diferenciadas para inbox y archivados |
| Notas Técnicas            | - Validación obligatoria de plazo de respuesta antes de archivar<br>- Modal de confirmación para archivar y desarchivar<br>- Auditoría de todas las acciones de archivo y desarchivo<br>- Control de estados para evitar inconsistencias en el flujo de comunicación<br>- Interfaz responsive para inbox y archivados |
| Criterio                  | Revisión |
| Independiente             | Funciona sin depender de otros módulos |
| Negociable                | Reglas de archivo y desarchivo ajustables según normativa |
| Valiosa                   | Permite mantener un flujo ordenado de comunicaciones y corregir errores de archivo |
| Estimable                 | Medible en esfuerzo de desarrollo y pruebas |
| Pequeña                   | Implementable en un sprint |
| Comprobable               | Validable archivando y desarchivando comunicaciones, verificando condiciones y confirmaciones |

---
