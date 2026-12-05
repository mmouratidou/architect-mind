# ARCHITECT MIND

A free, private focus and study app designed with ADHD brains in mind. Check in on your state, get a session shaped to it, and train attention, memory and reasoning.

- Single-file web app (`index.html`), installable as a PWA, works offline.
- No accounts, no analytics. All data stays in the browser's localStorage on the user's device.
- Progress can be moved between devices with a backup file, optionally encrypted (AES-GCM 256, PBKDF2 key). Passphrases are never stored.
- Fonts self-hosted; strict Content-Security-Policy in `netlify.toml`.

**Not a medical device.** ARCHITECT MIND is a focus and study tool. It does not diagnose, treat or monitor ADHD or any other condition.

Deployed on Netlify: https://adhd-focus-flow-app.netlify.app
