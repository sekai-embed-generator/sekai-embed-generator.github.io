# Integración MCP y Arquitectura Híbrida

**Sekai Embed Generator** utiliza una arquitectura híbrida diseñada para funcionar al 100% como sitio estático en GitHub Pages, combinando un motor local rápido con soporte opcional para el servidor **Model Context Protocol (MCP)** de Sekai.

---

## Endpoint Oficial

```text
[https://mcp.sekai.ai/mcp](https://mcp.sekai.ai/mcp)

```

---

## Funcionamiento por Capas

### 1. Motor Local (Por Defecto)

* Se ejecuta íntegramente en el navegador del cliente sin peticiones externas previas.
* Analiza URLs pegadas por el usuario mediante expresiones regulares (`Regex`) para extraer `/play/[id]`, `?creator=[id]` y `&multiplayerShare=`.
* Genera instantáneamente el enlace directo de `embed.html` y el fragmento `<iframe>`.
* Mantiene el historial reciente en `localStorage` (`sekai_gen_history`).

### 2. Modo MCP (Opcional / Avanzado)

* Disponible desde el botón **Modo MCP (Avanzado)** en `index.html`.
* Permite probar conectividad (`ping` JSON-RPC 2.0) contra `https://mcp.sekai.ai/mcp` utilizando un token OAuth/Bearer proporcionado por el propio usuario.

---

## Manejo de Seguridad, Tokens y CORS

1. **Cero secretos en el repositorio:** Al tratarse de un repositorio público en GitHub Pages, nunca se incluyen tokens ni claves privadas en el código fuente.
2. **Almacenamiento exclusivo en cliente:** Si el usuario introduce un token en el campo opcional de MCP, este se guarda únicamente en `localStorage` bajo la clave `sekai_mcp_temp_token`.
3. **Tolerancia a fallos (Fallback automático):** Si el navegador bloquea la petición directa por políticas `CORS` o si el servidor requiere autenticación adicional, la interfaz captura la excepción sin interrumpir el flujo y continúa operando con el **Motor Local**.
