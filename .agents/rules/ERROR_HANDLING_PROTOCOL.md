# Protocolo Estandarizado de Detección y Manejo de Errores

Este documento define el estándar global del "Project Manager" para la gestión del ciclo de vida de los errores, garantizando que todo fallo técnico, de negocio o arquitectónico se utilice como fuente de mejora continua. La meta es que el sistema centralizado de Project Manager actúe como un ente "omniscience" que distribuya el conocimiento empírico entre todas las empresas o submódulos gestionados.

## 1. El Ciclo de Vida del Error

El ciclo de vida se divide en cinco etapas fundamentales, delegadas jerárquicamente a los agentes del sistema:

### Fase 1: Detección Inmediata (L3_EXPERT / L2_MANAGER)
Cualquier anomalía, excepción de software, discrepancia con los requerimientos o fallo en una herramienta externa debe ser detectado.
- **L3_EXPERT**: Detecta el fallo de bajo nivel al ejecutar código, pruebas o comandos en la terminal.
- **L2_MANAGER**: Detecta el fallo de alto nivel al revisar las entregas del Experto o al evaluar los resultados contra los objetivos del proyecto.

### Fase 2: Registro Obligatorio (L3_EXPERT / L2_MANAGER)
El fallo nunca debe ocultarse ni ignorarse. Debe registrarse inmediatamente de manera estructurada en el archivo `brain/ERROR_LOG.md` del contexto activo, con el siguiente formato:
- **Fecha/Hora**: Cuándo ocurrió.
- **Contexto/Empresa**: En qué proyecto/módulo se detectó.
- **Síntoma/Error**: Descripción técnica objetiva o traza del error.
- **Causa Raíz**: Por qué ocurrió (tras una breve investigación local).
- **Solución Aplicada/Sugerida**: El parche inmediato o la corrección propuesta.

### Fase 3: Resolución Táctica (L3_EXPERT)
Bajo la supervisión del L2, el Experto aplica una corrección quirúrgica en el código. Esta fase debe ser ágil y enfocada a desbloquear el flujo actual.

### Fase 4: Auditoría y Extracción de Conocimiento (L2_AUDITOR)
Un rol específico, el **Auditor (L2_AUDITOR)**, revisa periódicamente los registros de `ERROR_LOG.md`. Su objetivo es evaluar sistemáticamente los fallos:
- Analiza si el error es aislado o sistémico (patrón repetitivo).
- Transforma los errores sistémicos en Reglas Globales, actualizando `brain/KNOWLEDGE_BASE.md` o proponiendo nuevas directrices globales que apliquen a todas las empresas gestionadas por el Project Manager.

### Fase 5: Distribución del Conocimiento (L1_ORCHESTRATOR / L2_AUDITOR)
Una vez que el Auditor sintetiza una nueva regla o patrón de éxito/fracaso, este conocimiento se inyecta en el contexto de nuevas tareas a través del L1 Orchestrator. De esta forma, el Project Manager central distribuye la inteligencia operativa a cualquier empresa que lo requiera.

## Regla de Oro
**Un error nuevo es un aprendizaje valioso. Un error repetido es un fallo sistémico en la asimilación del protocolo.** Todo agente debe seguir estrictamente este flujo.
