# Zyro Mobile — Liquid Glass AI

**Zyro** is a personal AI assistant created and owned by **Pankaj Baniya (Pankaj Sir)**, powered exclusively by the **Google Gemini API**.

## Features
- **Ultra-Clear Silver Liquid Glass UI** designed for both **iOS** and **Android** (safe-area aware for notch/Dynamic Island & gesture bar).
- **Installable PWA** (`manifest.json` + `sw.js` + home-screen icons).
- **Password Lock** (salted PBKDF2-SHA256 verification) with a realistic Hindi neural wrong-password voice alert (`assets/wrong_password.wav`).
- **Gemini API Only** (`gemini-3.6-flash` → `gemini-3.5-flash-lite` → `gemini-3.8-flash` fallback). Your API key stays strictly in your own phone's `localStorage`.
- **Voice Input (Mic)**, optional **Auto-Speak Replies**, and **Photo/Camera Attachment** (Gemini Vision).

## Install on Phone
1. Open the deployed HTTPS URL (e.g., GitHub Pages).
2. **iPhone (Safari):** Tap **Share → Add to Home Screen**.
3. **Android (Chrome):** Tap **⋮ → Install app**.
4. Unlock Zyro with the owner password and enter your Gemini API key once in **Settings (⚙️)**.
