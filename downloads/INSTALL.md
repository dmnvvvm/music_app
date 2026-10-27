# Cadence 1.1.0

This release fixes installed copies staying on an older interface. The current app has **Home**, **Search**, and **Import playlist** in its sidebar, with **Version 1.1.0** near the bottom. The earlier interface has purple controls and **Service playlists**.

## Update the existing Netlify app

1. [Download Cadence-1.1.0-Netlify.zip](./Cadence-1.1.0-Netlify.zip?raw=true). Sign in to GitHub with repository access if prompted.
2. Open the existing **itiscadence** project in Netlify.
3. Drop **Cadence-1.1.0-Netlify.zip itself** into **Already built it?** or the Deploys upload area. Keep it zipped.
4. Wait for **Published**. Open **https://itiscadence.netlify.app** online, leave it open briefly while the update downloads, then reload once.
5. Check for **Import playlist** and **Version 1.1.0**. Future releases offer **Update app**; manual checks are under **Install Cadence / App settings → Check for updates**.

The new offline worker takes over after the complete build downloads. It does not automatically reload a playing music session. Online navigation checks the published homepage; offline navigation keeps the complete saved build. Saved playlists and likes remain in the browser. Imported audio files must be selected again after a reload.

## If the browser still shows the purple interface

Press **Ctrl+Shift+N** in Microsoft Edge and open **https://itiscadence.netlify.app** in the InPrivate window. This uses a fresh browser session without deleting the normal browser's library. If this shows the current design, the normal window is using an old offline copy.

To replace that saved copy in the normal window: open the Cadence tab, press **F12**, select **Application** (possibly under **»**), choose **Service workers**, and click **Unregister** for **itiscadence.netlify.app**. Close the developer tools and refresh the Cadence tab. Unregistering this worker preserves local saved playlists and likes.

## Install as an app

Windows Edge: **⋯ → Apps → Install this site as an app → Install**.

Android Chrome: **⋮ → Add to Home screen / Install app → Install**.

## Windows launcher

[Download Cadence-Install.zip](./Cadence-Install.zip?raw=true), extract it, install Node.js LTS 22+ once, and double-click **Start Cadence.cmd**. Stop an older launcher before opening the new folder. Publishing to Netlify does not replace an older folder on the laptop.

## Playlist import and lyrics

Open **Import playlist → CSV or song list**. Choose a CSV/TSV export or paste `Song title — Artist`, then **Find songs & review → Create playlist**. Songs become a native Cadence playlist with order, repeats, and unresolved entries preserved. Matching transfers song metadata, local-file references, and promotional preview links, rather than Spotify recordings or subscription access.

The microphone icon in the player opens LRCLIB lyrics. Full recordings with verified matching lyrics support timing and line seeking; previews stay unsynced. Online preview quality comes from the provider; original local FLAC/WAV files retain their source bytes. Cadence is an installed web app (PWA), without an APK/EXE.
