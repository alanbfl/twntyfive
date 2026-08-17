# Registro de Errores y Antipatrones (Memory)
Este archivo contiene la memoria técnica para mitigar la deuda y prevenir repetición de fallos sistémicos.

## Registro de Desviaciones (Self-Correction)

### [2026-08-17] Desviación 1: Generación de código en ubicaciones incorrectas
*   **Instrucción Fallida / Tarea:** Actualización de las reglas específicas para twntyfive.
*   **Causa Raíz:** El Orquestador asumió erróneamente que las reglas debían escribirse en el entorno global (`Project_Manager`) en lugar de aislar operativamente el proyecto, violando el principio de autonomía de empresas incubadas.
*   **Solución Aplicada:** Migración manual de la carpeta `.agents/` hacia `twntyfive/`.
*   **Lección Aprendida:** Toda empresa incubada/auditada debe tener inicializada su propia carpeta `.agents` y sus reglas locales desde el momento cero, sin depender del Workspace central.

### [2026-08-17] Desviación 2: Omisión de Infraestructura
*   **Instrucción Fallida / Tarea:** Creación de twntyfive como un ecosistema independiente.
*   **Causa Raíz:** Se omitió la clonación proactiva de los directorios `brain/` y `tools/`, limitando la capacidad del proyecto para tener memoria autónoma a largo plazo.
*   **Solución Aplicada:** Clonación e inicialización en Git de `brain/` y `tools/`.
*   **Lección Aprendida:** Al crear una nueva entidad, es mandatorio desplegar el ecosistema completo (`.agents`, `brain`, `tools`) y no solo los archivos de negocio.

### [2026-08-17] Desviación 3: Uso incorrecto de Herramientas
*   **Instrucción Fallida / Tarea:** Escritura de archivo de sistema usando `write_to_file`.
*   **Causa Raíz:** Envío de metadatos de artefacto (`ArtifactMetadata`) al apuntar a un archivo del sistema local, lo cual disparó un error de validación de ruta.
*   **Solución Aplicada:** Ejecución correcta omitiendo el objeto `ArtifactMetadata`.
*   **Lección Aprendida:** Separación estricta entre la lógica de creación de artefactos (visuales para el usuario en `/brain/`) y la escritura en el sistema de archivos del usuario.
