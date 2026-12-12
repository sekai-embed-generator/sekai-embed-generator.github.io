# <▷> Sekai Embed Generator

![License: MIT](https://img.shields.io/badge/License-MIT-a855f7.svg)
![Deploy: GitHub Pages](https://img.shields.io/badge/Deploy-GitHub%20Pages-06b6d4.svg)
![Architecture: Hybrid Local + MCP](https://img.shields.io/badge/Engine-Local%20Regex%20%2B%20MCP-22d3ee.svg)

Generador web ligero, responsivo y sin servidor dedicado para incrustar juegos, mini-aplicaciones y perfiles de creadores de **Sekai** en cualquier sitio web mediante etiquetas `<iframe>`, con vista previa adaptable para **PC** y **Móvil**, soporte multijugador (`&multiplayerShare=`) y respaldo temporal en `localStorage`.

🌐 **Demo en vivo:** [https://sekai-embed-generator.github.io](https://sekai-embed-generator.github.io)

---

## Características Principales

* **Motor Local Instantáneo:** Extrae automáticamente identificadores de juegos (`/play/[id]`), perfiles (`?creator=[id]`) y salas multijugador (`&multiplayerShare=`) mediante expresiones regulares directamente en el navegador.
* **Vista Previa PC y Móvil:** Alterna entre formato panorámico de escritorio y marco vertical móvil (`9:16`) antes de copiar el código `<iframe>`.
* **Reproductor Dedicado (`embed.html`):** Carga limpia en pantalla completa con almacenamiento temporal en `localStorage`, detección ligera de actualizaciones y marca de agua discreta con enlace directo al contenido original en Sekai.
* **Integración MCP Opcional:** Compatible con consultas opcionales al endpoint oficial `https://mcp.sekai.ai/mcp` con respaldo automático al motor local si el navegador bloquea CORS o no hay token configurado.
* **Privacidad Primero:** No utiliza bases de datos externas ni rastreadores; todo el historial y los tokens opcionales permanecen exclusivamente en el `localStorage` del usuario.

---

## Estructura del Repositorio

```text
sekai-embed-generator.github.io/
├── index.html           # Panel principal del generador y vista previa PC/Móvil
├── embed.html           # Reproductor ligero incrustable con marca de agua y localStorage
├── test.html            # Laboratorio de pruebas (Sandbox) y diagnóstico de iframes
├── Privacy.html         # Política de privacidad (uso exclusivo de localStorage)
├── Conditions.html      # Condiciones de uso y atribución de contenido
├── README.md            # Documentación principal del proyecto
├── API-PARAMS.md        # Especificación de parámetros URL (?id=, ?creator=, &multiplayerShare=)
├── MCP-INTEGRATION.md   # Guía de arquitectura híbrida y conexión con mcp.sekai.ai
├── CONTRIBUTING.md      # Guía para colaboradores y estándares de código
├── CHANGELOG.md         # Historial de versiones del proyecto
└── LICENSE              # Licencia MIT

```

---

## Uso Rápido

### 1. Enlace directo para juego

```text
[https://sekai-embed-generator.github.io/embed.html?id=juegito-id-XD](https://sekai-embed-generator.github.io/embed.html?id=juegito-id-XD)

```

### 2. Enlace directo con sala multijugador

```text
[https://sekai-embed-generator.github.io/embed.html?id=juegito-id-XD&multiplayerShare=CODIGO_SALA](https://sekai-embed-generator.github.io/embed.html?id=juegito-id-XD&multiplayerShare=CODIGO_SALA)

```

### 3. Enlace directo para perfil de creador

```text
[https://sekai-embed-generator.github.io/embed.html?creator=id-de-profile](https://sekai-embed-generator.github.io/embed.html?creator=id-de-profile)

```

### 4. Código `<iframe>` listo para incrustar

```html
<iframe
  src="[https://sekai-embed-generator.github.io/embed.html?id=juegito-id-XD](https://sekai-embed-generator.github.io/embed.html?id=juegito-id-XD)"
  width="100%"
  height="600"
  frameborder="0"
  allow="autoplay; fullscreen; gamepad; microphone; clipboard-write"
  allowfullscreen>
</iframe>

```

---

## Documentación Adicional

* [Parámetros de URL (`API-PARAMS.md`)](https://www.google.com/search?q=API-PARAMS.md)
* [Integración MCP (`MCP-INTEGRATION.md`)](MCP-INTEGRATION.md)
* [Guía de Contribución (`CONTRIBUTING.md`)](CONTRIBUTING.md)
* [Historial de Cambios (`CHANGELOG.md`)](CHANGELOG.md)

---

## Licencia

Distribuido bajo la **Licencia MIT**. Consulta el archivo [LICENSE](https://www.google.com/search?q=LICENSE) para más detalles.
