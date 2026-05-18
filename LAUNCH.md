# Lanzamiento y Verificación 🚀

Este es el paso crucial donde lanzamos el navegador con la extensión y verificamos la conexión.

## Paso 3: Lanzar Chrome con la extensión y CDP habilitado
Lanzamos Chrome **una vez**, por separado de Hermes, con tres banderas cruciales:
- `--remote-debugging-port=9222`: expone el protocolo DevTools para que Hermes se conecte.
- `--load-extension=...`: precarga la extensión de CapSolver.
- `--user-data-dir=...`: usa un perfil dedicado para no colisionar con tu Chrome personal.

### Opción A: Lanzamiento manual (bueno para pruebas rápidas)
```bash
/ruta/a/chrome-for-testing/chrome \
  --remote-debugging-port=9222 \
  --remote-debugging-address=127.0.0.1 \
  --user-data-dir="$HOME/.hermes/chrome-debug" \
  --load-extension="$HOME/.hermes/capsolver-extension" \
  --disable-extensions-except="$HOME/.hermes/capsolver-extension" \
  --no-first-run \
  --no-default-browser-check \
  --no-sandbox
```
Reemplaza `/ruta/a/chrome-for-testing/chrome` con tu binario real.

### Opción B: Proceso persistente en segundo plano (recomendado)
Crea un script en `~/.hermes/chrome-debug.sh`:
```bash
#!/usr/bin/env bash
CHROME_BIN="$HOME/.cache/ms-playwright/chromium-1200/chrome-linux64/chrome"
EXT_DIR="$HOME/.hermes/capsolver-extension"
USER_DATA_DIR="$HOME/.hermes/chrome-debug"

export DISPLAY=:99   # para Linux headless

exec "$CHROME_BIN" \
  --remote-debugging-port=9222 \
  --remote-debugging-address=127.0.0.1 \
  --user-data-dir="$USER_DATA_DIR" \
  --load-extension="$EXT_DIR" \
  --disable-extensions-except="$EXT_DIR" \
  --no-first-run \
  --no-default-browser-check \
  --no-sandbox \
  --disable-dev-shm-usage \
  --disable-features=Translate
```
Lánzalo con `nohup`:
```bash
nohup ~/.hermes/chrome-debug.sh > /tmp/chrome-debug.log 2>&1 &
```

### Servidores Headless
Si estás en un servidor Linux sin pantalla física (VPS, EC2, etc.), consulta la sección de *Mejores Prácticas* para la configuración de `Xvfb`. El subsistema de extensiones de Chrome requiere un contexto de pantalla.

---

## Verificación

Hermes incluye un comando de diagnóstico integrado:
```bash
hermes doctor
```
Busca estas señales:
```
◆ Tool Availability
  ✓ browser-cdp        ← El acople CDP está activo
  ✓ browser
```
Si `browser-cdp` aparece, Hermes ha detectado tu endpoint CDP y la integración está cableada correctamente.

También puedes confirmar que Chrome es accesible directamente:
```bash
curl -s http://127.0.0.1:9222/json/version
```

---

## Mejores Prácticas para Producción

### Configuración de Xvfb para Servidores Headless
En servidores sin GPU/monitor, usa `Xvfb` para proporcionar una pantalla virtual:
```bash
sudo apt-get install xvfb
Xvfb :99 -screen 0 1024x768x24 &
export DISPLAY=:99
```

### Supervisión con systemd
Crea un archivo en `~/.config/systemd/user/chrome-debug.service`:
```ini
[Unit]
Description=Chrome equipado con CapSolver para Hermes Agent
After=network.target

[Service]
ExecStart=%h/.hermes/chrome-debug.sh
Restart=always
RestartSec=5

[Install]
WantedBy=default.target
```
Luego:
```bash
systemctl --user daemon-reload
systemctl --user enable --now chrome-debug
```
