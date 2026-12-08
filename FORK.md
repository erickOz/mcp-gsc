# Fork de Hype Digital Studio

Fork de [AminForou/mcp-gsc](https://github.com/AminForou/mcp-gsc) (MIT). Lo usamos como MCP local de Search Console, con una cuenta de servicio del proyecto de Google Cloud «Hype Stack».

Papel en el ecosistema (motor de Hype Stack): [`docs/ecosistema.md`](docs/ecosistema.md). Instrucciones para agentes: [`AGENTS.md`](AGENTS.md).

## Por qué un fork

El servidor tiene una clave que puede escribir en Search Console. No corremos código nuevo del original sin revisarlo antes, y aquí van nuestras mejoras.

## Remotos

- `origin`: este fork (`erickOz/mcp-gsc`).
- `upstream`: el original.

## Traer las novedades del original

1. `git fetch upstream`
2. `git log --oneline main..upstream/main`, y después el diff: leer qué cambió, sobre todo la autenticación, los permisos y las herramientas que escriben.
3. `git merge upstream/main`, correr `uv run --with pytest pytest -q test_gsc_server.py` y hacer push.
4. Anotar la fecha y el commit en la tabla de abajo.

| Fecha | Commit del original incorporado |
|---|---|
| 2026-12-06 | fb2330c (punto de partida del fork) |

## Nuestras mejoras

| Mejora | Estado | ¿Se propone al original? |
|---|---|---|
| `GSC_ALLOW_WRITE`: enviar sitemaps sin habilitar las herramientas de borrado. Antes era todo o nada: para enviar un sitemap había que activar `GSC_ALLOW_DESTRUCTIVE`, que también permite borrar propiedades | Hecho (2026-12-06) | Sí: propuesta en AminForou/mcp-gsc#71 (2026-12-06). La rama `feat/allow-write-upstream` de este fork es la del PR; no borrarla hasta que se cierre |
| Credenciales sin clave descargable: `GSC_CREDENTIALS_PATH` acepta también el archivo de `gcloud auth application-default login --impersonate-service-account` (y otros tipos de google-auth). Sirve cuando la organización bloquea crear claves (`iam.disableServiceAccountKeyCreation`) | Hecho (2026-12-06) | Sí: propuesta en AminForou/mcp-gsc#72 (2026-12-06). Rama `feat/keyless-credentials-upstream`; no borrarla hasta que se cierre |

Regla: las mejoras genéricas se proponen al original para que el fork no se aleje; las propias de Hype se quedan aquí.

## Cómo lo usamos

Sin clave descargable (la organización la bloquea): se suplanta la cuenta de servicio `search-console` del proyecto Hype Stack con
`CLOUDSDK_CONFIG=~/.config/hype/gcloud gcloud auth application-default login --impersonate-service-account=<correo de la cuenta>`,
que deja el archivo en una carpeta aparte y no toca el ADC global de gcloud.

Variables: `GSC_CREDENTIALS_PATH=~/.config/hype/gcloud/application_default_credentials.json`, `GSC_SKIP_OAUTH=true`, `GSC_ALLOW_WRITE=true`. `GSC_ALLOW_DESTRUCTIVE` queda en `false`. Cada escritura se hace solo con la aprobación del propietario.

**Plan B acordado con el propietario (2026-12-06):** si algún día la suplantación pide volver a iniciar sesión, se pasa a una clave de la cuenta de servicio: se desactiva `iam.disableServiceAccountKeyCreation` solo en Hype Stack, se crea la clave en `~/.config/hype/gsc-service-account.json` (permisos 600) y se puede volver a activar la política, porque la clave ya creada sigue funcionando.
