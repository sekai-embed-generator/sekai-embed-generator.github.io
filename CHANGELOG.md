# Historial de Cambios (Changelog)

Todos los cambios relevantes de **Sekai Embed Generator** se documentan en este archivo.

---

## [1.0.0] - 2026-12-11

### Agregado
* **`index.html`:** Generador visual con extractor automático de IDs de juegos (`/play/[id]`), perfiles (`?creator=[id]`) y parámetro `&multiplayerShare=`.
* **Selector PC / Móvil:** Vista previa responsiva en tiempo real entre escritorio y marco vertical móvil (`9:16`).
* **Soporte MCP opcional:** Panel avanzado para consultar `https://mcp.sekai.ai/mcp` con respaldo automático al motor local ante restricciones CORS.
* **`embed.html`:** Reproductor incrustable en pantalla completa con persistencia en `localStorage` (`sekai_embed_temp_session`), monitoreo periódico de actualizaciones y marca de agua interactiva con enlace directo al original en Sekai.
* **`test.html`:** Entorno Sandbox con consola de diagnóstico e inspección/limpieza de `localStorage`.
* **`Privacy.html` y `Conditions.html`:** Documentación legal transparente sobre el uso exclusivo de almacenamiento local y propiedad del contenido.
* **Documentación técnica:** `README.md`, `API-PARAMS.md`, `MCP-INTEGRATION.md`, `CONTRIBUTING.md` y licencia `MIT`.
