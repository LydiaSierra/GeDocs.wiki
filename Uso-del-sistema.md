# Casos de uso principales 

Los siguientes casos de uso representan las interacciones más relevantes entre los actores del sistema y sus funcionalidades, alineados con las historias de usuario HU001–HU013:

## Administrador

- Gestión de Identidad: Registrar, autenticar usuarios y recuperar contraseñas (HU001).

- Control de Acceso: Administrar usuarios, roles y permisos granulares con auditoría (HU002).

- Configuración Normativa: Definir la jerarquía de Series y Subseries Documentales (HU003).

- Gobernanza y Plazos: Establecer fechas límite de entrega y supervisar la generación automática de actas con Radicados Únicos (HU006, HU007).

- Gestión de Grupos: Administrar fichas y asociar documentos a grupos específicos (HU011).

- Mantenimiento: Gestionar la papelera, restaurar archivos y consultar (HU010, HU012).

## Usuario Estándar (Aprendiz Y Instructor)

- Operaciones de Carga: Subir documentos con validación de hash, metadatos y conversión automática a PDF/A (HU005).

- Localización de Información: Realizar búsquedas avanzadas con filtros por serie, fecha o ficha (HU008).

- Gestión de Archivos: Organizar documentos en carpetas y realizar descargas en ZIP (HU004, HU009).

- Seguimiento: Recibir notificaciones automáticas de vencimientos y carga exitosa (HU013).


# Flujos del sistema

Los flujos describen paso a paso cómo interactúan los actores con el sistema en los procesos clave:

## Acceso, Seguridad y Recuperación (HU001)

- Autenticación: El usuario ingresa sus credenciales; el sistema valida la identidad y genera un token de sesión seguro.

- Recuperación de Cuenta: Ante el olvido de contraseña, el sistema envía un token temporal al correo registrado para permitir el cambio seguro.

## Gestión de Usuarios, Roles y Permisos (HU002)

- Administración de Perfiles: El Super Administrador crea o edita usuarios asignándoles una Dependencia y un Rol específico.

- Activación Selectiva: Desactivar usuarios sin perder su historial de acciones en el sistema.

- Sincronización de Permisos: Cualquier cambio en el rol del usuario se refleja inmediatamente en su panel de navegación y capacidades dentro de la plataforma.

## Configuración de la Estructura Documental (HU003, HU004)

- Definición Normativa: El Administrador crea las Series y Subseries, asignando códigos únicos y descripciones.

- Jerarquización de Carpetas: Se construye una estructura jerárquica tipo explorador de archivos donde las carpetas se vinculan a las series/subseries definidas.

- Herencia de Clasificación: Los documentos que se carguen en estas carpetas heredan automáticamente la clasificación y los permisos de acceso de la carpeta padre.

## Carga, Preservación y Radicación (HU005, HU007)

- Validación de Integridad: Al cargar un PDF, el sistema verifica que no sea un duplicado.

- Conversión Automática: Un asíncrono transforma el archivo original al formato de preservación a largo plazo PDF/A.

- Asignación de Radicado: Tras la carga exitosa, el sistema genera automáticamente un Acta con Radicado Único Correlativo, que sirve como evidencia legal del evento.

## Control de Plazos y Notificaciones (HU006, HU013)

- Establecimiento de Fechas: El Administrador asigna plazos de entrega a carpetas o fichas específicas.

- Alertas Preventivas: El motor de notificaciones dispara avisos automáticos al usuario día antes del vencimiento.

- Cierre de Ciclo: Al vencer el plazo, el sistema bloquea automáticamente la carga de nuevos archivos.

## Búsqueda, Filtros y Descarga Masiva (HU008, HU009)

- Consulta Avanzada: El usuario localiza información aplicando filtros combinados por ficha, serie, rango de fechas o contenido.

- Preservación de Jerarquía: La descarga masiva mantiene exactamente la misma estructura de carpetas definida en el sistema para facilitar el acceso.

## Gestión de Fichas y Grupos (HU011)

- Agrupación Logística: El administrador crea Fichas de Grupos, permitiendo que toda la documentación técnica y administrativa se asocie a este código identificador.


## Trazabilidad y Papelera (HU010, HU012)

- Ciclo de Eliminación: Los documentos eliminados se mueven a una Papelera.

- Restauración: El sistema permite recuperar el archivo con todos sus metadatos.