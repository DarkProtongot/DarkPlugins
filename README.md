# darkplugins

Catalogo de plugins para **DarkSideloader** (RuneLite con plugins sin Microbot).

DarkSideloader lee `plugins.json`, descarga el jar que toque y comprueba su SHA-256 antes de
instalarlo. El jar **no viaja dentro de la aplicacion**: se baja aqui cada vez, y queda en una
cache local (`~/.runelite/darksideloader/cache`) para que funcione sin conexion.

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
      "url": "https://raw.githubusercontent.com/DarkProtongot/darkplugins/main/dialog-qol-1.0.0.jar",
      "description": "..."
    }
  ]
}
```

Reglas que aplica el cliente:

- La `url` **debe** ser `https://`. Si no, se rechaza y no se instala nada.
- El `sha256` es obligatorio y se verifica tras descargar. Si no coincide, se descarta el archivo y
  **no** se recurre al plugin interno: falla en cerrado a proposito.
- Se puede añadir otro plugin con solo subir el jar y agregar una entrada aqui; no hay que
  redistribuir la aplicacion.

## Publicar una version nueva

1. Sube el jar nuevo (nombre con version, p. ej. `dialog-qol-1.1.0.jar`).
2. Calcula el hash: `sha256sum dialog-qol-1.1.0.jar`.
3. Actualiza su entrada en `plugins.json` (name, version, sha256, size, url).
4. Commit y push a `main`. La app lo coge en la siguiente ejecucion.

No hace falta tocar el jar de DarkSideloader para actualizar un plugin.
