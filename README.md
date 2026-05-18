# Cómo Resolver CAPTCHA en Automatización de Navegadores con Hermes Agent y CapSolver 🚀

[![GitHub stars](https://img.shields.io/github/stars/NousResearch/hermes-agent?style=social)](https://github.com/NousResearch/hermes-agent)
[![CapSolver](https://img.shields.io/badge/CapSolver-Integrado-blue)](https://www.capsolver.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

![Hermes Agent browser automation workflow integrated with CapSolver for automatic CAPTCHA solving](https://assets.capsolver.com/prod/posts/hermes-agent-capsolver/mTOWzB7OuNai-51dc95ca0b12964d1370ff6c038086bc.jpeg)

Cuando tu agente de IA navega por la web por ti, los **CAPTCHAs** son el obstáculo número uno. Las páginas protegidas bloquean al agente, los formularios se niegan a enviarse y las tareas se detienen esperando la intervención humana.

**Hermes Agent** de Nous Research es un agente de IA que mejora por sí mismo y se ejecuta en cualquier lugar — desde un VPS de $5 hasta un clúster de GPUs — y llega a ti en todos los canales que ya usas: Telegram, Discord, Slack, WhatsApp, Signal y correo electrónico. También puede manejar un navegador para navegar por páginas, hacer clic en botones, completar formularios y extraer datos en tu nombre. Pero, como cualquier agente que maneja un navegador, se queda atascado en los CAPTCHAs.

**[CapSolver](https://www.capsolver.com/?utm_source=official&utm_medium=blog&utm_campaign=hermes)** cambia esto por completo. Al cargar la extensión de Chrome de CapSolver en el navegador al que se conecta Hermes, los CAPTCHAs se resuelven **automática e invisiblemente** en segundo plano. Sin código. Sin llamadas a la API por tu parte. Sin gimnasia de ingeniería de prompts.

Lo mejor de todo es que **ni siquiera necesitas mencionar los CAPTCHAs al agente.** Solo le dices que espere un momento antes de enviar — y para cuando hace clic en Enviar, el CAPTCHA ya está resuelto.

---

## 📋 Tabla de Contenidos
- [¿Qué es Hermes Agent?](#-qué-es-hermes-agent)
- [¿Qué es CapSolver?](#-qué-es-capsolver)
- [¿Por qué esta integración es diferente?](#-por-qué-esta-integración-es-diferente)
- [Requisitos Previos](#-requisitos-previos)
- [Configuración Paso a Paso](#-configuración-paso-a-paso)
- [Verificación](#-verificación)

---

## 🤖 ¿Qué es Hermes Agent?

[**Hermes Agent**](https://github.com/NousResearch/hermes-agent) es un agente de IA autónomo de código abierto construido por [Nous Research](https://nousresearch.com/). Está diseñado en torno a tres principios: **memoria persistente** (te recuerda a ti y a tus proyectos a través de las sesiones), **creación autónoma de habilidades** (aprende procedimientos de la experiencia y los repite la próxima vez) y **flexibilidad de infraestructura** (ejecútalo en un pequeño VPS, un contenedor Docker, un sandbox serverless o tu propia caja de GPU).

### Características Clave
- **Pasarela multicanal**: Habla con tu agente desde Telegram, Discord, Slack, WhatsApp, Signal, correo electrónico o su propia interfaz de terminal.
- **Trae tu propio modelo**: OpenRouter (más de 200 modelos), Nous Portal, NVIDIA NIM, Z.AI, tu propio endpoint — cambia con `hermes model`.
- **Memoria entre sesiones**: Búsqueda de sesión FTS5 + resumen de LLM significa que el agente recuerda de qué hablaron la semana pasada.
- **Sistema de habilidades**: Memoria procedimental que el agente construye por sí mismo, compatible con el estándar agentskills.io.
- **Siete backends de terminal**: Local, Docker, SSH, Singularity, Modal, Daytona, Vercel Sandbox.
- **Herramienta de navegador integrada**: Maneja un Chromium real a través de Playwright + Chrome DevTools Protocol.

### La Herramienta de Navegador
Hermes puede manejar un navegador Chromium para realizar trabajo real — navegar, leer el DOM, hacer clic, escribir, tomar capturas de pantalla, hacer scraping. Su capa de herramienta de navegador es inusual en un aspecto específico: en lugar de obligarte a usar un solo backend, Hermes soporta **cinco proveedores de navegador intercambiables**:

1. Browserbase (Nube)
2. Browser Use (Nube)
3. Firecrawl (Nube)
4. Camoufox (Local - Firefox stealth)
5. **CDP attach** (Local - cualquier Chromium)

Los proveedores en la nube no pueden cargar extensiones — tú no controlas el navegador remoto. Camoufox se basa en Firefox y no ejecutará una extensión de Chrome MV3. El punto de integración limpio es el quinto: **CDP attach**, donde Hermes se conecta a un Chromium que *tú* iniciaste por separado. Ahí es donde encaja CapSolver.

---

## 🧩 ¿Qué es CapSolver?

[CapSolver](https://www.capsolver.com/?utm_source=official&utm_medium=blog&utm_campaign=hermes) es un servicio líder en resolución de CAPTCHAs que proporciona soluciones impulsadas por IA para omitir los desafíos modernos de CAPTCHA. Con soporte para todos los tipos principales de CAPTCHA y tiempos de respuesta rápidos, CapSolver se integra perfectamente en flujos de trabajo automatizados — ya sea que estés manejando un navegador a través de Playwright, llamando a su API directamente o, como en esta guía, **ejecutando su extensión de Chrome dentro de la sesión de navegador de un agente.**

---

## 💡 ¿Por qué esta integración es diferente?

La mayoría de las integraciones de resolución de CAPTCHA requieren que escribas código — crear llamadas a la API, sondear resultados, inyectar tokens en campos de formulario ocultos. Así es como funciona con herramientas como Crawlee, Puppeteer o Playwright.

**Hermes + CapSolver es fundamentalmente diferente:**

- **Tradicional (Basado en Código)**: Requiere escribir una clase `CapSolverService`, llamar a `createTask()` / `getTaskResult()`, inyectar tokens vía `page.$eval()`, y manejar errores, reintentos y tiempos de espera en el código.
- **Hermes (Lenguaje Natural)**: Solo inicias Chrome una vez con `--load-extension=...` y hablas con tu agente. La extensión maneja todo automáticamente.

**La clave**: La extensión de Chrome de CapSolver se ejecuta dentro del navegador *conectado*. Hermes se conecta a ese navegador a través de CDP y lo maneja normalmente. Cuando el agente navega a una página con un CAPTCHA, la extensión — que se ejecuta en el mismo Chrome, completamente invisible para el agente — detecta el widget, llama a la API de CapSolver e inyecta el token de solución en la página. Para cuando el agente hace clic en Enviar, el formulario ya lleva un token válido.

**Solo necesitas darle tiempo.** En lugar de decirle al agente que "resuelva el CAPTCHA", simplemente dices:
> "Ve a esa página, **espera 60 segundos**, luego haz clic en Enviar."

Eso es todo. El agente no necesita saber que CapSolver existe.

---

## ⚙️ Requisitos Previos
Consulta la [Guía de Instalación](INSTALL.md) para más detalles.

---

## 🚀 Configuración Paso a Paso
- [Paso 1: Descargar la Extensión](INSTALL.md#paso-4-descargar-la-extensión-de-capsolver)
- [Paso 2: Configurar la Clave API](CONFIG.md#paso-2-configurar-tu-clave-api-de-capsolver)
- [Paso 3: Lanzar Chrome con CDP](LAUNCH.md)
- [Paso 4: Conectar Hermes](CONFIG.md#paso-4-decirle-a-hermes-que-se-conecte-vía-cdp)

---

## ✅ Verificación
Consulta la sección de [Verificación](LAUNCH.md#verificación) para asegurar que todo funcione correctamente.

---

## 📄 Licencia
Este proyecto está bajo la Licencia MIT. Consulta el archivo [LICENSE](LICENSE) para más detalles.
