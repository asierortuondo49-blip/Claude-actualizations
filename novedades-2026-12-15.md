# Novedades de Claude — revisión 2026-12-15 (desde el 30-nov)

## Anthropic News (anthropic.com/news)
- **15 dic:** aparece una entrada nueva en "Announcements" pero aún sin título/descripción (posible anuncio de hoy; revisar en la próxima ejecución).
- **10 dic:** actualización del Risk Report de agosto (riesgo de desalineación y de I+D de IA automatizada).
- **5 dic:** declaración conjunta Anthropic + OpenAI sobre avances en criptografía (debilidades halladas probando modelos no lanzados; acelerar la migración post-cuántica). Prensa (9 dic): la política de uso ahora prohíbe que Claude ayude a romper criptografía real.
- **4 dic:** Jared Kaplan — medir capacidades con la curva de pérdida de preentrenamiento.
- **2 dic:** declaración conjunta sobre transición a criptografía post-cuántica.

## Producto (prensa)
- **10 dic: Claude Duet** sin lista de espera (agente proactivo, iPhone y Mac, +150 países). Se activará automáticamente en organizaciones Team el **17 dic** salvo que el admin lo desactive.
- **2 dic:** AWS ofrecerá Claude **on-premises** (AWS AI Factories + Bedrock), por primera vez.
- Samsung, LG y SK, revendedores oficiales de Claude en Corea.

## Claude Code (changelog 2.1.336 → 2.1.347)
- 2.1.347: `/eval-builder` (beta) para probar `/code-review` en PRs pasados; aprobar acciones bloqueadas por el modo auto; bloqueo de `rm` en home/disco/carpetas del sistema; `/desktop`; tareas MCP de larga duración. **Cambios incompatibles:** `CLAUDE_CONFIG_DIR` ya no carga `~/.claude`; reglas `Bash(rm *)` no cubren `xargs`; TLS más estricto con certificados.
- 2.1.346: `sandbox.allowNewRepositories`, más opciones OpenTelemetry.
- 2.1.345: reanudar workflows fallidos; login Vertex Workforce Identity y Entra ID; `/release-notes` pasa a `/changelog`; cambio automático de modelo en mensajes de criptoanálisis.
- 2.1.341: `customHeadersHelper`; el sandbox deja de leer credenciales SSH/nube por defecto.
- 2.1.340: `lockedEffortLevel`; modo accept-edits pregunta antes de cada `mv`.
- 2.1.339: **Haiku 5.5** en `/model` para Bedrock/Vertex/Foundry; Remote Control, `/background` y `/fork` en Code Mode.
- 2.1.337: `/plugin install` desde git; "Run in background" para skills.
- 2.1.336: hooks y status line desde Enterprise Admin Console.

## Limitaciones
- X/Twitter (@claudeai y Boris Cherny, "Toris") sigue devolviendo HTTP 402: **no se pudo leer**. Búsqueda web sin publicaciones de Boris de diciembre.
