# Haven

A private wellness hub for your phone: daily mood log, journal, a mood-board "Wall", guided breathing, and a board of wins.
It is a static web app (no server, no account). Everything you write is stored **on your device** in the browser's IndexedDB.

## Put it online with GitHub Pages

1. Create a GitHub repository and push these files to the `main` branch (keep `index.html` at the top level).
2. In the repo: **Settings > Pages > Build and deployment > Deploy from a branch**, choose `main` and `/ (root)`, then Save.
3. After a minute your app is at `https://<your-username>.github.io/<repo-name>/`.

Note: a Pages site is reachable by anyone who has the link. That is fine here, because the site contains only the app itself; your entries live on your phone and never touch GitHub.

## Private hosting with Tailscale (recommended for personal data)

Your entries never leave your phone, but if you also want the *app itself* off the public internet, serve it only to your own devices with [Tailscale](https://tailscale.com) (free for personal use).

1. Create a Tailscale account and install Tailscale on your PC and on your iPhone. Sign in to the same account on both.
2. In the Tailscale admin console, open **DNS** and turn on **MagicDNS** and **HTTPS Certificates**.
3. On the PC, in PowerShell, serve this folder to your tailnet only:
   ```powershell
   tailscale serve --bg "C:\path\to\this\folder"
   ```
   (If your Tailscale version words it differently, run `tailscale serve --help`.) Run `tailscale serve status` to see your private address, which looks like `https://<pc-name>.<tailnet-name>.ts.net`.
4. On the iPhone, with Tailscale connected, open that address in Safari, then **Share > Add to Home Screen**.
5. Never run `tailscale funnel` for this folder: Funnel makes it public. Serve keeps it tailnet-only.

After installing, Haven opens from its saved copy even when the PC is off or the phone is not on Tailscale. You only need the connection to install and to receive updates (the PC must be on for those).

## Install on iPhone

1. Open the Pages link in **Safari**.
2. Tap **Share**, then **Add to Home Screen**.
3. Open Haven from the new icon. It runs full-screen and works offline.

## Your data

- Stored only on the device you use. Nothing is uploaded.
- Use **Settings (gear icon) > Save a backup** now and then; **Restore backup** loads it back, for example on a new phone.
- Safari can clear website data for sites you haven't opened in a while. Installing to the Home Screen and keeping backups protects you.

## Updating the app

After changing any file, bump `VERSION` at the top of `sw.js` (for example `haven-v2`). Phones then pick up the new version the next time they are online.

## AI

The AI features (reflect on an entry, writing prompts, "talk it through", mood patterns) are built in but **switched off** until an AI provider is connected.
They turn on when `window.HAVEN_AI` is defined as an async function `(input, { onText }) => ({ text })`, where `input` is a string or an array of `{ role, content }` messages. See the comment above `let SAMPLE` in `index.html`.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (HTML, CSS, JavaScript) |
| `manifest.webmanifest` | Makes it installable, with name, colours and icons |
| `sw.js` | Service worker: offline support and caching |
| `icons/` | App icons (home screen, browser tab) |
