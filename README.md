# Switchback KRP Analyzer

A Windows app for Kart Racing Pro that works out your engine's power curve from the game's telemetry and shows, while you drive, whether the engine is in its power band and how you are doing against your fastest lap.

**[Download the latest version](https://github.com/switchback-se/krp-analyzer-releases/releases/latest)**: take the file ending in `-setup.exe`.

## Install

1. Run the installer. Windows may say the publisher is unknown: choose *More info*, then *Run anyway*.
2. Start the app and open **Setup**. It switches on the game's UDP telemetry by writing one file, `proxy_udp.ini`, in the game's folder. Nothing else is installed into the game.
3. Start Kart Racing Pro and go out on track.

For the overlay on top of the game, run the game windowed or borderless.

## Updates

The app updates itself from this page. It checks when it starts, and installs a newer version only then or when you press the button, never while you are driving. Every update is signed and the app refuses one that is not.

## What is here

Only the installers and `latest.json`, the file the app reads to find the newest version.

Kart Racing Pro is made by PiBoSo. This app is not affiliated with or endorsed by PiBoSo.
