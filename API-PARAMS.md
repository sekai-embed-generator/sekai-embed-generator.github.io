# Especificación de Parámetros URL (`embed.html`)

El reproductor `embed.html` interpreta los parámetros de consulta (`window.location.search`) para construir dinámicamente la URL de destino en Sekai, actualizar la marca de agua y guardar el estado de sesión en `localStorage`.

---

## Tabla de Parámetros Soportados

| Parámetro | Tipo | Requerido | Descripción | Ejemplo |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `string` | Condicional* | Identificador o slug del juego publicado en Sekai (`/play/[id]`). | `?id=juegito-id-XD` |
| `creator` | `string` | Condicional* | Identificador del perfil del creador en Sekai (`/?creator=[id]`). | `?creator=id-de-profile` |
| `multiplayerShare` | `string` | Opcional | Código o token de sesión multijugador compartida. Se reenvía intacto a la URL de destino. | `&multiplayerShare=room123` |

> \* **Nota de prioridad:** Si `id` y `creator` están presentes al mismo tiempo, `id` tiene prioridad sobre `creator`. Si ninguno está presente en la URL, `embed.html` intenta restaurar la última sesión válida guardada en `localStorage` (`sekai_embed_temp_session`).

---

## Reglas de Resolución de Destino

1. **Modo Juego (`?id=...`)**
   * **Entrada:** `embed.html?id=juegito-id-XD`
   * **Destino cargado:** `https://sekai.ai/play/juegito-id-XD`
   * **Enlace en marca de agua:** `sekai.ai/play/juegito-id-XD ↗`

2. **Modo Juego + Multijugador (`?id=...&multiplayerShare=...`)**
   * **Entrada:** `embed.html?id=juegito-id-XD&multiplayerShare=abc987`
   * **Destino cargado:** `https://sekai.ai/play/juegito-id-XD?multiplayerShare=abc987`

3. **Modo Perfil (`?creator=...`)**
   * **Entrada:** `embed.html?creator=id-de-profile`
   * **Destino cargado:** `https://sekai.ai/?creator=id-de-profile`
   * **Enlace en marca de agua:** `https://sekai.ai/?creator=id-de-profile ↗`

---

## Persistencia Temporal (`localStorage`)

`embed.html` almacena un objeto JSON bajo la clave `sekai_embed_temp_session`:

```json
{
  "gameId": "juegito-id-XD",
  "creatorId": "",
  "mpShare": "abc987",
  "updatedAt": 1797040000000
}

```

Este respaldo permite recuperar los parámetros activos si el contenedor se recarga automáticamente tras detectar cambios en las cabeceras de respuesta.
