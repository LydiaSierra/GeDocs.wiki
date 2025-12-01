# Herramientas

### Desarrollo y programación
- **Visual Studio Code** – Editor principal para frontend y backend.  
- **GitHub** – Control de versiones y repositorios.  
- **Laravel** – Framework backend para gestión de usuarios, roles y PQRS.  
- **React + Tailwind CSS** – Frontend modular y responsive.  
- **MySQL** – Base de datos relacional para usuarios, documentos y auditorías.  
  
### Gestión documental
- **Conversión PDF/A** – Preservación digital de documentos.   

### Monitoreo y despliegue
- **GitHub** – Automatización de pruebas y despliegues.   

### Documentación y colaboración
- **Wiki del proyecto** – Centralización de historias de usuario, arquitectura y normativas.  
- **Diagramas UML** – Casos de uso, componentes y modelo entidad-relación.  
- **Glosario técnico** – Definiciones clave para usuarios y desarrolladores.  

# ¿Qué se monitorea y por qué?

### Seguridad
- **Intentos de inicio de sesión**: detectar accesos fallidos o sospechosos.  
- **Roles y permisos**: verificar que no existan accesos indebidos.  
- **Auditoría de acciones**: registrar creación, eliminación, restauración y archivo de documentos.  
- **Por qué**: asegura cumplimiento normativo, trazabilidad y protección contra accesos no autorizados.

### Rendimiento
- **Tiempo de respuesta de consultas**: medir velocidad en búsquedas y filtros.  
- **Carga de documentos**: validar que la conversión PDF/A y subida masiva no generen cuellos de botella.  
- **Uso de CPU, memoria y disco**: identificar sobrecargas en el servidor.  
- **Por qué**: garantiza que el sistema sea ágil y escalable, incluso con grandes volúmenes de documentos.

### Disponibilidad
- **Estado de servicios críticos**: autenticación, PQRS, notificaciones, repositorio de archivos.  
- **Uptime del servidor**: porcentaje de tiempo activo sin interrupciones.  
- **Backups y restauraciones**: verificar que las copias de seguridad se ejecuten correctamente.  
- **Por qué**: asegura continuidad del servicio y acceso permanente a la información.

### Experiencia de usuario
- **Errores en frontend**: fallos en formularios, validaciones o navegación.  
- **Latencia en notificaciones**: medir retrasos en alertas y correos.  
- **Por qué**: mejora la satisfacción del usuario y reduce incidencias operativas.


# Ejemplos de software o criticas

### Ejemplos relevantes
- **Alfresco** – Plataforma open source orientada a la gestión documental empresarial, con fuerte integración en flujos de trabajo.  
- **DocuWare** – Software comercial especializado en automatización de procesos y cumplimiento normativo.  
- **Microsoft SharePoint** – Popular en entornos corporativos, combina colaboración, gestión documental y control de versiones.  
- **OpenKM** – Solución libre y flexible, adaptable a distintos sectores.  
- **ORFEO** – Sistema de gestión documental de código abierto usado en entidades públicas de Colombia, alineado con la Ley 594 de 2000.  
- **Sertisoft PQRS** – Software especializado en la gestión de peticiones, quejas, reclamos y sugerencias, con trazabilidad completa.  

### Críticas y problemas comunes
- **Falta de centralización**: documentos dispersos en múltiples sistemas o carpetas físicas generan pérdida de información.  
- **Resistencia al cambio**: usuarios acostumbrados a procesos manuales o sistemas antiguos rechazan nuevas plataformas.  
- **Problemas de rendimiento**: cargas masivas de documentos o búsquedas complejas ralentizan el sistema.  
- **Cumplimiento normativo**: dificultad para adaptarse a leyes y estándares en constante evolución.  
- **Errores de implementación**: falta de objetivos claros y mala planificación llevan a un uso ineficiente.  

### Conclusión
Los ejemplos muestran que existen soluciones maduras y probadas, pero las críticas evidencian que el éxito depende de una implementación bien planificada, capacitación de usuarios y alineación normativa.
