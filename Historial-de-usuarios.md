# GRUPO 1

# HU001 Inicio de Sesión

| HU001 | Inicio de Sesión | Responsable |
|-------|------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como super administrador/usuario, quiero iniciar sesión en el sistema para acceder a las funcionalidades según mi rol. | |
| Criterios de aceptación | - El sistema valida credenciales correctamente.<br>- Redirecciona según el rol (admin o usuario).<br>- Muestra mensaje de error si las credenciales son incorrectas.<br>- Mantiene la sesión activa. | |
| Prototipo | Pantalla de inicio de sesión con campos de usuario, contraseña y mensajes de validación. | |
| **Criterio** | **Revisión** | |
| Independiente | El inicio de sesión funciona sin depender de otros módulos. | |
| Negociable | Se puede ajustar el diseño o flujo según necesidades del sistema. | |
| Valiosa | Permite acceso seguro y personalizado a funcionalidades del sistema. | |
| Estimable | Se puede medir en esfuerzo de desarrollo y pruebas de autenticación. | |
| Pequeña | Implementable en un sprint con pruebas básicas. | |
| Comprobable | Validable mediante pruebas de inicio de sesión exitoso y fallido. | |

---

# HU002 Gestión de Usuarios (Administrador)

| HU002 | Gestión de Usuarios (Administrador) | Responsable |
|-------|--------------------------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como super administrador, quiero crear, editar y eliminar usuarios del sistema para controlar quién tiene acceso y asignar roles (tesorería, quejas, ventanilla única, etc.). | |
| Criterios de aceptación | - Puede crear usuarios con roles específicos.<br>- Puede asignar permisos personalizados.<br>- Puede editar información de usuarios existentes.<br>- Puede desactivar/eliminar usuarios.<br>- Se mantiene historial de cambios. | |
| Prototipo | Pantalla de gestión de usuarios con tabla, formulario y opciones de rol/permisos. | |
| **Criterio** | **Revisión** | |
| Independiente | La gestión de usuarios funciona sin depender de otros módulos. | |
| Negociable | Se pueden ajustar roles y permisos según necesidades institucionales. | |
| Valiosa | Permite controlar el acceso y mantener la seguridad del sistema. | |
| Estimable | Se puede medir en esfuerzo de desarrollo y pruebas de administración. | |
| Pequeña | Implementable en un sprint con pruebas unitarias. | |
| Testeable | Validable creando, editando, eliminando y auditando usuarios. | |

---

# HU003 Crear Series Documentales

| HU003 | Crear Series Documentales | Responsable |
|-------|----------------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como super administrador, quiero crear y configurar series documentales para organizar los documentos según la normativa aplicable. | |
| Criterios de aceptación | - Puede crear series con nombre y código.<br>- Puede asignar descripción y normativa aplicable.<br>- Puede editar series existentes.<br>- Puede eliminar series sin documentos asociados.<br>- El sistema valida códigos únicos. | |
| Prototipo | Pantalla de configuración de series documentales con formulario y listado editable. | |
| **Criterio** | **Revisión** | |
| Independiente | La creación de series funciona sin depender de otros módulos. | |
| Negociable | Se pueden ajustar campos y validaciones según la normativa vigente. | |
| Valiosa | Permite organizar documentos de forma estructurada y conforme a la ley. | |
| Estimable | Se puede medir en esfuerzo de desarrollo y pruebas de configuración. | |
| Pequeña | Implementable en un sprint con pruebas funcionales. | |
| Testeable | Validable creando, editando y eliminando series documentales. | |

---

# HU004 Crear Subseries Documentales

| HU004 | Crear Subseries Documentales | Responsable |
|-------|-------------------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como super administrador, quiero crear subseries dentro de cada serie para establecer una jerarquía de organización más detallada. | |
| Criterios de aceptación | - Puede crear subseries asociadas a una serie.<br>- Puede establecer múltiples niveles de subseries.<br>- Puede editar y eliminar subseries.<br>- El sistema valida la jerarquía correctamente.<br>- No permite eliminar subseries con documentos. | |
| Prototipo | Pantalla jerárquica de series y subseries con opciones de edición, validación y eliminación. | |
| **Criterio** | **Revisión** | |
| Independiente | La creación de subseries funciona sin depender de otros módulos. | |
| Negociable | Se pueden ajustar niveles y reglas de jerarquía según normativa. | |
| Valiosa | Permite una organización documental más precisa y estructurada. | |
| Estimable | Se puede medir en esfuerzo de desarrollo y pruebas de jerarquía. | |
| Pequeña | Implementable en un sprint con pruebas funcionales. | |
| Testeable | Validable creando, editando y eliminando subseries según reglas. | |

---

# HU005 Crear Estructura de Carpetas

| HU005 | Crear Estructura de Carpetas | Responsable |
|-------|-------------------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como super administrador, quiero crear carpetas y subcarpetas con interfaz tipo Google Drive para organizar visualmente los documentos. | |
| Criterios de aceptación | - Interfaz visual similar a Google Drive.<br>- Puede crear carpetas principales.<br>- Puede crear subcarpetas dentro de carpetas.<br>- Puede navegar entre carpetas.<br>- Muestra breadcrumb de navegación.<br>- Permite arrastrar y soltar. | |
| Prototipo | Vista tipo explorador con carpetas, subcarpetas, navegación jerárquica y funcionalidad drag & drop. | |
| **Criterio** | **Revisión** | |
| Independiente | La estructura de carpetas funciona sin depender de otros módulos. | |
| Negociable | Se pueden ajustar niveles de carpetas y elementos visuales. | |
| Valiosa | Facilita la organización visual y jerárquica de los documentos. | |
| Estimable | Se puede medir en esfuerzo de desarrollo y pruebas de interfaz. | |
| Pequeña | Implementable en un sprint con pruebas de navegación y usabilidad. | |
| Testeable | Validable creando carpetas, navegando y usando drag & drop. | |

---

# HU006 Asignar Series/Subseries a Carpetas

| HU006 | Asignar Series/Subseries a Carpetas | Responsable |
|-------|--------------------------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como super administrador, quiero asignar series y subseries a cada carpeta para clasificar automáticamente los documentos que se suban. | |
| Criterios de aceptación | - Puede asignar serie/subserie a una carpeta.<br>- Muestra las series disponibles en un selector.<br>- Los documentos heredan la clasificación de la carpeta.<br>- Puede modificar la asignación.<br>- Valida que exista la serie/subserie. | |
| Prototipo | Vista de configuración de carpetas con selector de series/subseries y validación automática. | |
| **Criterio** | **Revisión** | |
| Independiente | La asignación de series/subseries funciona sin depender de otros módulos. | |
| Negociable | Se pueden ajustar reglas de herencia y validación según normativa. | |
| Valiosa | Permite clasificar documentos automáticamente y mantener orden documental. | |
| Estimable | Se puede medir en esfuerzo de desarrollo y pruebas de asignación. | |
| Pequeña | Implementable en un sprint con pruebas funcionales. | |
| Testeable | Validable asignando, modificando y verificando clasificación documental. | |

---

# HU007 Configurar Plazos de Entrega

| HU007 | Configurar Plazos de Entrega | Responsable |
|-------|-------------------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como super administrador, quiero establecer fechas límite para la carga de documentos para controlar los períodos de entrega (trimestral, semestral, etc.). | |
| Criterios de aceptación | - Puede definir fecha inicio y fin del período.<br>- Puede asociar el plazo a carpetas específicas.<br>- Puede crear múltiples períodos.<br>- El sistema notifica cuando se acerca el vencimiento.<br>- Bloquea la carga después del vencimiento. | |
| Prototipo | Vista de configuración de plazos con calendario, selector de carpetas y alertas automáticas. | |
| **Criterio** | **Revisión** | |
| Independiente | La configuración de plazos funciona sin depender de otros módulos. | |
| Negociable | Se pueden ajustar los tipos de períodos y reglas de bloqueo. | |
| Valiosa | Permite controlar la entrega documental en tiempos definidos. | |
| Estimable | Se puede medir en esfuerzo de desarrollo y pruebas de calendario. | |
| Pequeña | Implementable en un sprint con pruebas funcionales. | |
| Testeable | Validable configurando plazos, asociando carpetas y simulando vencimientos. | |

---

# HU008 Generar Acta por Vencimiento de Plazo

| HU008 | Generar Acta por Vencimiento de Plazo | Responsable |
|-------|----------------------------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como super administrador, quiero que el sistema genere automáticamente un acta al vencer un plazo para tener un registro consolidado de todos los documentos entregados. | |
| Criterios de aceptación | - Genera acta automáticamente al vencer el plazo.<br>- Incluye: fecha, hora, lista de documentos, metadatos.<br>- Incluye: ID único, nombre, páginas, código de ley.<br>- Asigna numeración oficial correlativa.<br>- El acta queda almacenada y disponible para descarga.<br>- Se envía notificación de generación. | |
| Prototipo | Vista de acta generada con campos estructurados, opción de descarga y registro en el historial. | |
| **Criterio** | **Revisión** | |
| Independiente | La generación del acta se ejecuta automáticamente sin intervención manual. | |
| Negociable | Se pueden ajustar los campos del acta según normativa institucional. | |
| Valiosa | Permite consolidar entregas y garantizar trazabilidad documental. | |
| Estimable | Se puede medir en esfuerzo de desarrollo y pruebas de vencimiento. | |
| Pequeña | Implementable en un sprint con pruebas de generación automática. | |
| Testeable | Validable simulando vencimiento y verificando contenido del acta. | |

---

# HU009 Cargar Documentos PDF

| HU009 | Cargar Documentos PDF | Responsable |
|-------|------------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como usuario, quiero cargar documentos en formato PDF para entregar la documentación requerida. | |
| Criterios de aceptación | - Solo permite archivos PDF.<br>- Valida que el plazo no haya vencido.<br>- Permite carga individual o múltiple.<br>- Muestra progreso de carga.<br>- Confirma carga exitosa.<br>- Bloquea cargas duplicadas por hash. | |
| Prototipo | Interfaz de carga con selector de archivos, barra de progreso, validación de formato y confirmación visual. | |
| **Criterio** | **Revisión** | |
| Independiente | La carga de documentos funciona sin depender de otros módulos. | |
| Negociable | Se pueden ajustar reglas de validación y formatos permitidos. | |
| Valiosa | Permite entregar documentación de forma segura y eficiente. | |
| Estimable | Se puede medir en esfuerzo de desarrollo y pruebas de carga. | |
| Pequeña | Implementable en un sprint con pruebas funcionales. | |
| Testeable | Validable cargando archivos PDF en distintos escenarios. | |

---

# HU010 Generación Automática de Hash/ID

| HU010 | Generación Automática de Hash/ID | Responsable |
|-------|-----------------------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como sistema, quiero generar un hash único para cada documento cargado para identificar inequívocamente cada archivo. | |
| Criterios de aceptación | - Genera hash SHA-256 del contenido del archivo.<br>- Verifica que no exista documento con mismo hash.<br>- Almacena el hash en los metadatos.<br>- Usa el hash para detección de duplicados.<br>- El hash es inmutable. | |
| Prototipo | Registro automático del hash en el backend, visualización en metadatos y validación de duplicados. | |
| **Criterio** | **Revisión** | |
| Independiente | La generación del hash se ejecuta automáticamente al cargar el documento. | |
| Negociable | Se puede ajustar el algoritmo si se requiere compatibilidad con otros sistemas. | |
| Valiosa | Garantiza la unicidad e integridad de los documentos cargados. | |
| Estimable | Se puede medir en esfuerzo de desarrollo y pruebas de validación. | |
| Pequeña | Implementable en un sprint con pruebas unitarias. | |
| Testeable | Validable cargando documentos y verificando la generación y uso del hash. | |

---

# HU011 Conversión Automática a PDF/A

| HU011 | Conversión Automática a PDF/A | Responsable |
|-------|-------------------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como sistema, quiero convertir automáticamente los PDF a formato PDF/A para garantizar la preservación y compatibilidad a largo plazo. | |
| Criterios de aceptación | - Convierte PDF a PDF/A automáticamente tras la carga.<br>- Valida que la conversión sea exitosa.<br>- Mantiene la calidad del documento original.<br>- Notifica si hay error en la conversión.<br>- Almacena versión PDF/A. | |
| Prototipo | Flujo de carga con conversión automática, validación, notificación y almacenamiento de versión PDF/A. | |
| **Criterio** | **Revisión** | |
| Independiente | La conversión se ejecuta automáticamente sin intervención del usuario. | |
| Negociable | Se puede ajustar el tipo de conversión o formato según normativa. | |
| Valiosa | Garantiza la preservación documental y compatibilidad a largo plazo. | |
| Estimable | Se puede medir en esfuerzo de desarrollo y pruebas de conversión. | |
| Pequeña | Implementable en un sprint con pruebas funcionales. | |
| Testeable | Validable cargando documentos y verificando la conversión a PDF/A. | |

---

# HU012 Captura de Metadatos

| HU012 | Captura de Metadatos | Responsable |
|-------|------------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como sistema, quiero capturar automáticamente los metadatos de cada documento para mantener información completa y trazable. | |
| Criterios de aceptación | - Captura: fecha y hora de carga.<br>- Captura: usuario que cargó.<br>- Captura: número de páginas.<br>- Captura: tamaño del archivo.<br>- Captura: serie/subserie asignada.<br>- Captura: código de ley aplicable.<br>- Genera ID único secuencial. | |
| Prototipo | Vista de metadatos asociados al documento con campos visibles y trazabilidad completa. | |
| **Criterio** | **Revisión** | |
| Independiente | La captura de metadatos se realiza automáticamente sin intervención del usuario. | |
| Negociable | Se pueden ajustar los campos capturados según normativa o necesidades del sistema. | |
| Valiosa | Permite trazabilidad documental y cumplimiento normativo. | |
| Estimable | Se puede medir en esfuerzo de desarrollo y pruebas de extracción. | |
| Pequeña | Implementable en un sprint con pruebas funcionales. | |
| Testeable | Validable cargando documentos y verificando los metadatos generados. | |

---

# HU013 Asignación Manual de Serie/Subserie

| HU013 | Asignación Manual de Serie/Subserie | Responsable |
|-------|--------------------------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como super administrador o usuario autorizado, quiero asignar o modificar manualmente la serie/subserie de un documento para corregir clasificaciones o reclasificar documentos. | |
| Criterios de aceptación | - Muestra selector de series/subseries disponibles.<br>- Permite cambiar la asignación.<br>- Registra el cambio en el historial.<br>- Actualiza los metadatos.<br>- Valida permisos del usuario. | |
| Prototipo | Vista de edición de metadatos con selector de serie/subserie, historial de cambios y validación de permisos. | |
| **Criterio** | **Revisión** | |
| Independiente | La asignación manual funciona sin depender de otros módulos. | |
| Negociable | Se pueden ajustar reglas de edición y validación según el perfil del usuario. | |
| Valiosa | Permite corregir errores y mantener la clasificación documental precisa. | |
| Estimable | Se puede medir en esfuerzo de desarrollo y pruebas de edición. | |
| Pequeña | Implementable en un sprint con pruebas funcionales. | |
| Testeable | Validable modificando asignaciones y verificando actualizaciones en metadatos e historial. | |

---

# HU014 Visualizar Documento en el Sistema

| HU014 | Visualizar Documento en el Sistema | Responsable |
|-------|-------------------------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como usuario con permisos, quiero visualizar los documentos PDF directamente en el navegador para revisar su contenido sin necesidad de descargar. | |
| Criterios de aceptación | - Abre visor PDF integrado.<br>- Permite navegación entre páginas.<br>- Permite zoom y ajuste de vista.<br>- Muestra metadatos del documento.<br>- Funciona con PDF/A. | |
| Prototipo | Interfaz de visor PDF embebido con controles de navegación, zoom, y panel lateral de metadatos. | |
| **Criterio** | **Revisión** | |
| Independiente | La visualización funciona sin depender de módulos externos. | |
| Negociable | Se pueden ajustar controles del visor o diseño de metadatos. | |
| Valiosa | Permite revisar documentos sin necesidad de descarga, mejorando la experiencia de usuario. | |
| Estimable | Se puede medir en esfuerzo de desarrollo e integración del visor. | |
| Pequeña | Implementable en un sprint con pruebas de visualización. | |
| Testeable | Validable abriendo documentos PDF/A y verificando funcionalidad del visor. | |

---

# HU015 Editar Metadatos de Documento

| HU015 | Editar Metadatos de Documento | Responsable |
|-------|-------------------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como super administrador, quiero editar los metadatos de un documento para corregir información o actualizar datos. | |
| Criterios de aceptación | - Permite editar campos modificables.<br>- No permite editar hash o ID único.<br>- Registra cambios en historial.<br>- Valida formato de datos.<br>- Requiere confirmación. | |
| Prototipo | Vista de edición de metadatos con campos habilitados, validación de formato, confirmación y registro de cambios. | |
| **Criterio** | **Revisión** | |
| Independiente | La edición de metadatos funciona sin depender de otros módulos. | |
| Negociable | Se pueden ajustar los campos editables según el tipo de documento. | |
| Valiosa | Permite mantener la información documental precisa y actualizada. | |
| Estimable | Se puede medir en esfuerzo de desarrollo y pruebas de edición. | |
| Pequeña | Implementable en un sprint con pruebas funcionales. | |
| Testeable | Validable editando metadatos y verificando historial y restricciones. | |

---

# HU016 Eliminar Documento (Envío a Papelera)

| HU016 | Eliminar Documento (Envío a Papelera) | Responsable |
|-------|----------------------------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como super administrador, quiero eliminar documentos del sistema para remover información incorrecta o no válida. | |
| Criterios de aceptación | - Envía documento a papelera (no elimina físicamente).<br>- Genera automáticamente acta de eliminación.<br>- El acta incluye: fecha, ID, nombre, páginas, código, motivo.<br>- Asigna radicado/numeración oficial.<br>- Mantiene trazabilidad completa.<br>- Requiere confirmación. | |
| Prototipo | Vista de gestión documental con opción de envío a papelera, generación automática de acta y confirmación de acción. | |
| **Criterio** | **Revisión** | |
| Independiente | La eliminación funciona sin depender de otros módulos. | |
| Negociable | Se pueden ajustar los campos del acta y reglas de eliminación. | |
| Valiosa | Permite depurar el sistema sin pérdida definitiva de información. | |
| Estimable | Se puede medir en esfuerzo de desarrollo y pruebas de trazabilidad. | |
| Pequeña | Implementable en un sprint con pruebas funcionales. | |
| Testeable | Validable eliminando documentos y verificando acta, trazabilidad y confirmación. | |

---

# HU017 Búsqueda Simple

| HU017 | Búsqueda Simple | Responsable |
|-------|------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como usuario, quiero buscar documentos por texto para encontrar rápidamente información específica. | |
| Criterios de aceptación | - Busca en nombre de archivo.<br>- Busca en metadatos.<br>- Muestra resultados en tiempo real.<br>- Resalta términos encontrados.<br>- Ordena resultados por relevancia. | |
| Prototipo | Campo de búsqueda con autocompletado, resultados dinámicos, resaltado de coincidencias y orden por relevancia. | |
| **Criterio** | **Revisión** | |
| Independiente | La búsqueda simple funciona sin depender de otros módulos. | |
| Negociable | Se pueden ajustar los campos indexados y el algoritmo de relevancia. | |
| Valiosa | Permite localizar documentos de forma rápida y eficiente. | |
| Estimable | Se puede medir en esfuerzo de desarrollo y pruebas de búsqueda. | |
| Pequeña | Implementable en un sprint con pruebas funcionales. | |
| Testeable | Validable ingresando texto y verificando resultados, resaltado y orden. | |

---

# HU018 Búsqueda Avanzada con Filtros

| HU018 | Búsqueda Avanzada con Filtros | Responsable |
|-------|-------------------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como usuario, quiero buscar documentos usando filtros avanzados para encontrar documentos específicos según múltiples criterios. | |
| Criterios de aceptación | - Filtro por serie/subserie.<br>- Filtro por rango de fechas.<br>- Filtro por usuario que cargó.<br>- Filtro por número de páginas.<br>- Filtro por código de ley. | |
| Prototipo | Interfaz de búsqueda con panel lateral de filtros, campos dinámicos y resultados en tiempo real. | |
| **Criterio** | **Revisión** | |
| Independiente | La búsqueda funciona sin depender de otros módulos. | |
| Negociable | Se pueden ajustar los filtros disponibles según el tipo de usuario. | |
| Valiosa | Permite localizar documentos específicos de forma rápida y precisa. | |
| Estimable | Se puede medir en esfuerzo de desarrollo y pruebas de búsqueda. | |
| Pequeña | Implementable en un sprint con pruebas funcionales. | |
| Testeable | Validable aplicando filtros y verificando resultados esperados. | |

---

# HU019 Descarga Individual

| HU019 | Descarga Individual | Responsable |
|-------|----------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como usuario con permisos, quiero descargar un documento individual para tener una copia local del archivo. | |
| Criterios de aceptación | - Descarga el archivo en formato PDF/A.<br>- Mantiene nombre original o permite renombrar.<br>- Registra la descarga en el historial.<br>- Valida permisos antes de descargar. | |
| Prototipo | Botón de descarga en visor de documentos, con opción de renombrar, validación de permisos y registro automático. | |
| **Criterio** | **Revisión** | |
| Independiente | La descarga funciona sin depender de otros módulos. | |
| Negociable | Se puede ajustar el formato de descarga o reglas de renombrado. | |
| Valiosa | Permite al usuario obtener una copia local del documento validado. | |
| Estimable | Se puede medir en esfuerzo de desarrollo y pruebas de descarga. | |
| Pequeña | Implementable en un sprint con pruebas funcionales. | |
| Testeable | Validable descargando documentos y verificando permisos, nombre y registro. | |

---

# HU020 Descarga Masiva

| HU020 | Descarga Masiva | Responsable |
|-------|------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como usuario con permisos, quiero descargar múltiples documentos simultáneamente para obtener archivos de una carpeta o resultado de búsqueda. | |
| Criterios de aceptación | - Permite seleccionar múltiples documentos.<br>- Genera archivo ZIP con los documentos.<br>- Incluye estructura de carpetas.<br>- Muestra progreso de descarga.<br>- Limita número de archivos por descarga.<br>- Registra descarga masiva. | |
| Prototipo | Interfaz de selección múltiple con barra de progreso, generación de ZIP estructurado y registro automático de la acción. | |
| **Criterio** | **Revisión** | |
| Independiente | La descarga masiva funciona sin depender de otros módulos. | |
| Negociable | Se pueden ajustar el límite de archivos y estructura del ZIP. | |
| Valiosa | Permite obtener grandes volúmenes de documentos organizados de forma eficiente. | |
| Estimable | Se puede medir en esfuerzo de desarrollo y pruebas de compresión y descarga. | |
| Pequeña | Implementable en un sprint con pruebas funcionales. | |
| Testeable | Validable seleccionando documentos, generando ZIP y verificando estructura, progreso y registro. | |

---

# HU021 Visualizar Papelera

| HU021 | Visualizar Papelera | Responsable |
|-------|----------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como super administrador, quiero ver los documentos eliminados en la papelera para revisar qué se ha eliminado y recuperar si es necesario. | |
| Criterios de aceptación | - Muestra lista de documentos eliminados.<br>- Muestra fecha de eliminación y usuario.<br>- Muestra acta de eliminación asociada.<br>- Permite buscar en papelera.<br>- Muestra tiempo restante antes de eliminación definitiva. | |
| Prototipo | Vista de papelera con tabla de documentos eliminados, filtros de búsqueda, enlaces a actas y contador de eliminación definitiva. | |
| **Criterio** | **Revisión** | |
| Independiente | La visualización de la papelera funciona sin depender de otros módulos. | |
| Negociable | Se pueden ajustar los campos visibles y el tiempo de retención. | |
| Valiosa | Permite auditar y recuperar documentos eliminados antes de su eliminación definitiva. | |
| Estimable | Se puede medir en esfuerzo de desarrollo y pruebas de visualización. | |
| Pequeña | Implementable en un sprint con pruebas funcionales. | |
| Testeable | Validable eliminando documentos y verificando su aparición en la papelera con metadatos y acta. | |

---

# HU022 Restaurar Documento

| HU022 | Restaurar Documento | Responsable |
|-------|----------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como super administrador, quiero restaurar un documento de la papelera para recuperar información eliminada por error. | |
| Criterios de aceptación | - Permite seleccionar documento a restaurar.<br>- Restaura a su ubicación original.<br>- Mantiene metadatos originales.<br>- Registra la restauración.<br>- Genera acta de restauración. | |
| Prototipo | Vista de papelera con opción de restaurar, confirmación, recuperación automática y generación de acta. | |
| **Criterio** | **Revisión** | |
| Independiente | La restauración funciona sin depender de otros módulos. | |
| Negociable | Se pueden ajustar los campos del acta o reglas de restauración. | |
| Valiosa | Permite recuperar documentos eliminados por error sin pérdida de trazabilidad. | |
| Estimable | Se puede medir en esfuerzo de desarrollo y pruebas de restauración. | |
| Pequeña | Implementable en un sprint con pruebas funcionales. | |
| Testeable | Validable restaurando documentos y verificando ubicación, metadatos y acta generada. | |

---

# HU023 Eliminación Definitiva

| HU023 | Eliminación Definitiva | Responsable |
|-------|-------------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como sistema, quiero eliminar definitivamente documentos después de X días en papelera para liberar espacio y cumplir políticas de retención. | |
| Criterios de aceptación | - Elimina documentos después de 30 días en papelera.<br>- Mantiene el acta de eliminación.<br>- Envía notificación antes de eliminar.<br>- Permite eliminación manual inmediata.<br>- No permite recuperación después de eliminación definitiva. | |
| Prototipo | Configuración de retención automática, notificación previa, opción de eliminación manual y registro de acta persistente. | |
| **Criterio** | **Revisión** | |
| Independiente | La eliminación definitiva se ejecuta automáticamente sin intervención del usuario. | |
| Negociable | Se puede ajustar el plazo de retención según políticas institucionales. | |
| Valiosa | Libera espacio y garantiza cumplimiento normativo en gestión documental. | |
| Estimable | Se puede medir en esfuerzo de desarrollo y pruebas de automatización. | |
| Pequeña | Implementable en un sprint con pruebas funcionales. | |
| Testeable | Validable simulando vencimiento de plazo y verificando eliminación, notificación y persistencia del acta. | |

---

# HU024 Generar Acta de Eliminación

| HU024 | Generar Acta de Eliminación | Responsable |
|-------|------------------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como sistema, quiero generar automáticamente un acta cuando se elimina un documento para mantener registro legal de las eliminaciones. | |
| Criterios de aceptación | - Genera acta en formato PDF.<br>- Incluye: radicado único, fecha y hora.<br>- Incluye: ID del documento, nombre, páginas.<br>- Incluye: código de ley, motivo de eliminación.<br>- Incluye: usuario que eliminó.<br>- Asigna numeración oficial correlativa.<br>- Firma digital o hash del acta. | |
| Prototipo | Documento PDF generado automáticamente con estructura legal, campos obligatorios, firma digital y registro en historial. | |
| **Criterio** | **Revisión** | |
| Independiente | La generación del acta se ejecuta automáticamente al eliminar un documento. | |
| Negociable | Se pueden ajustar los campos del acta según normativa institucional. | |
| Valiosa | Garantiza trazabilidad legal y cumplimiento normativo en procesos de eliminación. | |
| Estimable | Se puede medir en esfuerzo de desarrollo y pruebas de generación documental. | |
| Pequeña | Implementable en un sprint con pruebas funcionales. | |
| Testeable | Validable eliminando documentos y verificando la generación, contenido y firma del acta. | |

---

# HU025 Visualizar Historial de Actas

| HU025 | Visualizar Historial de Actas | Responsable |
|-------|-------------------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como super administrador, quiero consultar el historial de todas las actas generadas para auditar y revisar acciones realizadas en el sistema. | |
| Criterios de aceptación | - Lista todas las actas generadas.<br>- Filtra por tipo (eliminación, vencimiento, etc.).<br>- Filtra por rango de fechas.<br>- Permite descargar actas individuales.<br>- Muestra resumen de cada acta. | |
| Prototipo | Vista de historial con tabla de actas, filtros dinámicos, opción de descarga y panel de resumen. | |
| **Criterio** | **Revisión** | |
| Independiente | La visualización del historial funciona sin depender de otros módulos. | |
| Negociable | Se pueden ajustar los filtros disponibles y el formato del resumen. | |
| Valiosa | Permite auditar acciones del sistema y mantener trazabilidad legal. | |
| Estimable | Se puede medir en esfuerzo de desarrollo y pruebas de consulta. | |
| Pequeña | Implementable en un sprint con pruebas funcionales. | |
| Testeable | Validable generando actas y verificando su aparición, filtrado, resumen y descarga. | |

---

# HU026 Generar Reportes Estadísticos

| HU026 | Generar Reportes Estadísticos | Responsable |
|-------|-------------------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como super administrador, quiero generar reportes estadísticos del sistema para analizar el uso y cumplimiento de plazos. | |
| Criterios de aceptación | - Reportes de documentos por período.<br>- Reportes de documentos por serie/subserie.<br>- Reportes de documentos por usuario.<br>- Reportes de cumplimiento de plazos.<br>- Gráficos visuales.<br>- Exporta a PDF o Excel. | |
| Prototipo | Panel de reportes con filtros dinámicos, visualización gráfica, exportación en formatos PDF/Excel y agrupación por criterios. | |
| **Criterio** | **Revisión** | |
| Independiente | La generación de reportes funciona sin depender de otros módulos. | |
| Negociable | Se pueden ajustar los tipos de reportes y formatos de exportación. | |
| Valiosa | Permite auditar el sistema, evaluar el uso y verificar cumplimiento normativo. | |
| Estimable | Se puede medir en esfuerzo de desarrollo y pruebas de visualización y exportación. | |
| Pequeña | Implementable en un sprint con pruebas funcionales. | |
| Testeable | Validable generando reportes con distintos filtros y verificando gráficos, exportación y agrupación. | |

---

# HU027 Notificaciones de Plazos Próximos a Vencer

| HU027 | Notificaciones de Plazos Próximos a Vencer | Responsable |
|-------|---------------------------------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como usuario, quiero recibir notificaciones cuando se acerque el vencimiento de un plazo para cargar mis documentos a tiempo. | |
| Criterios de aceptación | - Notifica 7 días antes del vencimiento.<br>- Notifica 3 días antes del vencimiento.<br>- Notifica 1 día antes del vencimiento.<br>- Muestra notificación en el sistema.<br>- Envía correo electrónico (opcional). | |
| Prototipo | Panel de alertas con notificaciones programadas, visualización en el sistema y configuración de envío por correo. | |
| **Criterio** | **Revisión** | |
| Independiente | Las notificaciones funcionan sin depender de otros módulos. | |
| Negociable | Se pueden ajustar los días de aviso y el canal de notificación. | |
| Valiosa | Ayuda al usuario a cumplir plazos y evitar sanciones por retraso. | |
| Estimable | Se puede medir en esfuerzo de desarrollo y pruebas de programación de alertas. | |
| Pequeña | Implementable en un sprint con pruebas funcionales. | |
| Testeable | Validable simulando vencimientos y verificando alertas en sistema y correo. | |

---

# HU028 Notificaciones de Carga Exitosa

| HU028 | Notificaciones de Carga Exitosa | Responsable |
|-------|----------------------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como usuario, quiero recibir confirmación cuando mis documentos se carguen correctamente para tener certeza de que la entrega fue exitosa. | |
| Criterios de aceptación | - Notifica inmediatamente después de la carga.<br>- Muestra resumen de documentos cargados.<br>- Incluye hash/ID asignado.<br>- Permite descargar comprobante. | |
| Prototipo | Panel de confirmación con resumen de carga, hash/ID visible, botón de descarga de comprobante y alerta en sistema. | |
| **Criterio** | **Revisión** | |
| Independiente | La notificación se genera automáticamente tras la carga sin depender de otros módulos. | |
| Negociable | Se puede ajustar el formato del comprobante o el canal de notificación. | |
| Valiosa | Brinda certeza al usuario sobre la entrega exitosa de sus documentos. | |
| Estimable | Se puede medir en esfuerzo de desarrollo y pruebas de confirmación. | |
| Pequeña | Implementable en un sprint con pruebas funcionales. | |
| Testeable | Validable cargando documentos y verificando notificación, resumen, hash y comprobante. | |

---

# GRUPO 2

# HU001 Ingesta automática desde Aplicativo 1

| HU001 | Ingesta automática desde Aplicativo 1 | Responsable |
|-------|----------------------------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como super administrador, quiero que el sistema reciba automáticamente archivos y metadatos desde el Aplicativo 1, para evitar la carga manual y garantizar la integridad de la información. | |
| Criterios de aceptación | - El sistema recibe archivos PDF y metadatos vía API/webhook.<br>- Respuesta con 201 Created y ID/hash generado.<br>- Rechazo de archivos no válidos con registro de error.<br>- Generación automática de hash único.<br>- Registro en auditoría de cada ingesta. | |
| Prototipo | Configuración de integración y vista de notificaciones. | |
| **Criterio** | **Revisión** | |
| Independiente | La ingesta puede ejecutarse de manera autónoma desde el Aplicativo 1. | |
| Negociable | Se pueden ajustar formatos y validaciones según la integración. | |
| Valiosa | Ahorra tiempo y garantiza integridad en la información recibida. | |
| Estimable | Se puede medir en tiempos de desarrollo y pruebas de API. | |
| Pequeña | Se puede implementar en un sprint con pruebas unitarias. | |
| Testeable | Se valida con pruebas de envío y recepción de archivos. | |

---

## HU002 Clasificación por series y subseries

| HU002 | Clasificación por series y subseries | Responsable |
|-------|----------------------------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como usuario con permisos, quiero asignar series y subseries a documentos, para mantener el orden archivístico. | |
| Criterios de aceptación | - Asignación automática según reglas predefinidas.<br>- Reasignación manual validada.<br>- Registro en auditoría. | |
| Prototipo | Interfaz de selección de serie/subserie en ficha del documento. | |
| **Criterio** | **Revisión** | |
| Independiente | Funciona sin depender de otros módulos. | |
| Negociable | Se pueden cambiar reglas de clasificación. | |
| Valiosa | Mantiene el orden documental. | |
| Estimable | Medible en complejidad de reglas y validaciones. | |
| Pequeña | Implementable en un sprint. | |
| Testeable | Validable con pruebas de asignación automática y manual. | |

---

## HU003 Conversión a PDF/A

| HU003 | Conversión a PDF/A | Responsable |
|-------|----------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como administrador, quiero que los documentos se conviertan automáticamente a PDF/A para garantizar su preservación. | |
| Criterios de aceptación | - Conversión en ≤ 5 s para archivos ≤ 10 MB.<br>- Opción de conservar original.<br>- Registro del estado de conversión. | |
| Prototipo | Panel de conversión con estado y logs. | |
| **Criterio** | **Revisión** | |
| Independiente | La conversión puede ejecutarse sin afectar otros módulos. | |
| Negociable | Se pueden ajustar parámetros de conversión. | |
| Valiosa | Garantiza preservación documental. | |
| Estimable | Medible en tiempo de desarrollo de motor de conversión. | |
| Pequeña | Acotada a proceso puntual. | |
| Testeable | Validable con pruebas de distintos formatos y tamaños. | |

---

## HU004 Actas de eliminación

| HU004 | Acta de eliminación | Responsable |
|-------|---------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como usuario autorizado, quiero que al eliminar un documento se genere automáticamente un acta con metadatos legales. | |
| Criterios de aceptación | - Acta con fecha, ID, hash, nombre, páginas, código normativo, usuario y motivo.<br>- Guardada como PDF y vinculada en BD.<br>- Accesible desde la auditoría. | |
| Prototipo | Vista de acta PDF generada. | |
| **Criterio** | **Revisión** | |
| Independiente | Puede funcionar sin depender de otras funciones. | |
| Negociable | Se puede ajustar formato del acta. | |
| Valiosa | Asegura cumplimiento legal. | |
| Estimable | Medible en esfuerzo de integración con BD. | |
| Pequeña | Limitada a un flujo específico. | |
| Testeable | Validable generando y revisando actas de prueba. | |

---

## HU005 Acta consolidada por plazo

| HU005 | Acta consolidada por plazo | Responsable |
|-------|----------------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como administrador, quiero que al vencer un plazo se genere un acta consolidada con todos los documentos entregados. | |
| Criterios de aceptación | - Acta incluye metadatos de todos los documentos del periodo.<br>- Notificación a responsables.<br>- Acta almacenada en repositorio. | |
| Prototipo | Vista previa del acta consolidada. | |
| **Criterio** | **Revisión** | |
| Independiente | Funciona de forma autónoma. | |
| Negociable | Se puede ajustar estructura del acta. | |
| Valiosa | Garantiza control documental. | |
| Estimable | Medible en tareas de desarrollo. | |
| Pequeña | Implementable en sprint corto. | |
| Testeable | Validable con pruebas de periodos simulados. | |

---

## HU006 Búsqueda avanzada

| HU006 | Búsqueda avanzada | Responsable |
|-------|-------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como usuario, quiero buscar documentos por series, subseries, ficha, fechas y texto para encontrar información rápidamente. | |
| Criterios de aceptación | - Permite combinar filtros múltiples.<br>- Resultados en ≤ 2 segundos con hasta 1 millón de documentos.<br>- Opción de guardar búsquedas favoritas. | |
| Prototipo | Barra de búsqueda con filtros desplegables. | |
| **Criterio** | **Revisión** | |
| Independiente | Puede implementarse sin otros módulos. | |
| Negociable | Se pueden ajustar filtros y visualización. | |
| Valiosa | Ahorra tiempo de consulta. | |
| Estimable | Medible en carga de datos y tiempos de respuesta. | |
| Pequeña | Acotada a motor de búsqueda. | |
| Testeable | Validable con búsquedas de prueba. | |

---

## HU007 Descarga masiva

| HU007 | Descarga masiva | Responsable |
|-------|-----------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como usuario, quiero descargar múltiples documentos en un solo archivo para optimizar tiempo. | |
| Criterios de aceptación | - Descarga en formato ZIP con PDF/A.<br>- Mantener estructura de carpetas.<br>- Registro en auditoría. | |
| Prototipo | Selección múltiple y botón de descarga. | |
| **Criterio** | **Revisión** | |
| Independiente | Puede ejecutarse sin afectar otras funciones. | |
| Negociable | Se pueden ajustar formatos de exportación. | |
| Valiosa | Optimiza tiempo de descarga. | |
| Estimable | Medible en esfuerzo de integración. | |
| Pequeña | Acotada a descarga puntual. | |
| Testeable | Validable con descargas simuladas. | |

---

## HU008 Redirigir Actas de eliminación

| HU008 | Redirigir Actas de eliminación | Responsable |
|-------|----------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como usuario, quiero mover y restaurar las actas manteniendo trazabilidad. | |
| Criterios de aceptación | - Restaurar con metadatos originales. | |
| Prototipo | Carpeta de eliminación con opciones. | |
| **Criterio** | **Revisión** | |
| Independiente | Opera de forma autónoma. | |
| Negociable | Se puede ajustar el tiempo de retención. | |
| Valiosa | Mantiene trazabilidad documental. | |
| Estimable | Medible en tiempos de implementación. | |
| Pequeña | Se puede implementar en sprint corto. | |
| Testeable | Validable moviendo, restaurando y eliminando documentos. | |

---

## HU009 Auditoría

| HU009 | Auditoría | Responsable |
|-------|-----------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como administrador, quiero ver un registro detallado de todas las acciones realizadas en el sistema para asegurar trazabilidad. | |
| Criterios de aceptación | - Registro de creación, actualización, eliminación, descargas y búsquedas.<br>- Filtros por usuario, fecha, acción.<br>- Exportar a CSV/PDF. | |
| Prototipo | Pantalla de auditoría con tabla y filtros. | |
| **Criterio** | **Revisión** | |
| Independiente | Puede operar sin depender de otros módulos. | |
| Negociable | Se pueden definir más criterios de auditoría. | |
| Valiosa | Asegura trazabilidad de acciones. | |
| Estimable | Medible en tiempos de desarrollo y pruebas. | |
| Pequeña | Implementable en sprint acotado. | |
| Testeable | Validable con pruebas de logs. | |

---

## HU010 Administrador principal

| HU010 | Administrador principal | Responsable |
|-------|-----------------------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como administrador principal, quiero crear, editar y eliminar usuarios y asignarles roles para controlar el acceso. | |
| Criterios de aceptación | - Crear usuarios con datos básicos y rol.<br>- Editar y eliminar usuarios.<br>- Asignar permisos según rol. | |
| Prototipo | Pantalla de administrador principal de usuarios con tabla y formulario. | |
| **Criterio** | **Revisión** | |
| Independiente | Funciona sin depender de otros módulos. | |
| Negociable | Se puede ajustar número y tipo de roles. | |
| Valiosa | Permite control de accesos. | |
| Estimable | Medible en esfuerzo de desarrollo. | |
| Pequeña | Implementable en sprint acotado. | |
| Testeable | Validable creando, editando y eliminando usuarios. | |

---

## HU011 Gestión avanzada de usuarios

| HU011 | Gestión avanzada de usuarios | Responsable |
|-------|------------------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como administrador con privilegios avanzados, quiero poder consultar, auditar y administrar el estado de los usuarios, para garantizar la seguridad y trazabilidad del sistema. | |
| Criterios de aceptación | - Consultar lista completa de usuarios con filtros avanzados (rol, estado, fecha de creación).<br>- Registrar en auditoría cada acción realizada sobre usuarios (creación, edición, eliminación, acceso).<br>- Suspender o reactivar usuarios según necesidad.<br>- Generar reportes descargables de gestión de usuarios.<br>- Garantizar seguridad y privacidad en la manipulación de datos. | |
| Prototipo | Pantalla de gestión avanzada con tabla, buscador, filtros, auditoría y opción de exportar datos. | |
| **Criterio** | **Revisión** | |
| Independiente | Puede funcionar sin depender de otros módulos, pero se integra con la administración general. | |
| Negociable | Se pueden ajustar filtros y reportes según necesidades de auditoría. | |
| Valiosa | Brinda seguridad, control y trazabilidad al sistema. | |
| Estimable | Medible en esfuerzo de desarrollo e integración con auditoría. | |
| Pequeña | Se puede dividir en tareas (consultar, filtrar, auditar, exportar). | |
| Testeable | Validable mediante pruebas de auditoría, exportación y manipulación de usuarios en distintos escenarios. | |

---

## HU012 Usuario

| HU012 | Usuario | Responsable |
|-------|--------------------------------|-------------|
| Elemento | Descripción | Genesis Navas |
| Usuario | Como usuario autorizado, quiero poder cargar documentos e información al sistema, para que se integren al repositorio y queden disponibles en los procesos de gestión documental. | |
| Criterios de aceptación | - Subir documentos en formatos permitidos (PDF).<br>- Validar tamaño máximo de archivo antes de subirlo.<br>- Asociar la información cargada a un radicado o categoría.<br>- Mostrar confirmación de carga exitosa.<br>- Permitir edición de metadatos del documento (título, descripción, etiquetas).<br>- Garantizar trazabilidad registrando qué usuario subió cada documento y cuándo. | |
| Prototipo | Pantalla de carga de documentos con formulario para metadatos, barra de progreso y notificación de éxito/error. | |
| **Criterio** | **Revisión** | |
| Independiente | Funciona de forma autónoma, pero se integra con el módulo de radicados y repositorio documental. | |
| Negociable | Se pueden ajustar los formatos soportados y metadatos requeridos. | |
| Valiosa | Asegura que la información de los usuarios esté centralizada y accesible. | |
| Estimable | Medible en esfuerzo de desarrollo considerando validación de archivos y seguridad. | |
| Pequeña | Puede dividirse en tareas (carga, validación, metadatos, trazabilidad). | |
| Testeable | Validable subiendo distintos documentos y verificando trazabilidad y disponibilidad. | |

---
