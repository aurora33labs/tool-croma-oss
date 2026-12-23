![Croma: compress images in bulk on your own computer](docs/img/cover.png)

<p align="center"><b>English</b> · <a href="README.es.md">Español</a></p>

<p align="center">
  <a href="https://railway.com/deploy/cromaaurora33live"><img src="https://railway.com/button.svg" alt="Deploy on Railway" height="36"></a>
  <a href="https://ko-fi.com/aurora33"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support us on Ko-fi" height="36"></a>
</p>

# Croma

Compress, resize and convert many images at once, from your browser. No account and no database. Run it on your computer or on your own server.

![How it works: drop, choose, compress and download](docs/img/how-it-works.png)

## Install it with a prompt

Paste this into an AI agent that can run commands on your computer (Claude Code, Codex, Gemini CLI…):

```text
Install Croma on my computer by following https://github.com/aurora33labs/tool-croma-oss/blob/main/INSTALL.md step by step. Tell me what each command does before you run it, and when you finish open the app and explain how to start it next time.
```

## Install it by hand

You need [Node.js](https://nodejs.org) 20.9 or later.

```bash
git clone https://github.com/aurora33labs/tool-croma-oss.git
cd tool-croma-oss
npm install
npm run build
npm start
```

Open <http://localhost:3000>. To have it on the internet instead, use the **Deploy on Railway** button above: no variables are required.

## What it does

- Converts to **WebP, JPEG, PNG and AVIF**.
- Lets you choose the quality, width and height for the whole batch.
- Downloads images one by one or all together.
- Works in English and Spanish.
- Deletes temporary files automatically, after one hour by default.

![Which format to pick: WebP, AVIF, JPEG or PNG](docs/img/formats.png)

> **Where do my images go?** To the copy of Croma you are using. If it runs on your computer, they don't leave it. If it runs on a server, they are uploaded there and deleted after the set time.

## Settings

Everything is optional. Create a `.env.local` file to change it:

| Variable | Default | What it does |
|---|---|---|
| `NEXT_PUBLIC_MAX_FILES` | `30` | Images per batch |
| `NEXT_PUBLIC_MAX_FILE_MB` | `50` | Maximum size of each image, in MB |
| `NEXT_PUBLIC_HOST` | — | `server` lowers the limits for a small server (10 images of 20 MB) |
| `FILE_TTL` | `3600` | Seconds before a file is deleted |
| `CLEANUP_INTERVAL` | `15` | Minutes between cleanups |

Run `npm run build` again after changing a `NEXT_PUBLIC_` variable. The full list, with queue and security options, is in [`.env.example`](.env.example).

The Terms and Privacy pages describe Aurora33's own service, so they are hidden. If you publish Croma, use your own.

## Support the project

If Croma is useful to you, [buy us a coffee on Ko-fi](https://ko-fi.com/aurora33). Need something custom? [Write to us](https://aurora33.org/contacto).

## License

[GNU AGPL-3.0](LICENSE) © [Aurora33](https://aurora33.org). You can use, study, modify and share Croma for free, also commercially. If you distribute a modified version **or offer it to others over a network**, you must share its complete source code under the same license.
