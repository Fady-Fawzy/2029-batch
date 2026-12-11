# CMP Batch 2029 Hub

A web hub for Cairo University Computer Engineering students (batch 2029): news, schedules and deadlines in one place. It installs as a Progressive Web App and keeps an offline page through a service worker.

## What's here

- `index.html`, `styles.css`, `app.js`: the site
- `manifest.json`, `sw.js`, `offline.html`: install and offline support
- `openai-config.js`: optional settings for the chat assistant. It runs in a free local mode when no key is set. Never commit a real API key here.

## Run it

Serve the folder with any static server (for example `npx serve .`) so the service worker can register.
