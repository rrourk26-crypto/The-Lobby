# The Lobby

A desktop wrapper for your AI chat room app — a room of ten fictional
personalities plus one neutral "Llama" participant, all driven by any
OpenAI-compatible model server (Ollama, LM Studio, OpenAI, OpenRouter, etc).

This folder is the full Electron source, in case you want to modify it or
rebuild the installer yourself.

## What's inside

- `main.js` — Electron entry point. Opens a splash screen (your loader.jpg),
  then the main app window (your index.html) with a native menu.
- `app/index.html` — your original chat room app, unmodified.
- `app/splash.html` — tiny wrapper that shows loader.jpg while the app boots.
- `app/logo.jpg`, `app/loader.jpg` — your original art assets.
- `build/icon.ico`, `build/icon.png` — app icon generated from logo.jpg.
- `package.json` — app metadata + electron-builder config (installer name,
  icon, shortcuts).

## Rebuilding the installer yourself (on Windows)

1. Install [Node.js](https://nodejs.org) (includes npm).
2. Open a terminal in this folder and run:
   ```
   npm install
   npm run dist
   ```
3. The installer will appear in `release/The Lobby Setup 1.0.0.exe`.

Running it on Windows is the most reliable option since electron-builder's
Windows target is designed to run there natively (no Wine needed).

## Changing the icon

If you make a new `.ico`, drop it in `build/icon.ico` (must contain a
256x256 image — most online "jpg/png to ico" converters handle this
automatically) and rebuild.

## Notes on the app itself

- All settings (API key, model, characters, room name, theme) are saved to
  local storage inside the app — nothing is sent anywhere except to whatever
  API endpoint you configure in Settings.
- Because this is a plain HTML/JS app with no Node dependencies in the
  renderer, it runs happily inside Electron exactly as it did in the
  Android WebView APK you already had.
