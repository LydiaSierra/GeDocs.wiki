# GRUPO 1
# HU001  Registro, Autenticación y Recuperación de Contraseña

| HU001 | Registro, Autenticación y Recuperación de Contraseña | Responsable |
|-------|------------------|-------------|
| Elemento | Descripción |  |
| Usuario                   | Como usuario quiero registrarme, iniciar sesión y recuperar mi contraseña para acceder al sistema de forma segura. |
| Criterios de Aceptación   | - Registro con validación de datos y roles<br>- Inicio de sesión con redirección según rol<br>- Recuperación de contraseña vía correo<br>- Mensajes de error claros y sesión persistente |
| Prototipo                 | Pantalla de inicio de sesión con campos de usuario, contraseña, recuperación y mensajes de validación |
| Criterio                  | Revisión |
| Independiente             | Funciona sin depender de otros módulos |
| Negociable                | Se puede ajustar el diseño o flujo según necesidades |
| Valiosa                   | Permite acceso seguro y personalizado |
| Estimable                 | Medible en esfuerzo de desarrollo y pruebas |
| Pequeña                   | Implementable en un sprint |
| Comprobable               | Validable mediante pruebas de inicio de sesión y recuperación |
---
# HU002  Gestión de Usuarios y Roles

| HU002 | Gestión de Usuarios y Roles | Responsable |
|-------|------------------|-------------|
| Elemento | Descripción |  |
| Usuario                   | Como administrador quiero crear, editar, eliminar y asignar roles a los usuarios para controlar el acceso y responsabilidades |
| Criterios de Aceptación   | - CRUD de usuarios con roles<br>- Asignación de permisos<br>- Validación de acceso<br>- Historial de cambios<br>- Filtros de búsqueda |
| Prototipo                 | Pantalla de gestión de usuarios con tabla, formulario y filtros |
| Criterio                  | Revisión |
| Independiente             | Funciona sin depender de otros módulos |
| Negociable                | Roles personalizables por empresa |
| Valiosa                   | Control de acceso y seguridad |
| Estimable                 | Medible en esfuerzo de desarrollo y pruebas |
| Pequeña                   | Implementable en un sprint |
| Comprobable               | Validable creando, editando y filtrando usuarios |
---

# HU003  Gestión de Fichas e Instructores

| HU003 | Gestión de Fichas e Instructores | Responsable |
|-------|-------------------------------|-------------|
| Elemento | Descripción |  |
| Usuario                   | Como administrador quiero crear fichas y asignarlas a instructores para organizar grupos de trabajo |
| Criterios de Aceptación   | - CRUD de fichas<br>- Asignación de instructores<br>- Restauración de fichas eliminadas |
| Prototipo                 | Pantalla de gestión de fichas con tabla, formulario y filtros |
| Criterio                  | Revisión |
| Independiente             | Funciona sin depender de otros módulos |
| Negociable                | Editable por ficha |
| Valiosa                   | Organización de trabajo por grupos |
| Estimable                 | Medible en esfuerzo de desarrollo y pruebas |
| Pequeña                   | Implementable en un sprint |
| Comprobable               | Validable creando, asignando y restaurando fichas |

---

# HU004  Gestión de Dependencias

| HU004 | Gestión de Dependencias | Responsable |
|-------|-------------------------------|-------------|
| Elemento | Descripción |  |
| Usuario                   | Como administrador o instructor quiero crear, editar y eliminar dependencias para adaptar la estructura organizacional |
| Criterios de Aceptación   | - CRUD de dependencias<br>- Asignación de responsables<br>- Estructura inicial editable |
| Prototipo                 | Pantalla de dependencias con tabla, formulario y filtros |
| Criterio                  | Revisión |
| Independiente             | Funciona sin depender de otros módulos |
| Negociable                | Estructura flexible por empresa |
| Valiosa                   | Adaptación organizacional personalizada |
| Estimable                 | Medible en esfuerzo de desarrollo y pruebas |
| Pequeña                   | Implementable en un sprint |
| Comprobable               | Validable creando y modificando dependencias |

---

# HU005  Estructura Jerárquica de carpetas y Series

| HU005 | Estructura Jerárquica de carpetas y Series | Responsable |
|-------|--------------------------------------|-------------|
| Elemento | Descripción |  |
| Usuario                   | Como instructor o administrador quiero crear las carpetas, secciones, series y subseries para organizar documentos jerárquicamente |
| Criterios de Aceptación   | - Estructura inicial editable<br>- CRUD de carpetas, series y subseries<br>- Validación de jerarquía |
| Prototipo                 | Interfaz tipo explorador con drag & drop y jerarquía visual |
| Criterio                  | Revisión |
| Independiente             | Funciona sin depender de otros módulos |
| Negociable                | Estructura modificable por ficha |
| Valiosa                   | Organización documental normativa |
| Estimable                 | Medible en esfuerzo de desarrollo y pruebas |
| Pequeña                   | Implementable en un sprint |
| Comprobable               | Validable creando y modificando estructura documental |

---

# HU006  Carga y Clasificación de Documentos

| HU006 | Carga y Clasificación de Documentos | Responsable |
|-------|-------------------------------|-------------|
| Elemento | Descripción |  |
| Usuario                   | Como usuario o dependencia quiero cargar documentos PDF y clasificarlos automáticamente para cumplir con la entrega documental |
| Criterios de Aceptación   | - Solo permite PDF<br>- Clasificación automática<br>- Validación de duplicados por hash<br>- Conversión a PDF/A<br>- Captura de metadatos |
| Prototipo                 | Interfaz de carga con validación, barra de progreso y metadatos |
| Criterio                  | Revisión |
| Independiente             | Funciona sin depender de otros módulos |
| Negociable                | Validaciones ajustables por normativa |
| Valiosa                   | Entrega documental segura y trazable |
| Estimable                 | Medible en esfuerzo de desarrollo y pruebas |
| Pequeña                   | Implementable en un sprint |
| Comprobable               | Validable cargando y clasificando documentos |

---

# HU007  Gestión de Plazos y Generación de Actas

| HU007 | Gestión de Plazos y Generación de Actas | Responsable |
|-------|----------------------------------------|-------------|
| Elemento | Descripción |  |
| Usuario                   | Como dependencia o sistema quiero configurar plazos, generar actas y exportar Tabla de Retenciónn Documental para garantizar cumplimiento normativo |
| Criterios de Aceptación   | - Configuración de plazos<br>- Generación automática de actas<br>- Exportación de Tabla de Retención Documental en Excel<br>- Directorio configurable |
| Prototipo                 | Calendario de plazos, vista de actas y exportador de TRD |
| Criterio                  | Revisión |
| Independiente             | Funciona sin depender de otros módulos |
| Negociable                | Campos de acta y plazos ajustables |
| Valiosa                   | Trazabilidad y cumplimiento legal |
| Estimable                 | Medible en esfuerzo de desarrollo y pruebas |
| Pequeña                   | Implementable en un sprint |
| Comprobable               | Validable simulando vencimientos y generando actas |

---

# HU008  Gestión de PQRS

| HU008 | Gestión de PQRS | Responsable |
|-------|------------------------|-------------|
| Elemento | Descripción |  |
| Usuario                   | Como dependencia o ventanilla única quiero aceptar, rechazar, clasificar y filtrar PQRS para gestionar solicitudes conforme a normativa |
| Criterios de Aceptación   | - Asignación manual<br>- Validación normativa<br>- Filtros por estado, dependencia y fecha<br>- Múltiples soportes por PQRS |
| Prototipo                 | Panel de PQRS con filtros, estado y validación |
| Criterio                  | Revisión |
| Independiente             | Funciona sin depender de otros módulos |
| Negociable                | Reglas ajustables por tipo de solicitud |
| Valiosa                   | Gestión eficiente y normativa de solicitudes |
| Estimable                 | Medible en esfuerzo de desarrollo y pruebas |
| Pequeña                   | Implementable en un sprint |
| Comprobable               | Validable aceptando, rechazando y filtrando PQRS |

---

# HU009  Búsqueda y Descarga de Documentos

| HU009 | Búsqueda y Descarga de Documentos | Responsable |
|-------|-----------------------------------|-------------|
| Elemento | Descripción |  |
| Usuario                   | Como usuario o dependencia quiero buscar, visualizar y descargar documentos para acceder rápidamente a la información |
| Criterios de Aceptación   | - Búsqueda simple y avanzada<br>- Descarga individual, múltiple y masiva<br>- Visualización en visor PDF con metadatos |
| Prototipo                 | Campo de búsqueda, visor PDF y gestor de descargas |
| Criterio                  | Revisión |
| Independiente             | Funciona sin depender de otros módulos |
| Negociable                | Filtros y formatos ajustables |
| Valiosa                   | Acceso rápido y eficiente a la información |
| Estimable                 | Medible en esfuerzo de desarrollo y pruebas |
| Pequeña                   | Implementable en un sprint |
| Comprobable               | Validable buscando, visualizando y descargando documentos |

---

# HU010  Eliminación y Restauración de Documentos

| HU010 | Eliminación y Restauración de Documentos | Responsable |
|-------|-------------------------------|-------------|
| Elemento | Descripción |  |
| Usuario                   | Como administrador o sistema quiero eliminar, restaurar y auditar documentos para mantener el orden documental sin pérdida de trazabilidad |
| Criterios de Aceptación   | - Envío a papelera con acta de eliminación<br>- Restauración con metadatos originales y acta<br>- Eliminación definitiva tras 30 días<br>- Visualización de papelera con filtros |
| Prototipo                 | Vista de papelera con tabla, filtros, contador y opciones de restauración o eliminación definitiva |
| Criterio                  | Revisión |
| Independiente             | Funciona sin depender de otros módulos |
| Negociable                | Campos del acta y reglas de eliminación ajustables |
| Valiosa                   | Trazabilidad completa en procesos de depuración documental |
| Estimable                 | Medible en esfuerzo de desarrollo y pruebas |
| Pequeña                   | Implementable en un sprint |
| Comprobable               | Validable eliminando, restaurando y verificando actas y metadatos |

---

# HU011  Notificaciones y Automatismos

| HU011 | Notificaciones y Automatismos | Responsable |
|-------|------------------------|-------------|
| Elemento | Descripción |  |
| Usuario                   | Como usuario o sistema quiero recibir notificaciones y ejecutar tareas automáticas para mantenerme informado y garantizar cumplimiento |
| Criterios de Aceptación   | - Notificaciones de plazos, respuestas y solicitudes<br>- Generación automática de PDF/A<br>- Exportación periódica de TRD<br>- Validación de eventos y alertas |
| Prototipo                 | Panel de configuración de notificaciones y automatismos con opciones por dependencia |
| Criterio                  | Revisión |
| Independiente             | Funciona sin depender de otros módulos |
| Negociable                | Automatismos configurables por dependencia |
| Valiosa                   | Mejora la eficiencia y cumplimiento documental |
| Estimable                 | Medible en esfuerzo de desarrollo y pruebas |
| Pequeña                   | Implementable en un sprint |
| Comprobable               | Validable simulando eventos y verificando alertas y automatismos |

---
