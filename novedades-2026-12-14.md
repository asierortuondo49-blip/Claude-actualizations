# Novedades de Claude — revisión 2026-12-14 (desde el 30 nov)

## Anthropic News (anthropic.com/news)
- 10 dic: actualización del Informe de Riesgos de agosto (desalineamiento e I+D de IA automatizada).
- 5 dic: declaración conjunta Anthropic + OpenAI sobre avances recientes en criptografía (debilidades halladas al probar modelos). Según prensa, el 8 dic se prohíbe usar Claude para desarrollar ataques criptográficos.
- 4 dic: Jared Kaplan, "medir capacidades para marcar el ritmo de la frontera".
- 2 dic: declaración conjunta sobre la transición a criptografía post-cuántica.
- 14 dic: aparece una entrada sin título todavía (revisar en la próxima pasada).
- Sin modelo nuevo en diciembre.

## Producto (claude.com/changelog, nuevo changelog unificado desde el 10 dic)
- 1 dic: **Claude para Apple Watch** (conversación por voz).
- 8 dic: **Claude Tag en Slack** disponible (Team/Enterprise); gestión centralizada GA.
- 9 dic: herramientas asíncronas GA; Security Center GA; página Explore (beta) para artefactos compartidos; auto mode en herramientas de Managed Agents (beta).
- 10 dic: **Claude Duet** sale de research preview (Pro, Max, Ultra, Team).
- 11 dic: se retira **Dispatch** en Cowork (exporta tus datos desde Claude Desktop).
- 12 dic: Claude Code puede reanudar trabajo anterior; nuevos controles de admin.
- 13 dic: en VS Code Claude explica un build fallido sin pegar la salida del terminal.
- 14 dic: cierra la web independiente de Claude Design (ya integrada en Claude).

## Claude Code (changelog, 2.1.334–2.1.346)
- 2.1.346: `sandbox.allowNewRepositories`, trazas OTEL de system prompts; sandbox Linux usa bwrap/socat del sistema.
- 2.1.345: reanudar workflows fallidos desde `/workflows`; `/release-notes` → `/changelog`; auto mode revisa también comandos en sandbox.
- 2.1.341: `customHeadersHelper`; el sandbox ya no lee credenciales SSH/nube.
- 2.1.340: `lockedEffortLevel`; accept-edits pregunta antes de cada `mv`.
- 2.1.339: Haiku 5.5 en Bedrock/Vertex/Foundry; nuevo panel de VS Code por defecto.
- 2.1.337: `/plugin install` con URL git; "Run in background" para skills.
- 2.1.334: buscador en `/model`, `REVIEW.md` por carpeta para `/code-review`.

## Limitaciones
- X/Twitter (@claudeai y @bcherny, que asumo que es "Toris" = Boris Cherny) sigue devolviendo HTTP 402: **no lo pude leer**.
