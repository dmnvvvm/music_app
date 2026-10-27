# Open Cadence on Netlify

## Fix Page not found after Netlify Drop

1. [Download Cadence-Netlify.zip](./Cadence-Netlify.zip?raw=true). Sign in to GitHub with an account that can access this repository if asked.
2. Return to your existing Netlify project.
3. Drop **Cadence-Netlify.zip itself** into **Already built it?** or the project’s Deploys upload area. Do not extract it or upload the whole Windows package.
4. Wait for **Published**, then open the project’s HTTPS app address.

This ZIP has index.html, assets, audio, artwork, icons, the manifest, and the offline worker directly at its root. Cadence-Install.zip is the separate Windows/all-files package; its app is nested under dist and uploading that entire package as a site causes a root404.

## Install the app

Windows Edge: open your working HTTPS app link → **⋯ → Apps → Install this site as an app** → **Install**. Android Chrome: open the same link → **⋮ → Add to Home screen/Install app** → **Install**. Stay online briefly on first use to cache the six included demos.

## Windows without hosting

[Download Cadence-Install.zip](./Cadence-Install.zip?raw=true), extract it, install Node.js LTS22+ once, then double-click **Start Cadence.cmd**. Keep the launcher open. The full guide is **START HERE.html** inside that package.

## Features and limits

Native CSV/pasted-song imports preserve order, repeats, and unresolved songs. Lyrics support exact full-recording synchronization and safe unsynced previews. Song-list import transfers metadata and matches, not Spotify recordings or subscription access. Local files remain session-only. Cadence is an installable web app (PWA); no APK/EXE is included.
