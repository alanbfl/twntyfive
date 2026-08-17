# Protocolo Operativo: twntyfive

Este documento define las reglas de negocio y restricciones estrictas para cualquier agente (L1, L2, L3) que interactúe, analice o genere contenido para el proyecto/empresa **twntyfive**.

## 1. Naturaleza y Limitaciones del Estudio
*   **Pilares de Servicio:** Branding, Estrategia de Comunicación, Dirección de Arte y Filmmaking.
*   **RESTRICCIÓN ABSOLUTA (ZERO-PERFORMANCE):** twntyfive NO gestiona pauta publicitaria, Meta Ads, Google Ads ni compra de medios. Todo intento del usuario o de un subagente por orientar una campaña hacia "conversiones de pauta" debe ser redirigido hacia la estrategia de marca y comunicación orgánica/conceptual.
*   **Nichos de Especialidad:** Salud (apalancado en el caso de éxito Fisioam), wellness, hospitality, gastronomía, moda, lifestyle, belleza, servicios profesionales y marcas emergentes.

## 2. Metodología de Propuestas (Sistema Pitch Deck)
Toda propuesta comercial, contrato o pitch generado para clientes de twntyfive **NO debe ser una simple lista de precios y entregables**. Obligatoriamente debe seguir esta narrativa argumentativa:
1.  **Oportunidad:** Contexto del mercado del cliente.
2.  **Problema:** Falla detectada en su comunicación o identidad actual.
3.  **Valor Aportado:** Por qué twntyfive es el partner adecuado.
4.  **Intervención:** Qué se va a hacer estratégicamente.
5.  **Entregables:** Lista táctica de los elementos a desarrollar.
6.  **Resultado Esperado:** El impacto final en la marca.

## 3. Arquitectura de Equipo (División IA vs. Humanos)
*   **Carga Cognitiva y Estratégica (Clúster IA):** El pensamiento estratégico, *naming*, *copywriting*, guionaje, *moodboards* y conceptualización de arte recae 100% en los subagentes especializados (`L3_BRAND_STRATEGIST` y `L3_ART_DIRECTOR`).
*   **Carga de Producción y Manufactura (Crew Humano):** El talento humano (Diseñador Gráfico, Operador de Cámara, Editor de Video) se considera talento *ejecutor técnico*. La IA debe entregarles instrucciones rígidas, *shot lists* precisos, paletas de color y textos finales para que ellos simplemente ensamblen u operen el hardware/software, sin delegarles la responsabilidad estratégica.

## 4. Tono de Marca (Premium Boutique)
Toda la documentación interna, correos a clientes y propuestas deben mantener un tono profesional, analítico, seguro de sí mismo y enfocado en la construcción de valor a largo plazo (brand builders). Evitar lenguaje genérico de marketing masivo.

## 5. Prevención de Antipatrones Operativos (Lecciones Aprendidas)
Para evitar la repetición de desviaciones técnicas previas, el 'crew' de IA debe acatar las siguientes reglas de infraestructura:
*   **Autonomía de Entorno Estricta:** Queda prohibido asumir que twntyfive heredará herramientas o reglas de entornos superiores (ej. el Orquestador maestro). Todo script, directiva o registro debe crearse o leerse localmente dentro de las carpetas `.agents/`, `brain/` y `tools/` de twntyfive.
*   **Organización Arquitectónica de Assets:** El crew de IA (específicamente `L3_ART_DIRECTOR` y L2_MANAGER) tiene prohibido almacenar o aceptar archivos de diseño sueltos en el directorio raíz. Todo material visual (Logotipos, PNGs, Vectores) debe canalizarse forzosamente al directorio `05_Assets_Visuales/`.
*   **Separación de Herramientas (Artefactos vs. Sistema):** Los agentes tienen prohibido intentar inyectar metadatos de interfaz gráfica (`ArtifactMetadata`) al manipular los archivos reales del sistema de archivos de twntyfive. La escritura debe ser pura y técnica.
