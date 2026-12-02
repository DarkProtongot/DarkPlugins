# DarkPlugins

Catalogo de plugins para **DarkSideloader** (RuneLite con plugins sin Microbot).

DarkSideloader lee `plugins.json`, descarga el jar que toque y comprueba su SHA-256 antes de
cargarlo. El jar **no viaja dentro de la aplicacion**: se baja aqui cada vez y se carga **en
memoria**. Nunca se escribe un `.jar` en disco.

## Repo privado: hace falta un token

Este repositorio es **privado**, asi que `raw.githubusercontent.com` no entrega nada sin
autenticacion. DarkSideloader manda la cabecera `Authorization: Bearer <token>` y busca en este
orden:

1. `-Ddarksideloader.download=<token>`
2. variable de entorno `DARKSIDELOADER_DOWNLOAD_TOKEN` (o `DARKSIDELOADER_TOKEN`)
3. copia de solo lectura incluida en el propio jar de DarkSideloader

La opcion 3 existe para que el lanzador funcione sin pedir nada al usuario. Es un token
*fine-grained* limitado a **Contents: Read** sobre este repo y nada mas. No es un secreto
criptografico: cualquiera que abra el jar puede leerlo, asi que debe rotarse y **nunca** tener
permiso de escritura.

Para leer un repo privado el cliente usa la API de contenidos (`api.github.com`), no `raw`, porque
`raw` devuelve 404 en repos privados. Lo hace de forma transparente.

## Estructura

```
plugins.json                 catalogo que lee la app
efficientwalker-1.35.180.jar un plugin; hay 47 en total
```

## Formato de `plugins.json`

```json
{
  "schema": 1,
  "updated": "2026-11-09",
  "plugins": [
    {
      "id": "efficientwalker",
      "name": "efficientwalker-1.35.180.jar",
      "version": "1.35.180",
      "sha256": "dad13b2d601dd8bfafc38bc40267b82af3bea976006a29ba4876541bdbd9ce90",
      "size": 4509738,
      "url": "https://raw.githubusercontent.com/DarkProtongot/DarkPlugins/main/efficientwalker-1.35.180.jar",
      "description": "...",
      "pack": "CORE"
    }
  ]
}
```

Reglas que aplica el cliente:

- La `url` **debe** ser `https://`. Si no, se rechaza y no se instala nada.
- El `sha256` es obligatorio y se verifica tras descargar. Si no coincide, se descarta y **no** se
  carga nada: falla en cerrado a proposito. No hay ningun plugin empaquetado de reserva.
- El jar se lee directo a memoria; no se extrae a disco ni se guarda ninguna copia intermedia.
- Se puede añadir otro plugin con solo subir el jar y agregar una entrada aqui; no hay que
  redistribuir la aplicacion.

## Publicar una version nueva

1. Sube el jar nuevo (nombre con version, p. ej. `efficientwalker-1.35.181.jar`).
2. Calcula el hash: `sha256sum efficientwalker-1.35.181.jar`.
3. Actualiza su entrada en `plugins.json` (name, version, sha256, size, url).
4. Commit y push a `main`. La app lo coge en la siguiente ejecucion.

No hace falta tocar el jar de DarkSideloader para actualizar un plugin.
