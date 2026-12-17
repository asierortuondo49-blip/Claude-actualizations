# Novedades de Claude — revisión 2026-12-17 (desde el 30-nov)

## Anthropic News (anthropic.com/news)
- **17 dic**: aparece una entrada "Announcements" con esta fecha, pero aún sin título visible (posible anuncio de hoy; revisar).
- **16 dic**: Model Hardware Standard con Arm y HHMI Janelia (ampliar los dispositivos físicos que pueden manejar los agentes).
- 15 dic: informe de seguridad sobre el uso de Claude en una operación engañosa de reclutamiento para la guerra de Rusia en Ucrania.
- 15 dic: principios de política para integrar evaluadores independientes en empresas de IA de frontera.
- 10 dic: actualización del Risk Report de agosto (riesgo de desalineación y de I+D de IA automatizada).
- 5 dic: declaración conjunta Anthropic + OpenAI sobre avances en criptografía; apoyo a pasar rápido a post-cuántica.
- 4 dic: Jared Kaplan, "Measuring model capabilities for pacing the frontier".
- 2 dic: declaración conjunta sobre la transición a criptografía post-cuántica.

## Otros anuncios
- **2 dic (AWS re:Invent)**: Claude on-premises por primera vez con AWS AI Factories + Bedrock; **Claude Managed Agents for Amazon Bedrock** en preview.
- "Sign in with Claude" (beta) para plugins, apps y webs (fecha no confirmada en fuente primaria).
- 9 dic: Boris Cherny publica un ensayo en The New York Times ("I Built Claude Code. Here's Where I Think A.I. Is Headed").

## Claude Code (changelog, 2.1.339 → 2.1.351)
- 2.1.349: suscripción a eventos de servidores MCP (beta, Pro/Max/Ultra); plugin Claude Platform que busca en la doc de la API; `CLAUDE_CODE_WEB_SEARCH_MODEL`.
- 2.1.348: hooks `UserPromptSubmit` reciben adjuntos; mejoras en pantalla completa.
- 2.1.347: `/eval-builder` (beta) para probar `/code-review` con PRs pasados; protección contra `rm` del home/disco.
- 2.1.345: `p` en `/workflows` reanuda workflows fallidos; cambio automático de modelo en mensajes de criptoanálisis.
- 2.1.341: `customHeadersHelper`; sandbox ya no lee credenciales SSH/nube; compactación más rápida.
- 2.1.340: `lockedEffortLevel` para admins; Google sign-in para Vertex.
- 2.1.339: Haiku 5.5 en Bedrock/Vertex/Foundry; Remote Control, `/background` y `/fork` en Code Mode.
- 2.1.350–2.1.351: correcciones de errores.

## Limitaciones
- X/Twitter (@claudeai y @bcherny, que asumo que es "Toris") sigue devolviendo HTTP 402: **no se puede leer** desde aquí. Cubierto vía web de Anthropic, changelog y búsqueda web.
