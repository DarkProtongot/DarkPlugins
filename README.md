# DarkPlugins

Catalogo de plugins para **DarkSideloader** (RuneLite con plugins sin Microbot).

DarkSideloader lee `plugins.json`, descarga el jar que toque y comprueba su SHA-256 antes de
instalarlo. El jar **no viaja dentro de la aplicacion**: se baja aqui cada vez, y queda en una
cache local (`~/.runelite/darksideloader/cache`) para que funcione sin conexion.

## Repo privado: hace falta un token

Este repositorio es **privado**, asi que `raw.githubusercontent.com` no entrega nada sin
autenticacion. DarkSideloader manda la cabecera `Authorization: Bearer <token>` cuando encuentra un
token, y busca en este orden:

1. `-Ddarksideloader.token=<token>`
2. variable de entorno `DARKSIDELOADER_TOKEN`
3. archivo `~/.runelite/darksideloader/github_token.txt` (recomendado)

Crea un token *fine-grained* limitado a este repo con permiso **Contents: Read**, guardalo en ese
archivo y listo:

```
%USERPROFILE%\.runelite\darksideloader\github_token.txt
```

El token **nunca** se empaqueta dentro del jar de DarkSideloader, porque ese jar se distribuye por
una URL publica. El archivo es local y solo lo lee tu equipo. No debe subirse a ningun repo ni
compartirse.

## Estructura

```
plugins.json                 catalogo que lee la app
dialog-qol-1.0.0.jar         el plugin
```

## Formato de `plugins.json`

```json
{
  "schema": 1,
  "updated": "2026-11-09",
  "plugins": [
    {
      "id": "dialog-qol",
      "name": "dialog-qol-1.0.0.jar",
      "version": "1.0.0",
      "sha256": "<64 hex>",
      "size": 11412,
      "url": "https://raw.githubusercontent.com/DarkProtongot/DarkPlugins/main/dialog-qol-1.0.0.jar",
      "description": "..."
    }
  ]
}
```

Reglas que aplica el cliente:

- La `url` **debe** ser `https://`. Si no, se rechaza y no se instala nada.
- El `sha256` es obligatorio y se verifica tras descargar. Si no coincide, se descarta el archivo y
  **no** se recurre a la cache: falla en cerrado a proposito. La unica alternativa a la descarga es
  la copia ya verificada en la cache, y no hay ningun plugin empaquetado de reserva.
- Se puede añadir otro plugin con solo subir el jar y agregar una entrada aqui; no hay que
  redistribuir la aplicacion.

## Publicar una version nueva

1. Sube el jar nuevo (nombre con version, p. ej. `dialog-qol-1.1.0.jar`).
2. Calcula el hash: `sha256sum dialog-qol-1.1.0.jar`.
3. Actualiza su entrada en `plugins.json` (name, version, sha256, size, url).
4. Commit y push a `main`. La app lo coge en la siguiente ejecucion.

No hace falta tocar el jar de DarkSideloader para actualizar un plugin.
