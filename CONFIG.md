# Configuración ⚙️

Sigue estos pasos para configurar las claves y la conexión entre Hermes y el navegador.

## Paso 2: Configurar tu clave API de CapSolver
Abre el archivo de configuración de la extensión en `~/.hermes/capsolver-extension/assets/config.js` y reemplaza el valor de `apiKey` con el tuyo:

```javascript
export const defaultConfig = {
  apiKey: 'CAP-XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX',  // ← tu clave aquí
  useCapsolver: true,
  enabledForRecaptcha: true,
  enabledForRecaptchaV3: true,
  // ... resto de la configuración
};
```
Puedes obtener tu clave API desde tu [panel de CapSolver](https://www.capsolver.com/?utm_source=official&utm_medium=blog&utm_campaign=hermes).

## Paso 4: Decirle a Hermes que se conecte vía CDP
Edita tu configuración de Hermes en `~/.hermes/config.yaml`. Busca la sección `browser:` (que usualmente solo tiene `inactivity_timeout`) y añade un `cdp_url`:

```yaml
browser:
  inactivity_timeout: 120
  cdp_url: http://127.0.0.1:9222
```

Esa única línea le dice a la herramienta `browser_cdp` de Hermes que dirija cada operación del navegador a través de la instancia de Chrome que lanzamos, en lugar de iniciar la suya propia.

**Reversibilidad**: Este es el *único* cambio en Hermes. Para revertirlo, elimina la línea `cdp_url`. Hermes volverá a cualquier proveedor de navegador predeterminado que estuviera usando (Browserbase, Browser Use, etc.) sin otros efectos secundarios.

## Paso 5: Reiniciar Hermes
Si Hermes ya se está ejecutando, reinícialo para que tome el nuevo `cdp_url`:
```bash
# Si se ejecuta directamente:
hermes gateway run
```
O reinícialo a través del gestor de procesos que uses.
