# MiniFeather Client + Voice Chat

This repository contains the MiniFeather browser extension and its separate WebRTC signaling server.

## 1. Browser extension

Load the repository root as an unpacked Chrome/Chromium extension:

1. Open `chrome://extensions`.
2. Turn on **Developer mode**.
3. Click **Load unpacked**.
4. Select the repository root (the folder containing `manifest.json`).
5. Open MiniBlox and open the MiniFeather GUI.

## 2. Voice server

The `voice-server/` folder is **not** loaded into Chrome. It runs as a normal Node.js service.

Local test:

```bash
cd voice-server
npm install
npm start
```

The local signaling URL is:

`ws://127.0.0.1:8787`

For friends on other PCs, deploy `voice-server/` to a public host that provides HTTPS/WSS. The included `render.yaml` can be used with Render. After deployment, use the service's secure WebSocket URL, for example:

`wss://your-service.onrender.com`

Put that URL into **MiniFeather → Voice Chat → Signaling Server**.

## Important

The signaling server only exchanges WebRTC signaling data. Voice audio is sent peer-to-peer between connected browsers.

Do not commit secrets, API keys, or private deployment credentials to this repository.
