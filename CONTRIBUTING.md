# Guía de Contribución

¡Gracias por tu interés en mejorar **Sekai Embed Generator**! Este proyecto es de código abierto bajo licencia MIT y acepta mejoras enfocadas en compatibilidad, rendimiento y experiencia de usuario.

---

## Principios del Proyecto

1. **Cero dependencias pesadas:** Mantener el proyecto en HTML, CSS y JavaScript puro (Vanilla JS) para que siga funcionando directamente desde GitHub Pages sin pasos de compilación obligatorios.
2. **Privacidad estricta:** No agregar analíticas invasivas, cookies de rastreo ni envío de tokens a servidores de terceros.
3. **Respaldo local:** Toda función que requiera estado persistente debe apoyarse en `localStorage` con manejo seguro de errores (`try / catch`).

---

## Flujo para Contribuir

1. Haz un **Fork** del repositorio `sekai-embed-generator/sekai-embed-generator.github.io`.
2. Crea una rama descriptiva para tu cambio:
   ```bash
   git checkout -b fix/mejora-parser-url
   ```

3. Prueba tus cambios localmente y verifica los casos de borde usando `test.html`:
* URLs completas de juego (`https://sekai.ai/play/...`)
* URLs de perfil (`https://sekai.ai/?creator=...`)
* Parámetros multijugador (`&multiplayerShare=...`)
* Vista previa en modo **PC** y **Móvil**


4. Abre un **Pull Request** detallando qué problema resuelve o qué mejora aporta.
