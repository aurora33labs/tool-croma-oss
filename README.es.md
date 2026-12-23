![Croma: comprime imágenes en lote en tu propia computadora](docs/img/cover.es.png)

<p align="center"><a href="README.md">English</a> · <b>Español</b></p>

<p align="center">
  <a href="https://railway.com/deploy/cromaaurora33live"><img src="https://railway.com/button.svg" alt="Desplegar en Railway" height="36"></a>
  <a href="https://ko-fi.com/aurora33"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Apóyanos en Ko-fi" height="36"></a>
</p>

# Croma

Comprime, redimensiona y convierte muchas imágenes a la vez, desde tu navegador. Sin cuenta y sin base de datos. Úsalo en tu computadora o en tu propio servidor.

![Cómo funciona: suelta, elige, comprime y descarga](docs/img/how-it-works.es.png)

## Instálalo con un prompt

Pega esto en un agente de IA que pueda ejecutar comandos en tu computadora (Claude Code, Codex, Gemini CLI…):

```text
Instala Croma en mi computadora siguiendo paso a paso https://github.com/aurora33labs/tool-croma-oss/blob/main/INSTALL.md. Dime qué hace cada comando antes de ejecutarlo y, al terminar, abre la app y explícame cómo iniciarla la próxima vez. Háblame en español.
```

## Instálalo a mano

Necesitas [Node.js](https://nodejs.org) 20.9 o posterior.

```bash
git clone https://github.com/aurora33labs/tool-croma-oss.git
cd tool-croma-oss
npm install
npm run build
npm start
```

Abre <http://localhost:3000>. Si prefieres tenerlo en internet, usa el botón **Deploy on Railway** de arriba: no pide ninguna variable.

## Qué hace

- Convierte a **WebP, JPEG, PNG y AVIF**.
- Te deja elegir calidad, ancho y alto para todo el lote.
- Descarga las imágenes una por una o todas juntas.
- Funciona en español e inglés.
- Borra los archivos temporales automáticamente, después de una hora por defecto.

![Qué formato elegir: WebP, AVIF, JPEG o PNG](docs/img/formats.es.png)

> **¿A dónde van mis imágenes?** A la copia de Croma que estés usando. Si corre en tu computadora, no salen de ella. Si corre en un servidor, se suben ahí y se borran al cumplirse el tiempo configurado.

## Configuración

Todo es opcional. Crea un archivo `.env.local` para cambiarlo:

| Variable | Valor inicial | Qué hace |
|---|---|---|
| `NEXT_PUBLIC_MAX_FILES` | `30` | Imágenes por lote |
| `NEXT_PUBLIC_MAX_FILE_MB` | `50` | Tamaño máximo de cada imagen, en MB |
| `NEXT_PUBLIC_HOST` | — | `server` baja los límites para un servidor pequeño (10 imágenes de 20 MB) |
| `FILE_TTL` | `3600` | Segundos antes de borrar un archivo |
| `CLEANUP_INTERVAL` | `15` | Minutos entre limpiezas |

Vuelve a ejecutar `npm run build` después de cambiar una variable `NEXT_PUBLIC_`. La lista completa, con opciones de cola y seguridad, está en [`.env.example`](.env.example).

Las páginas de Términos y Privacidad describen el servicio de Aurora33, por eso están ocultas. Si publicas Croma, usa las tuyas.

## Apoya el proyecto

Si Croma te sirve, [invítanos un café en Ko-fi](https://ko-fi.com/aurora33). ¿Necesitas algo a la medida? [Escríbenos](https://aurora33.org/contacto).

## Licencia

[GNU AGPL-3.0](LICENSE) © [Aurora33](https://aurora33.org). Puedes usar, estudiar, modificar y compartir Croma gratis, también con fines comerciales. Si distribuyes una versión modificada **o la ofreces a otros a través de una red**, debes compartir su código fuente completo bajo la misma licencia.
