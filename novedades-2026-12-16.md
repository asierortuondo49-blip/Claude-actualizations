# Novedades de Claude — revisión 2026-12-16 (desde el 15-dic)

## Anthropic News (anthropic.com/news)
- **16 dic:** aparece una entrada nueva en "Announcements", todavía sin título ni descripción (anuncio de hoy; revisar mañana).
- **15 dic (Security):** Anthropic frena el uso de Claude en una operación de reclutamiento engañosa para la guerra de Rusia en Ucrania.
- **15 dic (Policy):** siete principios para leyes que pongan evaluadores independientes dentro de las empresas de IA punteras.

## Producto (release notes, 14–15 dic)
- **Claude Design integrado en Claude** (chats, Claude Code, Artifacts; todos los planes). Se cierra claude.ai/design.
- **Auto (beta, Enterprise):** router que elige Haiku, Sonnet u Opus para cada chat.
- **Widgets para el móvil (beta, Pro/Max/Ultra):** pides a Claude un widget para iPhone, iPad o Android con datos de tus conectores.
- **Plugins API disponible para todos** (Enterprise); página **Home** en la configuración de la organización; mover chats a proyectos (beta).
- **Claude Science** pasa a Claude web/escritorio (beta), con equipos en Team/Enterprise.
- **Salesforce en Claude**, ya disponible para todos (Team/Enterprise).
- **Claude Desktop:** sesiones SSH disponibles para todos; Design y Slides disponibles para todos en plataformas de terceros; **voz en Claude Code (beta)**; vuelve `/buddy`.
- **Eventos MCP (beta) en Claude Code:** puede suscribirse a eventos de servidores MCP y actuar sobre ellos.

## Claude Code 2.1.348
- `attachments` en los hooks `UserPromptSubmit`; selección de texto y apertura de enlaces en pantalla completa; `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP`.
- Arregla varias regresiones de 2.1.347 (MCP HTTP, error 403 tras gateways, reenvíos repetidos en modo auto).
- `/code-review` en Opus 5.5/Fable oculta por defecto los hallazgos menores (`--include-nits`).
- `MEMORY.md` deja de tratarse como instrucciones obligatorias (las reglas estrictas van en `CLAUDE.md`).
- Artifacts de hasta 23 MiB; nuevo diseño de VS Code con burbujas de chat.
- Cambios incompatibles en el self-hosted runner (lecturas de git sin confianza en el espacio de trabajo).

## Limitaciones
- X/Twitter (@claudeai y Boris Cherny, "Toris") sigue devolviendo HTTP 402: **no se pudo leer**. La búsqueda web no encuentra publicaciones de Boris en diciembre.
