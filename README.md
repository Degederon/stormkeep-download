<p align="center"><img src="icon.svg" width="96" alt="Stormkeep icon"></p>
<h1 align="center">Stormkeep</h1>
<p align="center"><b>Live tornado, storm and hurricane warnings for your home, with sirens, voice, radar and phone alerts.</b></p>
<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white" alt="Windows 10 | 11">
  <img src="https://img.shields.io/badge/version-2.9.2-8A2BE2" alt="version 2.9.2">
  <img src="https://img.shields.io/badge/License-All%20rights%20reserved-yellow.svg" alt="License: All rights reserved">
</p>

## What it does

| Area | Items |
|---|---|
| 🌪️ **Warnings** | Tornado, severe thunderstorm, extreme wind, flash flood, hurricane, tropical storm and storm surge warnings and watches from the National Weather Service |
| 🚨 **Alarms** | 12 alarm sounds, natural Microsoft voice with offline backup, full-volume alarm for Tornado Emergency and PDS warnings, all-clear announcements |
| 🗺️ **Map** | Live radar or a smooth past-hour loop (one click to switch), warning outlines, storm paths with arrival and clear times, timeline you can scrub |
| 🔮 **Next hour** | Estimated storm movement for the next 30–60 minutes, with a heads-up when a storm may reach your area |
| 🔍 **Look up** | Any address, city or ZIP: alerts there, nearby warnings and storms, distance from home, one click to add it to your places |
| 🌀 **Early heads-up** | Radar-detected tornado rotation (TVS) and strong mesocyclones near your places, often before a warning |
| 🌊 **Hurricanes** | National Hurricane Center forecast cones, tracks and forecast points |
| 📱 **Phones** | Telegram alerts per place (Home, Work, School…) with all-clear messages |
| ⚡ **Fastest feed** | NOAA Weather Wire: warnings pushed within seconds |
| 📻 **No internet** | NOAA Weather Radio alerts through a USB radio receiver |
| ✅ **Health** | Daily self-check and a local status address for monitoring apps such as Heartbeat |

## Features

- **Runs in the tray** and starts with Windows. Closing the window keeps it watching.
- **Never slowed down** in the background, unlike a browser tab.
- **Windows notifications** for every alert, and the window jumps to the front for nearby tornadoes.
- **Kiosk mode** for a dedicated screen or wall display.
- **Auto-zoom** flies to each important new alert, then back to your view.
- **Keyboard shortcuts**: H home, L loop or live radar, F look up a place, K kiosk mode.

## Download

**[⬇ Download the latest version](../../releases/latest)**: click **Stormkeep Setup.exe** under *Assets*.

Needs Windows 10 or 11 (64-bit). Nothing else to install.

## Install

1. Double-click **Stormkeep Setup.exe**.
2. If Windows shows *"Windows protected your PC"*, click **More info**, then **Run anyway**. This appears because Stormkeep is new and not yet signed by a big publisher.
3. Click **OK** on *"Install Stormkeep on this computer?"*.
4. Stormkeep opens. Click the **cog** (bottom-right of the map) and set your home on the **Home** tab.

It is now in the Start menu and on the desktop, starts with Windows, and watches from the tray (bottom-right, near the clock).

- **Update:** click **Update now** on the green banner, or open the **Updates** tab in Stormkeep's menu, or download and run the newer *Stormkeep Setup.exe*. Your settings are kept. (Versions before 2.9.0 need the download once.)
- **Uninstall:** Windows **Settings → Apps → Installed apps → Stormkeep → Uninstall**.

## Optional connections

### NOAA Weather Wire (fastest warnings)
 (fastest warnings)

1. Email **NWWS.Issue@noaa.gov** and ask for an NWWS Open Interface (NWWS-OI) account. Include your first and last name, company (you can write "Personal"), address, phone and email. Approval can take 10 days or more.
2. When the user ID and password arrive, open Stormkeep → cog → **Checks** tab → **Windows app connections**.
3. Type the user ID and password and click **Save to Windows app**. The status changes to **connected**.

### NOAA Weather Radio receiver (works without internet)

1. Buy an RTL-SDR USB radio receiver (for example RTL-SDR Blog V4) with its antenna.
2. Install its driver with **Zadig** (https://zadig.akeo.ie/): plug in the receiver, choose *Bulk-In, Interface (Interface 0)*, select *WinUSB*, click *Replace Driver*.
3. Download Windows builds of **rtl_fm** (from the rtl-sdr release) and **multimon-ng**, and put both in one folder, for example `C:\SDR`.
4. Look up your local NOAA Weather Radio frequency on the NWS station list (https://www.weather.gov/nwr/station_search).
5. In Stormkeep → **Checks** → **Windows app connections**, enter this command (with your frequency) and click **Save to Windows app**:

   ```
   C:\SDR\rtl_fm -f 162.550M -s 22050 -g 40 - | C:\SDR\multimon-ng -t raw -a EAS -
   ```

6. The status changes to **running**. Keep the computer on a battery backup so it still works in a power cut.

### Heartbeat or other monitors

Add this address to your monitor. It answers **200** when everything works and **503** when something is wrong (no weather data, a failed self-check, the Weather Wire or radio receiver down, or the page not responding):

```
http://localhost:8765/health
```

`http://localhost:8765/status` returns all the details as JSON.

### Phone alerts (Telegram)

1. Use your existing HouseCall Telegram bot, or create one with **@BotFather** and copy its token.
2. Cog → **Places** tab: paste the token, then have everyone send the bot a message and click **Find IDs**.
3. Put the IDs in **Home chat IDs** and on each place. Click **Send test message**.

## What's new

See the [changelog](CHANGELOG.md).

## Privacy


Everything runs on your computer. Stormkeep downloads public weather data (National Weather Service, Iowa Environmental Mesonet, National Hurricane Center) and address lookups (Esri). Your settings stay on this PC; the Weather Wire password is encrypted for your Windows account. Phone alerts go only to the Telegram chats you enter. The status address only answers on this computer.

## Safety notice

Stormkeep is not an official warning service and is not affiliated with or endorsed by the National Weather Service. Alerts can be late or missed if the internet, a data source, your computer or its sound fails, and storm paths and forecasts are estimates. Always have a second way to receive warnings, such as a NOAA Weather Radio or Wireless Emergency Alerts on your phone, and follow your local officials.

## License

Copyright © 2026 Jay Appell. All rights reserved. You may download and run the official release for your own use. See [LICENSE](LICENSE).
