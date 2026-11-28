<p align="center">
  <img src="screenshots/icon.png" width="96" height="96" alt="Switchback">
</p>

<h1 align="center">Switchback Analyzer</h1>

<p align="center">
  Telemetry for sim racing. Reads Kart Racing Pro today.<br>
  Your engine's power curve, whether you are in its power band, and where on the lap the time goes.
</p>

<p align="center">
  <a href="https://github.com/switchback-se/krp-analyzer-releases/releases/latest"><img src="https://img.shields.io/github/v/release/switchback-se/krp-analyzer-releases?label=latest&color=d9f21c&labelColor=0d0d0d" alt="Latest version"></a>
  <a href="https://github.com/switchback-se/krp-analyzer-releases/releases"><img src="https://img.shields.io/github/downloads/switchback-se/krp-analyzer-releases/total?label=downloads&color=d9f21c&labelColor=0d0d0d" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-d9f21c?labelColor=0d0d0d" alt="Windows 10 and 11">
</p>

<p align="center">
  <a href="https://github.com/switchback-se/krp-analyzer-releases/releases/latest"><b>Download for Windows</b></a>
</p>

![The Live tab: in the power band, with the gap to the fastest lap](screenshots/live.png)

> Until version 0.3.1 the app was called Switchback KRP Analyzer. Updating replaces the old app with the new name and keeps your settings and recordings. The screenshots below still show the old name in the top bar.

## What it does

The app listens to the telemetry Kart Racing Pro already sends over UDP and turns it into answers while you drive and after the session. Nothing is installed into the game.

### Dyno

Power and torque against engine speed, worked out from how the kart accelerates at full throttle, with the peak and the power band marked. Underneath, where on the rev range your full-throttle time is actually spent.

Save a curve before you change something on the engine, then lay the next session over it and see the difference at every engine speed.

![The Dyno tab](screenshots/dyno-hero.png)

### Driving

Any lap laid over your fastest one, compared at the same place on the track. The gap as it opens and closes round the lap, a map of where time is lost and gained, and every corner ranked by what it cost: braking point, slowest speed and where the throttle came back.

It also adds up your best pass through every corner into the lap time that is already in you.

![Gap to the fastest lap](screenshots/driving-gap.png)

![Corner by corner](screenshots/driving-corners.png)

### Overlay

See-through figures on top of the game that let every click through: band state, the live gap to your fastest lap, engine speed against the band, and a shift light for karts with a gearbox.

![The overlay](screenshots/overlay.png)

### Laps and gearing

How much of each lap's full-throttle time was spent in the band, the lowest and highest engine speed out of every corner, and an estimate of the lap time on the rear sprockets around the one you have fitted. The app reads the gearing from the telemetry, so it follows a change of sprocket by itself and lists your own laps on every sprocket you have tried. It also reads the setup from the game's own files and shows each change beside the laps driven after it.

![The Laps tab](screenshots/laps.png)

![The Gearing tab](screenshots/gearing.png)

### For karts with a gearbox or a clutch

Shift points for every gear, next to where you actually change up. For a clutch: how long it slips each lap, the engine speed it holds, and the road speed it locks up at. And for any engine, power against engine temperature.

![Shift points and temperature](screenshots/shift-points-and-temperature.png)

## Install

1. [Download the latest installer](https://github.com/switchback-se/krp-analyzer-releases/releases/latest), the file ending in `-setup.exe`, and run it.
   Windows may say the publisher is unknown: choose **More info**, then **Run anyway**.
2. Start the app and open **Setup**. Press **Write proxy_udp.ini** to switch on the game's telemetry. It writes that one file in the game's folder and keeps a backup of the old one.
3. Start Kart Racing Pro and go out on track. The **Live** tab comes alive.
4. Enter the weight of kart and driver on the **Dyno** tab, and hold the throttle wide open along the straights. The curve appears after a few seconds of it.

No game at hand? **Setup** has demo data that drives a simulated kart, so you can look round every screen first.

## Requirements

| | |
|---|---|
| System | Windows 10 or 11, 64-bit |
| Game | Kart Racing Pro, release 8 or later |
| Overlay | The game in windowed or borderless mode. Exclusive fullscreen hides every other window. |

## Updates

The app updates itself from this page. It checks when it starts and installs a newer version then, or when you press the button: never while you are driving. Every update is signed, and the app refuses one that is not. The switch is in **Setup**.

## Your data

From version 0.3, the app shares telemetry with Switchback so the analysis can be checked against real sessions and improved. Using the app means sharing this; it asks you to agree the first time it starts.

**Sent while the kart is on track**

- Every telemetry packet the game sends: speed, engine speed, position, pedals, steering, temperatures and lap times, with the kart and the track.
- The kart's setup, from version 0.4: the name of the setup you have loaded, the settings in its file, and each change you make to it.
- What the app worked out from it: the power curve, laps, gearing and the settings you entered, such as the weight.
- The app's version, your operating system and a random ID made up for your installation.

**Not sent**

- Your driver name in the game: it is removed before anything leaves your PC.
- Your Windows user name, files, or anything from outside the game's telemetry.
- Your network address is not stored by the service.
- Demo data, and recordings you open.

You can delete everything your installation has sent at any time, under **Setup**, **Telemetry**. Recordings you make with the **Record** button stay in your Documents folder as before. The app also contacts this page, to look for a newer version.

## Good to know

- This is an early release. The analysis has been tested against simulated data; reports from real sessions are very welcome.
- Power and torque are at the wheels, and their level follows the weight you enter. Where the curve peaks and how wide the band is depend on it very little.
- The screenshots show the app's built-in demo kart.

## Feedback

Found something that looks wrong, or a kart the app does not read properly? [Open an issue](https://github.com/switchback-se/krp-analyzer-releases/issues). A recording from the app's **Record** button helps a great deal.

## Screenshots for web and press

The images in [`screenshots/`](screenshots) are 2880 pixels wide and free to use when writing about the app. `overlay-transparent.png` has a transparent background, for placing over your own picture.

---

<p align="center">
  Made by <b>Switchback</b>.<br>
  Kart Racing Pro is made by PiBoSo. This app is not affiliated with or endorsed by PiBoSo.
</p>
