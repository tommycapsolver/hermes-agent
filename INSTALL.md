# Guía de Instalación 🛠️

Sigue estos pasos detallados para preparar tu entorno. No se ha omitido ninguna información del artículo original.

## 1. Instalar Hermes Agent
Asegúrate de tener Hermes Agent instalado y la pasarela (gateway) en funcionamiento. Puedes encontrar las instrucciones oficiales en su [repositorio de GitHub](https://github.com/NousResearch/hermes-agent#install).

## 2. Cuenta de CapSolver
Necesitas una cuenta de CapSolver con una clave API activa. Puedes [registrarte aquí](https://www.capsolver.com/?utm_source=official&utm_medium=blog&utm_campaign=hermes).

## 3. Navegador: Chromium, no Google Chrome
**IMPORTANTE**: Google Chrome 137+ (lanzado a mediados de 2025) eliminó silenciosamente el soporte para `--load-extension` en compilaciones de marca. Esto significa que las extensiones de Chrome **no se pueden cargar** en sesiones automatizadas usando Google Chrome estándar. No hay error — la bandera simplemente se ignora.

Esto afecta a Google Chrome y Microsoft Edge. **Debes** usar una de estas alternativas:
- **Chrome for Testing** (Soportado y Recomendado)
- **Chromium (independiente)** (Soportado y Recomendado)
- **Chromium incluido en Playwright** (Soportado y Recomendado)

### Cómo instalar Chrome for Testing:
**Opción 1: A través de Playwright (recomendado)**
```bash
npx playwright install chromium
```
El binario estará en una ruta como:
- `~/.cache/ms-playwright/chromium-XXXX/chrome-linux64/chrome` (Linux)
- `~/Library/Caches/ms-playwright/chromium-XXXX/chrome-mac/Chromium.app/Contents/MacOS/Chromium` (macOS)

**Opción 2: Descarga directa**
Visita: [https://googlechromelabs.github.io/chrome-for-testing/](https://googlechromelabs.github.io/chrome-for-testing/) y descarga la versión correspondiente a tu sistema operativo.

## 4. Descargar la Extensión de CapSolver
Descarga la extensión de Chrome de CapSolver y extráela en una ubicación estable:
1. Ve a los [lanzamientos de la extensión en GitHub](https://github.com/capsolver/capsolver-browser-extension/releases).
2. Descarga el último archivo `CapSolver.Browser.Extension-chrome-vX.X.X.zip`.
3. Extrae el zip:
```bash
mkdir -p ~/.hermes/capsolver-extension
unzip CapSolver.Browser.Extension-chrome-v*.zip -d ~/.hermes/capsolver-extension/
```
4. Verifica la extracción:
```bash
ls ~/.hermes/capsolver-extension/manifest.json
```
Deberías ver `manifest.json` — esto confirma que la extensión está en el lugar correcto.

**Consejo sobre rutas**: Usa una ruta absoluta y resuelta (no `~`) cuando pases `--load-extension=...` a Chrome más adelante.
