# Stormkeep changelog

## 3.0.4 (December 2026)
- Maps and address lookups now use only free U.S. government services: maps from the USGS (The National Map) and place names and addresses from the Census Bureau. Esri is no longer used.
- New **Map style** setting (Display tab): Dark topographic (default), Dark terrain with town names, and Satellite with town names.
- New **Map key** button (or press M) explaining every line, color and symbol on the map.
- State lines and coastlines are shown only when zoomed out, where they line up with the map.
- Address search: type a street address, a town ("Tampa, FL") or a ZIP code. Towns near you are suggested first.
- A home set with "Use my location" now shows the nearest town instead of a street address.

## 3.0.0 (December 2026)
- New welcome screen: what Stormkeep does, the safety notice, setting your home and a test of the alarm.
- Radar rotation heads-ups are calmer: only for rotation that is close, heading your way or a possible tornado, at most once every 15 minutes per place, with nearby areas combined into one message. Still storms are called "nearly stationary".
- Warnings and heads-ups already announced are no longer repeated after a restart or update.
- New **Flash the screen for warnings** (on by default) and **Larger text** options on the Display tab.
- Fixed a slow memory build-up when running for days.
- Errors are logged automatically, and Stormkeep restarts itself in the tray after a crash.
- The offline speech engine is now built in. Offline voices are limited to those licensed for commercial use; if you used one that was removed, Stormkeep switches you to a similar voice.
- Privacy: Telegram details are stored encrypted, **About > Delete my data** removes your information from this PC, and About links to the [privacy policy](PRIVACY.md) and [licenses](THIRD-PARTY-NOTICES.txt).
- Address lookups no longer use OpenStreetMap.

## 2.9.3 (December 2026)
- Announcements are checked word by word: if the voice stops before the end of a sentence, Stormkeep says that sentence again so official warnings are heard in full.
- The debug log now records the last word spoken in every sentence, plus every alarm sound and volume change, to make any problem easy to trace.

## 2.9.2 (December 2026)
- Updates have their own **Updates** tab in the menu, and a green banner at the top of the menu when a new version is ready.
- The quick-bar data button is now called **Refresh**, so it isn't confused with app updates.
- The version list button always matches the version selected.

## 2.9.0 (December 2026)
- Built-in updates: open **About** to see your version and the newest one, then click **Update now**. A green dot on the cog and About buttons means an update is waiting.
- Pick any published version from **All versions** to reinstall it or go back to it. Your settings are kept.
- Checks for updates automatically twice a day (can be turned off), with an option to include test versions.
- Each download is checked against its fingerprint on GitHub before it runs.

## 2.8.0 (December 2026)
- First public release of Stormkeep (formerly Storm Sentinel).
- Past-hour radar loop with an estimated next-hour storm forecast and a heads-up when a storm may reach your area.
- One-click switch between the radar loop and the latest radar picture: click the time at the top of the map, or press **L**.
- Look up any address, city or ZIP to see alerts there, nearby warnings and storms, and add it to your places: magnifying glass button, or press **F**.
- Address suggestions as you type in the Home and Places tabs.
- Smoother radar animation; the time display stays steady while the loop plays.
- About screen with version and safety notice.
- Safer installer that keeps your previous version if an update cannot finish.
