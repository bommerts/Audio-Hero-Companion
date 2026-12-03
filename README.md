# Audio Hero Companion

Standalone companion app for [Audio Hero](https://bommerts.com/audiohero/). Turn a
spare Windows PC into a streaming companion for Audio Hero, without installing the
full app.

![Audio Hero Companion settings page showing status, connected apps, active streams, connection details, and Home Assistant integration](docs/screenshot.png)

## Download

Get the latest installer from the
[Releases page](https://github.com/bommerts/Audio-Hero-Companion/releases/latest).
The file name includes the version, for example `AudioHeroCompanionSetup-3.0.0.exe`.

## Requirements

- Windows 10 or 11 (64-bit)
- Microsoft Edge WebView2 Runtime (already present on most Windows 11 PCs; the
  installer offers to add it if it is missing)
- On the same local network as your Audio Hero apps (Windows, Android, iPhone or
  Mac)

## What it does

- Streams web music (YouTube Music, Apple Music, Spotify and others), radio, local
  music files and PC audio to your devices
- Runs automations on a schedule, even when no Audio Hero app is open
- Installs per-user (no admin rights for the app itself), runs in the system tray
  with its settings in your browser, and keeps itself up to date automatically
  from this Releases page
