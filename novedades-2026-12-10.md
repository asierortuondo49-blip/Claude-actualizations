# Novedades de Claude — revisión 2026-12-10 (desde el 30 nov)

## Anthropic News (anthropic.com/news)
- **8 dic: nueva política de uso que prohíbe a Claude ayudar a romper criptografía real** (afecta a Opus 5.5, Fable 5.2 y Mythos 5.2, incluso en el Cyber Verification Program). Las acciones de ANT cayeron en preapertura.
- 5 dic: declaración conjunta Anthropic + OpenAI sobre avances en criptografía (debilidades halladas probando modelos no publicados; piden migrar ya a post-cuántica).
- 4 dic: Jared Kaplan, "Measuring model capabilities for pacing the frontier".
- 2 dic: declaración conjunta sobre la transición a criptografía post-cuántica.
- 10 dic: aparece una entrada nueva sin título visible todavía.

## App de Claude / Enterprise
- 9 dic: **Explore** (beta), una "tienda" de artifacts compartidos por compañeros; Security Center disponible para todos (GA); CMEK; API de IP allowlist (beta); herramientas asíncronas.
- 8 dic: Claude Tag en Slack disponible para todos (GA) en Team/Enterprise; plugin de QuickBooks; gestión centralizada con varios IdP (GA).
- 7 dic: página de Plugins en Enterprise; Claude Tag con GitHub de solo lectura.
- 2 dic: Claude Science (beta) dentro de Claude; bloqueo de la app móvil por organización; Claude en AWS AI Factories.
- 1 dic: **Claude Design se integra en Claude (claude.ai/design cierra el 14 dic)**; Claude para Apple Watch; auto-connect disponible para todos (GA).
- 30 nov: Sonnet 4.5 retirado de la API; Projects rediseñados (beta).

## Plataforma para desarrolladores
- 9 dic: herramientas asíncronas en la Messages API y Managed Agents; políticas de permisos para herramientas personalizadas.
- 8 dic: concesiones de autorización de cargas de trabajo (beta) para MCP con OAuth.
- 3 dic: proveedor de Terraform (beta). 1 dic: Managed Agents en Amazon Bedrock (beta).

## Claude Code (2.1.334 – 2.1.341)
- 2.1.341: `customHeadersHelper`; los comandos en sandbox ya no leen las credenciales SSH ni las de la nube.
- 2.1.340: `lockedEffortLevel`; login de Google para Vertex; en el modo "accept edits" pide confirmación antes de cada `mv`.
- 2.1.339: Haiku 5.5 en Bedrock/Vertex/Foundry; Remote Control, `/background` y `/fork` en Code Mode.
- 2.1.337: skills "Run in background"; `/plugin install` con una URL de git.
- 2.1.335: `claude mcp add --web`, autocompletado con Tab, hook `Interrupt`, `/desktop` en Linux.
- 2.1.334: buscador en `/model`, REVIEW.md por carpeta para `/code-review`.

## Limitaciones
- X/Twitter (@claudeai y Boris Cherny, que asumo que es "Toris") sigue devolviendo HTTP 402: no se pudo leer directamente. La búsqueda web no encontró tuits de Boris de diciembre.

Fuentes: anthropic.com/news, el CHANGELOG de Claude Code, releasebot.io (Claude y Developer Platform), Seattle Times, TradingView, wpnews (Explore).
