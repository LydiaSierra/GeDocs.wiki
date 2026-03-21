# Tipos de pruebas realizadas y herramientas usadas

Este plan corresponde principalmente a Pruebas Funcionales de Caja Negra.

Se dividen específicamente en tres categorías según lo que redactaste:

- Pruebas Funcionales (P-01 a P-04, P-07 a P-09): Validan que el sistema haga lo que debe (subir archivos, generar hashes y mostrar metadatos).
- Pruebas de Integración (P-05 y P-06): Verifican que el módulo de GeDocs se comunique correctamente con el sistema de PQRs.
- Pruebas de Interfaz y Usabilidad (P-10 a P-12): Aseguran que la experiencia visual (UX) sea correcta y los elementos estén en su sitio.



# Plan de Pruebas - Gestión Documental (GeDocs)

Este plan detalla las pruebas necesarias para validar las funcionalidades de radicación consecutiva, generación de hashes SHA256 y visualización de metadatos en el sistema GeDocs.

---

## 1. Módulo de Carga de Archivos (Explorer)

| ID | Caso de Prueba | pasos | Resultado Esperado |
|:---|:---|:---|:---|
| **P-01** | Subida de un archivo | 1. Ir al Explorador.<br>2. Seleccionar una carpeta.<br>3. Subir un archivo PDF. | El archivo se sube correctamente. El botón "Subiendo..." se desbloquea tras finalizar. |
| **P-02** | Generación de Consecutivo | 1. Subir un archivo en una ficha.<br>2. Observar el código `file_code`. | El código debe ser `001` (o el siguiente al último archivo existente). |
| **P-03** | Generación de Hash | 1. Subir un archivo.<br>2. Verificar el campo "Hash". | Debe mostrarse un hash SHA256 (truncado en la UI) y completo al pasar el ratón. |
| **P-04** | Formato de Nombre | 1. Subir un archivo `documento.pdf`. | El nombre en el explorador debe ser similar a `2026-Ex-001-008-a1b2c3d4e5-documento`. |

---

## 2. Integración con PQRs

| ID | Caso de Prueba | pasos | Resultado Esperado |
|:---|:---|:---|:---|
| **P-05** | Respuesta a PQR con Guardado | 1. Responder a una PQR.<br>2. Marcar carpeta de destino.<br>3. Finalizar respuesta. | Se genera un registro [File](file:///c:/Users/julio/Documents/GitHub/GeDocs/resources/js/Components/ArchiveExplorer/FileExplorer.jsx#10-131) con el código de Radicado de la PQR como `file_code`. |
| **P-06** | Continuidad de Secuencia | 1. Enviar PQR (Radicado `007`).<br>2. Subir un archivo nuevo manualmente. | El archivo nuevo debe obtener el código `008`. |

---

## 3. Visualización y Consultas

| ID | Caso de Prueba | pasos | Resultado Esperado |
|:---|:---|:---|:---|
| **P-07** | Vista de Lista (List View) | 1. Cambiar explorador a vista de lista. | Los códigos `file_code` y los hashes `[a1b2c3d4]` deben ser visibles junto al nombre. |
| **P-08** | Índice Electrónico | 1. Ir a la pestaña "Índice Electrónico".<br>2. Seleccionar ficha y año. | La columna "Hash" debe mostrar el valor SHA256 del archivo y no su ruta física. |
| **P-09** | Filtros de Búsqueda | 1. Usar el buscador del explorador. | Los archivos deben ser filtrables por nombre y mostrar correctamente su metadatos de hash. |

---

## 4. Pruebas de Interfaz (UX)

| ID | Caso de Prueba | pasos | Resultado Esperado |
|:---|:---|:---|:---|
| **P-10** | Centrado Empty State | 1. Entrar en una carpeta vacía. | La imagen y el texto de "No hay archivos" deben estar perfectamente centrados en todas las pantallas. |
| **P-11** | Estado "Subiendo..." | 1. Realizar una subida.<br>2. Cerrar el modal.<br>3. Intentar subir otra vez. | El botón "Subir" debe volver a estar habilitado y no quedarse pegado en "Subiendo...". |
| **P-12** | Scroll de Tablas | 1. Cargar una ficha con >20 archivos. | El encabezado de la tabla de índice electrónico debe quedarse pegado al hacer scroll (Sticky header). |