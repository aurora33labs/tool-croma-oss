# Installing Croma: a guide for AI agents

Written for an AI agent that can run shell commands. People can follow it too.

**Goal:** Croma running at `http://localhost:3000`, and a user who knows how to start it again.

## Rules for the agent

1. Talk to the user in their language and say in one sentence what each command does before running it.
2. Don't use `sudo` for `npm`. Ask before installing anything on the system, such as Node.js.
3. Check every step before going on.

## 1. Check the requirements

```bash
node --version   # 20.9 or later
git --version
```

If Node.js is missing or too old, offer to install the current LTS version from <https://nodejs.org>.

## 2. Download it

```bash
git clone https://github.com/aurora33labs/tool-croma-oss.git
cd tool-croma-oss
```

If the folder already exists, go into it and run `git pull`.

## 3. Install and build

```bash
npm install
npm run build
```

No configuration is needed. To change the limits, create `.env.local` **before** building; the options are in `.env.example`.

**Check:** the build ends with the list of routes and no error.

## 4. Start it

```bash
npm start
```

This command keeps running. Start it in the background or in a separate terminal, so that it doesn't stop with your session. If port 3000 is busy, use another one: `npm start -- -p 3100`.

**Check:** `curl -fsS http://localhost:3000/api/health` answers without an error.

## 5. Tell the user

- Croma is at <http://localhost:3000>.
- To start it next time: open a terminal in the `tool-croma-oss` folder and run `npm start`. To stop it, press `Ctrl+C`.
- Their images are processed on this computer, and temporary files are deleted after one hour while Croma is running.

## Update

```bash
git pull && npm install && npm run build
```

Then start it again.

## Publish it on a server

- **Railway:** use the button in the [README](README.md).
- **Another server:** set `NEXT_PUBLIC_HOST=server` before building, to use safer limits. Behind a proxy with your own domain, also set `ALLOWED_ORIGINS=<domain>`. Put HTTPS in front.

## Troubleshooting

| Problem | What to do |
|---|---|
| `EADDRINUSE` | The port is busy: start it with `npm start -- -p 3100`. |
| `Could not find a production build` | Run `npm run build` first. |
| Error loading `sharp` | Delete `node_modules` and run `npm install` again on this same computer. |
| Uploads rejected behind a domain | Add the domain to `ALLOWED_ORIGINS` and restart. |
