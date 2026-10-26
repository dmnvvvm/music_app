# Cadence: updated app download

[Download Cadence-Install.zip](./Cadence-Install.zip?raw=true). Sign in with a GitHub account that has access to this repository if needed. Extract the ZIP on Windows, then open **Cadence/START HERE.html** for the complete Windows and Android guide. The package includes the compiled app; there is no npm install step.

## New features

- **Online music:** search real artists and songs through Apple’s public catalog. Play clearly labeled promotional previews, provided courtesy of iTunes, and open complete releases in Apple Music. Save a preview link to your library, favorites, or a playlist. Online previews do not play automatically in a loop and are not downloaded for offline use.
- **Service playlists:** find playlists on Spotify, Apple Music, YouTube Music, and Deezer, then paste public share links into Cadence. Spotify/Apple/YouTube open their official players inside the app when you choose Open player. Deezer opens externally. These are saved service links; service sign-in/subscription/country/preview limits still apply.
- **Original audio quality:** import genuine WAV or FLAC files and inspect verified bit depth/sample rate/channel details from the player’s quality badge. Files play without another conversion. Tested with real 24-bit/96 kHz audio. Lossless source playback does not guarantee studio mastering or bit-perfect output from your device. The six included offline demos remain compressed previews; no setting can reconstruct a lossless master from them.

## Install or update

For Windows only: install Node.js LTS22+ once from https://nodejs.org/, then double-click **Start Cadence.cmd** in the extracted folder and keep its launcher open. Stop an older launcher before replacing its app files with the new package.

For Android and Windows installed apps: upload the included **dist** folder to an HTTPS static host following START HERE.html. For an existing Netlify app, upload the new dist folder on the existing site’s Deploys page so its app address stays the same. Open Cadence online once, close all Cadence windows, then reopen it so its updated offline worker activates.

This package contains an installable web app (PWA) and local Windows launcher, not an Android APK or Windows EXE installer. Your local imported music is never uploaded and remains session-only.
