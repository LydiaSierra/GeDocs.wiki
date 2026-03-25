# Casos de uso principales 

Los siguientes casos de uso representan las interacciones más relevantes entre los actores del sistema y sus funcionalidades, alineados con las historias de usuario HU001–HU013:

## Administrador

- Gestión de Identidad: Registrar, autenticar usuarios y recuperar contraseñas (HU001).

- Control de Acceso: Administrar usuarios, roles y permisos granulares con auditoría (HU002).

- Configuración Normativa: Definir la jerarquía de Series y Subseries Documentales (HU003).

- Arquitectura de Información: Gestionar la estructura de carpetas tipo Google Drive y asignarles plazos de entrega (HU004, HU006).

- Gestión de Grupos: Administrar fichas y asociar documentos a grupos específicos (HU011).

- Mantenimiento: Gestionar la papelera, restaurar archivos y consultar (HU010, HU012).

## Usuario Estándar (Aprendiz Y Instructor)

- Operaciones de Carga: Subir documentos con validación de hash, metadatos y conversión automática a PDF/A (HU005).

- Localización de Información: Realizar búsquedas avanzadas con filtros por serie, fecha o ficha (HU008).

- Gestión de Archivos: Organizar documentos en carpetas y realizar descargas en ZIP (HU004, HU009).

- Seguimiento: Recibir notificaciones automáticas de vencimientos y carga exitosa (HU013).


# Flujos del sistema

Los flujos describen paso a paso cómo interactúan los actores con el sistema en los procesos clave:

## Configuración de la Estructura Documental (HU003, HU004)

- El Super Administrador define las Series y Subseries según la normativa ISO 15489.

- Se crea la estructura de carpetas heredando o asignando estas series.

- Se establecen los plazos de entrega y alertas para carpetas específicas. 

## Carga y Preservación Digital (HU005, HU007)

- El Usuario carga archivos PDF.

- El sistema valida que no sea un duplicado mediante Hash SHA-256.

- Se ejecuta un proceso asíncrono que convierte el archivo a PDF/A para preservación a largo plazo.

- El sistema genera automáticamente un Acta con Radicado Único.  

## Búsqueda y Recuperación Masiva (HU008, HU009)

- El Usuario aplica filtros combinados (Ficha + Serie + Rango de fechas).

- El sistema resalta los términos encontrados en los resultados.

- El usuario selecciona múltiples documentos o carpetas completas.

- El sistema genera un archivo ZIP manteniendo la estructura jerárquica original para la descarga.  

## Trazabilidad y Seguridad (HU010, HU012)

- Al eliminar un documento, este pasa a una Papelera.

- El sistema dispara alertas automáticas ante acciones.


