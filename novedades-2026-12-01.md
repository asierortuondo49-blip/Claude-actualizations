# Novedades de Claude — revisión 2026-12-01

Novedades desde la revisión anterior (2026-11-30).

## Claude (apps) — notas de versión
- **30 nov: Projects (beta) para Team y Enterprise.** El nuevo Projects permite dar a Claude un conjunto de trabajo relacionado dentro de una sola conversación, que se reparte en hilos paralelos. El propietario de la organización lo activa en Organization settings. En las organizaciones Team que cumplen los requisitos se activa **por defecto el 9 dic**, salvo que se elija "Keep disabled".
- **1 dic: experiencia unificada de chat y Cowork en Team.** Se activa por defecto en las organizaciones Team existentes que cumplen los requisitos (salvo que se desactive). La experiencia separada se retira el 1 feb 2027. *(Fuente secundaria)*
- **8 dic: Sonnet 4.6 sale del selector de modelos** en chat y Cowork para Free, Pro, Max y Ultra. *(Fuente secundaria)*

## Claude Code — versión 2.1.333 (nueva)
- `/code-review` sigue el REVIEW.md de la raíz de la rama por defecto en las revisiones locales.
- Se puede parar un agente de un workflow sin detener los demás.
- El error 429 por límite de gasto alcanzado incluye `error_code: spend_limit_reached`.
- Muchas novedades en la API de mods (plugins): eventos de carga y estado de sesión, métodos de streaming y compare-and-set de archivos.
- Nueva pestaña Built-in en `/plugin` y lista `Runs` en `claude plugin validate`.
- Cambios: las sesiones del SDK terminan el trabajo en segundo plano cuando el host desaparece; `--allowedTools` y `--tools` ahora piden la lista en un solo argumento; la compactación ya no vuelve a adjuntar los archivos subidos.

## No incluido en el resumen anterior (vía publicaciones de @claudeai)
- 10 nov: llegan Claude Whiteboards, Claude Sheets y Claude Data (antes Dashboards; ya disponible para todos en los planes de pago), además de los conectores interactivos (Adobe, Atlassian y Box dentro de Claude).
- 12 nov: Claude Meetings (beta, Team/Enterprise): Claude se une a la videollamada (de momento Google Meet) y crea documentos y pizarras durante la reunión.

## Sin cambios
- anthropic.com/news: lo más reciente sigue siendo el cierre de la salida a bolsa (OPV) del 20 nov. Aparece un encabezado del 1 dic, pero aún no tiene ningún artículo.
- Rumor (no oficial): una web de cuentas atrás de terceros sitúa un posible "Opus 5.6" hacia el 21 dic. Anthropic no lo ha confirmado.

## Limitaciones
- X/Twitter vuelve a devolver HTTP 402: no se pueden leer directamente @claudeai ni el perfil de Boris Cherny (@bcherny, que asumo que es "Toris"). Solo se han revisado publicaciones de X indexadas por buscadores; no se ha encontrado ninguna de @bcherny de finales de noviembre.

Fuentes: anthropic.com/news · support.claude.com release notes · CHANGELOG de Claude Code en GitHub · superpowerdaily.com · x.com/claudeai (vía buscador)
