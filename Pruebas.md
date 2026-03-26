# Tipos de pruebas realizadas y herramientas usadas

-  Pruebas Funcionales de Caja Negra — Funcionales (P-01 - P-12)

   - Carga de archivos
   - Integración PQRs
   - Consultas
   - UX / interfaz

- Pruebas Unitarias de Caja Blanca — Backend (PU-01 - PU-48) PEST

  - Controladores
  - Validaciones
  - Roles
  - Generación PDF
  - Índice electrónico
  - Seguridad

- Pruebas Unitarias de Caja Blanca — Frontend (PF-01 - PF-14) VITE

  - Formularios
  - Renderizado UI
  - Estados visuales
  - Restricciones por rol
  - Componentes compartidos

# Plan de Pruebas - Gestión Documental (GeDocs)



Este plan detalla las pruebas necesarias para validar las funcionalidades de radicación consecutiva, generación de hashes SHA256 y visualización de metadatos en el sistema GeDocs.

---

# Pruebas de Caja Negra — Funcionales

## 1. Módulo de Carga de Archivos (Explorer)

 ID | Caso de Prueba | pasos | Resultado Esperado 
---|---|---|---
 **P-01** | Subida de un archivo | 1. Ir al Explorador.<br>2. Seleccionar una carpeta.<br>3. Subir un archivo PDF. | El archivo se sube correctamente. El botón "Subiendo..." se desbloquea tras finalizar. 
 **P-02** | Generación de Consecutivo | 1. Subir un archivo en una ficha.<br>2. Observar el código `file_code`. | El código debe ser `001` (o el siguiente al último archivo existente). 
 **P-03** | Generación de Hash | 1. Subir un archivo.<br>2. Verificar el campo "Hash". | Debe mostrarse un hash SHA256 (truncado en la UI) y completo al pasar el ratón. 
 **P-04** | Formato de Nombre | 1. Subir un archivo `documento.pdf`. | El nombre en el explorador debe ser similar a `2026-Ex-001-008-a1b2c3d4e5-documento`. 

---

## 2. Integración con PQRs

 ID | Caso de Prueba | pasos | Resultado Esperado 
---|---|---|---
 **P-05** | Respuesta a PQR con Guardado | 1. Responder a una PQR.<br>2. Marcar carpeta de destino.<br>3. Finalizar respuesta. | Se genera un registro [File](file:///c:/Users/julio/Documents/GitHub/GeDocs/resources/js/Components/ArchiveExplorer/FileExplorer.jsx#10-131) con el código de Radicado de la PQR como `file_code`. 
 **P-06** | Continuidad de Secuencia | 1. Enviar PQR (Radicado `007`).<br>2. Subir un archivo nuevo manualmente. | El archivo nuevo debe obtener el código `008`. 

---

## 3. Visualización y Consultas

 ID | Caso de Prueba | pasos | Resultado Esperado 
---|---|---|---
 **P-07** | Vista de Lista (List View) | 1. Cambiar explorador a vista de lista. | Los códigos `file_code` y los hashes `[a1b2c3d4]` deben ser visibles junto al nombre. 
 **P-08** | Índice Electrónico | 1. Ir a la pestaña "Índice Electrónico".<br>2. Seleccionar ficha y año. | La columna "Hash" debe mostrar el valor SHA256 del archivo y no su ruta física. 
 **P-09** | Filtros de Búsqueda | 1. Usar el buscador del explorador. | Los archivos deben ser filtrables por nombre y mostrar correctamente su metadatos de hash. 

---

## 4. Pruebas de Interfaz (UX)

 ID | Caso de Prueba | pasos | Resultado Esperado 
---|---|---|---
 **P-10** | Centrado Empty State | 1. Entrar en una carpeta vacía. | La imagen y el texto de "No hay archivos" deben estar perfectamente centrados en todas las pantallas. 
 **P-11** | Estado "Subiendo..." | 1. Realizar una subida.<br>2. Cerrar el modal.<br>3. Intentar subir otra vez. | El botón "Subir" debe volver a estar habilitado y no quedarse pegado en "Subiendo...". 
 **P-12** | Scroll de Tablas | 1. Cargar una ficha con >20 archivos. | El encabezado de la tabla de índice electrónico debe quedarse pegado al hacer scroll (Sticky header). 

# Pruebas de Caja Blanca — Backend

## 1- Usuario Administrador (Admin)

### Archivo: ArchiveTest.php


ID | Caso de Prueba | Datos de Entrada | Resultado Esperado
-- | -- | -- | --
PU-01 | Listar PQRS archivadas | query param archived=true | El administrador puede listar todas las PQRS archivadas sin restricción.
PU-02 | Desarchivar PQR | PATCH payload archived=false | La PQR cambia correctamente a estado no archivado.


### Archivo: DashboardTest.php

ID | Caso de Prueba | Datos de Entrada | Resultado Esperado
-- | -- | -- | --
PU-03 | Listar todas las PQRS | GET /api/pqrs | Se muestran todas las PQRS registradas.
PU-04 | Ver hilo detallado | id de PQR | Se visualiza correctamente el historial completo.
PU-05 | Responder PQR y generar PDF | payload respuesta + datos PDF | Se finaliza la PQR y se genera el PDF en el explorador.

### Archivo: DependenceTest.php

ID | Caso de Prueba | Datos de Entrada | Resultado Esperado
-- | -- | -- | --
PU-06 | Crear dependencia | name, sheet_number_id, folder_code | Se crea dependencia y carpetas automáticamente.
PU-07 | Evitar nombre duplicado | name duplicado | El sistema bloquea la creación.
PU-08 | Actualizar dependencia | nuevo nombre | Se actualiza correctamente.
PU-09 | Bloquear renombrar Ventanilla Única | nombre restringido | Operación rechazada.

### Archivo: LoginTest.php

ID | Caso de Prueba | Datos de Entrada | Resultado Esperado
-- | -- | -- | --
PU-10 | Login exitoso | email, password válidos | Acceso concedido.
PU-11 | Password inválido | credenciales incorrectas | Autenticación rechazada.
PU-12 | Email inexistente | email inválido | Acceso denegado.
PU-13 | Campos obligatorios | email/password vacíos | Validación requerida activada.

### Archivo: NotificationsTest.php

ID | Caso de Prueba | Datos de Entrada | Resultado Esperado
-- | -- | -- | --
PU-14 | Filtrar notificaciones | filtro unread/read | Notificaciones filtradas correctamente.
PU-15 | Actualizar estado usuario | id + estado válido | Estado actualizado.
PU-16 | Estado inválido | estado incorrecto | Operación rechazada.

### Archivo: SheetModuleTest.php

ID | Caso de Prueba | Datos de Entrada | Resultado Esperado
-- | -- | -- | --
PU-17 | Bloquear acciones no admin | usuario no admin | Acceso denegado.
PU-18 | Crear ficha | number | Se crean dependencias automáticamente.
PU-19 | Evitar ficha duplicada | number duplicado | Creación bloqueada.
PU-20 | Editar ficha | number, state | Actualización correcta.

### Archivo: UserProfileTest.php

ID | Caso de Prueba | Datos de Entrada | Resultado Esperado
-- | -- | -- | --
PU-21 | Actualizar perfil | name, email | Datos actualizados.
PU-22 | Eliminar cuenta | password correcto | Cuenta eliminada correctamente.

## 2- Usuario Aprendiz (Apprentice)

### Archivo: LoginTest.php

ID | Caso de Prueba | Datos de Entrada | Resultado Esperado
-- | -- | -- | --
PU-23 | Login aprobado | usuario approved | Acceso permitido.
PU-24 | Login pendiente | status pending | Acceso bloqueado.
PU-25 | Password inválido | credenciales incorrectas | Autenticación fallida.
PU-26 | Email inexistente | email inválido | Acceso denegado.

### Archivo: RegistrationTest.php

ID | Caso de Prueba | Datos de Entrada | Resultado Esperado
-- | -- | -- | --
PU-27 | Registro aprendiz | datos válidos | Usuario queda en estado pending.
PU-28 | Notificación a instructor | mismo payload | Instructor recibe notificación.

### Archivo: SentTest.php

| ID | Caso de Prueba | Resultado Esperado |
|---|---| -- 
| PU-29 | Ver PQRS archivadas propias | Solo visualiza su dependencia. 
| PU-30 | Restricción de otras dependencias | No visualiza PQRS externas. 

## 3- Usuario Instructor

### Archivo: LoginTest.php

 ID | Caso de Prueba | Resultado Esperado 
---|---|--
 PU-31 | Login aprobado | Acceso permitido. 
 PU-32 | Login pendiente | Acceso bloqueado. 

### Archivo: NotificationsTest.php

 ID | Caso de Prueba | Resultado Esperado 
---|---|--
 PU-33 | Filtrar notificaciones | Correcto filtrado. 
 PU-34 | Actualizar estado aprendiz | Estado actualizado. 
 PU-35 | Estado inválido | Operación rechazada. 

## 4- Pruebas Compartidas Backend

### Archivo: CreatePqrsdTest.php

 ID | Caso de Prueba | Resultado Esperado 
---|---|--
 PU-36 | Validar campos requeridos | Validación activa. 
 PU-37 | Ficha inactiva | Creación bloqueada. 
 PU-38 | Validar archivos adjuntos | Tipo y tamaño controlados. 
 PU-39 | Crear PQR válida | Registro exitoso. 

### Archivo: ElectronicIndexTest.php

 ID | Caso de Prueba | Resultado Esperado 
---|---
 PU-40 | Crear carpeta anual automática | Carpeta creada correctamente. 
 PU-41 | Listar archivos por año | Archivos retornados correctamente. 

### Archivo: ExplorerPdfTest.php

 ID | Caso de Prueba | Resultado Esperado 
---|---|--
 PU-42 | Generar PDF | Documento almacenado correctamente. 
 PU-43 | Asociar tipo documento | Nombre final correcto. 
 PU-44 | Restricción aprendiz | Generación bloqueada. 

### Archivo: ExcelGenerateTest.php

 ID | Caso de Prueba | Resultado Esperado 
---|---|--
 PU-45 | Obtener PQRS recibidas | Datos correctos. 
 PU-46 | Mapear PQRS enviadas | Campos correctos. 
 PU-47 | Manejo de fallos | Error controlado. 

### Archivo: UserManagementTest.php

 ID | Caso de Prueba | Resultado Esperado 
---|---|-- 
 PU-48 | Listar usuarios por rol | Permisos respetados. 


# Pruebas de Caja Blanca — Frontend

## 1- Autenticación

ID | Caso de Prueba | Resultado Esperado
-- | -- | --
PF-01 | Render formulario login | Campos visibles
PF-02 | Validación campos vacíos | Mensajes de error
PF-03 | Login exitoso | Solicitud POST enviada
PF-04 | Login inválido | Mensaje error mostrado

## 2- Dashboard

ID | Caso de Prueba | Resultado Esperado
-- | -- | --
PF-05 | Render dashboard | Componentes cargados
PF-06 | Carga de datos | Información visible
PF-07 | Restricción por rol | Menús ocultos

## 3- Explorer

ID | Caso de Prueba | Resultado Esperado
-- | -- | --
PF-08 | Navegar carpetas | Vista actualizada
PF-09 | Subida archivo UI | Estado “Subiendo…” visible
PF-10 | Mostrar hash | Hash renderizado correctamente
PF-11 | Empty state | Mensaje centrado

## 4- Componentes Compartidos

ID | Caso de Prueba | Resultado Esperado
-- | -- | --
PF-12 | Notificaciones | Lista renderizada
PF-13 | Índice electrónico | Tabla visible
PF-14 | Formularios | Validaciones activas

---

# Contexto del Proceso de Pruebas

## Contexto de Ejecución

El proceso de pruebas del sistema GeDocs fue realizado bajo un enfoque de aseguramiento de calidad (QA), combinando pruebas funcionales, unitarias y manuales.

Las pruebas fueron ejecutadas en un entorno controlado de desarrollo utilizando metodología iterativa y control de versiones mediante Git, permitiendo la identificación y corrección progresiva de incidencias antes del despliegue final.

El objetivo principal fue validar:

- Correcto funcionamiento del sistema documental.
- Integridad de los registros archivísticos.
- Cumplimiento de reglas de negocio.
- Experiencia de usuario y comportamiento visual.

---

## Pruebas Manuales

Durante la fase se realizaron revisiones manuales sobre los módulos principales del sistema, identificando incidencias relacionadas con:

- Ajustes visuales (UI/UX)
- Validaciones de formularios
- Comportamientos responsive
- Control de accesos por rol

Las incidencias detectadas fueron registradas, corregidas y verificadas nuevamente hasta lograr estabilidad funcional completa.

---

## Resultados

| Aspecto Evaluado | Resultado |
|---|---|
| Funcionalidad general | Aprobada |
| Validaciones de sistema | Correctas |
| Seguridad por roles | Verificada |
| Integración de módulos | Estable |
| Experiencia de usuario | Optimizada |

---


# Pruebas de Rendimiento y Accesibilidad

Estas pruebas corresponden a la evaluación no funcional del sistema GeDocs, enfocadas en medir el rendimiento, la optimización de recursos y la accesibilidad de la aplicación.

---

## Resultados de Rendimiento

Se identificaron los siguientes hallazgos:

- Tiempos altos de carga inicial (LCP).
- Bloqueo del hilo principal por ejecución prolongada de JavaScript.
- Uso de imágenes sin optimización.
- Carga de recursos innecesarios en la aplicación.
- Latencia en la respuesta del servidor.

---

## Resultados de Accesibilidad

Se detectaron oportunidades de mejora en:

- Imágenes sin atributos ALT.
- Elementos sin etiquetas (labels) en formularios.
- Bajo contraste en textos y botones.
- Componentes sin nombres accesibles.
---

## Módulos Evaluados

Las pruebas de rendimiento se aplicaron en los siguientes módulos del sistema:

- Login
- Registro
- Dashboard
- Explorer de archivos
- PQRSD
- Perfil de usuario
- Índice electrónico
- Dependencias
- Solicitudes

---

Las pruebas confirma que el sistema GeDocs cumple con los criterios funcionales y técnicos definidos, garantizando un comportamiento estable previo a su implementación final.

**Anexos:** La evidencia completa de ejecución de pruebas se encuentra documentada en los anexos PDF del  proyecto.
