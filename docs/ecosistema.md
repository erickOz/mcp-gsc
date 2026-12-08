# mcp-gsc dentro de Hype Stack

> Nota del ecosistema (2026-12-08). El pedido viene del plan de GrowthOps del 2026-12-08
> (`growthops/docs/ecosistema/AUDIT-REPLY-2-2026-12-08.md` §4); este repositorio no tiene issues activados.
> **Fuente que manda:** `docs/ecosistema/DIVISION-POR-REPO.md` del repo hermano **growthops** (v3, §1-3). Si chocan,
> gana ese documento; si el código contradice a los dos, gana el código y se avisa a GrowthOps con un `pedido`.

**Hype Stack** es el ecosistema completo de Hype Digital: cuatro islas (negocio, atribución, operación y contenido),
los motores que leen o escriben en las plataformas y los toolkits de criterio.

## Qué es

Un **motor** de Hype Stack: el MCP de Search Console. Fork de AminForou/mcp-gsc (ver [`FORK.md`](../FORK.md)). No tiene
clientes, interfaz ni base de datos; lo usa una sesión de Claude Code.

## Qué hace

- Leer Search Console desde una sesión: rendimiento de búsqueda, inspección de URLs, indexación y sitemaps.

## Qué no hace

- Escribir en Search Console. En el mapa v3 este motor no escribe. **Discrepancia con el código:** el fork permite
  enviar sitemaps con `GSC_ALLOW_WRITE=true` (ver `FORK.md`, «Cómo lo usamos»), siempre con la aprobación del
  propietario; borrar sitios o sitemaps sigue apagado (`GSC_ALLOW_DESTRUCTIVE=false`). Pendiente de que GrowthOps
  decida si el mapa lo recoge o si se apaga.
- Reemplazar la lectura directa de Search Console que hace GrowthOps: GrowthOps lee por su cuenta y guarda las cifras
  en el tiempo.
- Llevar diario de cambios: no aplica mientras no escriba.

## Con quién habla

| Con | Para qué |
|---|---|
| Sesiones de Claude Code en cualquier repositorio | Consultas puntuales de Search Console |
| seo-intelligence (toolkit) | Sus skills de indexación y keywords lo usan para leer datos |
| GrowthOps (isla de operación) | Guarda los resultados de cada análisis; tiene su propia lectura de Search Console |

Si una tarea le toca a otro repositorio, no se editan sus archivos desde aquí: se abre un issue `pedido` en el repo dueño.
