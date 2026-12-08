<div align="center">
# MuseAi-Game-Musemon
![Musemon hero banner](assets/hero.svg)

> MUSEMON, the FED-OS Resistance — a shared-map pixel prototype with invite-only login, built on Vite and Supabase.
![Muse AI](https://img.shields.io/badge/Muse%20AI-7c5cfc?style=for-the-badge)
![museai](https://img.shields.io/badge/museai-7c5cfc?style=flat-square)
![FedPromptly](https://img.shields.io/badge/FedPromptly-fedpromptly.com-ff7a59?style=flat-square)
</div>
---

# MUSEMON - The FED-OS Resistance

Shared-map pixel prototype built from the supplied handoff: invite-only email login, player presence, movement and server-issued markdown save tokens. Web frontend uses Vite + vanilla JS; backend uses Supabase; Android uses Capacitor; desktop uses Tauri 2.

## Diagrams

![MUSEMON platform stack](images/platform-stack.png)

![MUSEMON login and presence flow](images/login-presence-flow.png)

![MUSEMON save token flow](images/save-token-flow.png)

Start with docs/DEPLOYMENT.md. Existing Supabase schemas require review before running the initial SQL. Nothing has been deployed or changed in your account.

Run `npm install` and `npm run dev` for local web. An offline movement demo is available on the login screen.

Set config.js AUTH_REDIRECT_URL to your actual deployed Pages index.html URL before native builds. Native callback URL import is provided as a temporary alternative to native deep links.

ZIP includes source and GitHub workflows, not compiled APK/EXE/DMG files. Payment links were not provided; no live payment widgets are invented. Original paid fonts are not bundled. Original art/audio is not provided: canvas shapes and generated icons are placeholders.

Not tested against your live Supabase project or native compilers. See docs/SECURITY.md before inviting production users.
