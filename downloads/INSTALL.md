# Cadence: playlist import, lyrics, and a simpler design

[Download the updated Cadence app](./Cadence-Install.zip?raw=true). Sign in to GitHub using an account that can access this repository if asked. Extract the ZIP, then open **Cadence/START HERE.html** for Windows and Android steps. The compiled app is included; there is no npm installation step for this package.

## What changed

- **Native playlist import:** open Import playlist, choose a CSV/TSV export or paste `song title — artist` lines, then Find songs & review → Create playlist. Cadence creates its own playlist and keeps source order, duplicate songs, and unresolved entries. Matching checks recording versions and metadata; progress, cancellation, and manual selection are supported. A Playlist-template.csv is included to try the flow without a service account.
- **Review missing matches:** choose Find match beside a missing song, correct the search if needed, and select Use this match. The selected recording is inserted at its original position and saved with the playlist.
- **Lyrics:** use the microphone icon in the bottom player. Full recordings with matching lyrics can follow playback and seek by line, with timing adjustment. Unknown versions require review, and short previews show unsynced lyrics because their position in the full song is unknown. LRCLIB is community-contributed, so coverage and correctness vary.
- **Minimal design:** quieter black-and-gray surfaces, clearer Home/Search/Import/library navigation, larger art, readable song rows, and fewer panels and marketing labels.

## Import expectations

CSV/pasted songs is the selected default and does not require Spotify developer setup. Song titles and artists must be present; Spotify URLs alone do not provide that metadata. Existing local recordings and online promotional previews can be matched. Importing the song list does not download Spotify recordings or grant full-song/lossless streaming access. Local imported audio stays available for the current app session.

Optional direct Spotify link import uses a public developer Client ID and PKCE sign-in, never a client secret. Spotify access/development-mode/owned-playlist restrictions still apply. This connection has not been live-verified with a configured user app/account.

## Install or update

For Windows only, install Node.js LTS22+ once from https://nodejs.org/, extract the package and double-click Start Cadence.cmd. Keep the launcher open while listening. Stop an older launcher before replacing the app folder.

For Android/installed Windows apps, deploy the included dist folder at an HTTPS app address following START HERE.html. Update an existing Netlify site through its Deploys page using the new dist folder, keeping the same app address. Open Cadence online, close every Cadence window, then reopen it so the new offline worker activates.

Cadence is an installable web app (PWA) plus a local Windows launcher, not an Android APK/Windows EXE. Original FLAC/WAV files play without extra conversion, while browser/device/source limits still determine final audio quality.
