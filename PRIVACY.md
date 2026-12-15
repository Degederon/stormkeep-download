# Stormkeep Privacy Policy

**Effective date:** December 15, 2026
**Applies to:** Stormkeep for Windows (Microsoft Store and direct download) and the Stormkeep web page
**Publisher:** Jay Appell

Stormkeep is a storm and tornado warning app. This policy explains what information it uses, where that information goes, and how you can control or delete it.

## The short version

- Stormkeep has **no accounts, no ads, no analytics and no tracking**.
- Your home address and saved places are **stored only on your PC**.
- To show your warnings, Stormkeep sends locations to the weather and map services listed below. It sends only what each service needs.
- Jay Appell does **not** receive, collect, sell or share your information.
- You can delete everything at any time: **About > Delete my data**.

## Information stored on your PC

| Information | Why | Where |
| --- | --- | --- |
| Home location and address | To check warnings and storm paths for your home | Your Windows user folder (`%APPDATA%\Stormkeep`) and the app's browser storage |
| Places you add (name and location) | To watch other places, such as work or family | Same as above |
| Settings (sounds, voices, display) | To remember your choices | Same as above |
| Telegram bot token and chat IDs (only if you set up phone alerts) | To send alerts to your phones | Encrypted with Windows' per-user protection |
| NOAA Weather Wire user ID and password (only if you enter them) | To receive warnings over the Weather Wire | Password encrypted with Windows' per-user protection |
| Which alerts were already announced | So alerts are not repeated after a restart | App's browser storage, kept for 24 hours |
| Debug log (only if you turn it on, or when an error happens) | To find problems | `%APPDATA%\Stormkeep\logs`, deleted after 14 days |

This information never leaves your PC except as described in the next section.

## Information sent to other services

Stormkeep needs the internet to get warnings and radar. When it contacts these services, they receive your computer's IP address, like any website you visit, and the information below.

| Service | What is sent | When |
| --- | --- | --- |
| National Weather Service (api.weather.gov) | Coordinates of your home and places | When checking forecast zones and warnings |
| U.S. Geological Survey (The National Map) | Map area being viewed | While the map is shown |
| U.S. Census Bureau (TIGERweb and Census Geocoder) | Map area being viewed (place names); addresses, towns and ZIP codes you type | When the map shows place names, and when you search or set an address |
| Iowa Environmental Mesonet, Iowa State University | Map area being viewed (radar pictures) | While the radar is shown |
| National Hurricane Center (NOAA) | Nothing personal | Hurricane cones |
| Microsoft (online voices through Microsoft Edge) | The text of spoken announcements, which can include your town name | Only if you choose a Microsoft online "Natural" voice |
| Telegram | Alert text, including the name of the place it is about | Only if you set up Telegram phone alerts |
| Hugging Face (voice downloads) | Nothing personal | Only when you choose an offline voice for the first time |
| GitHub | The app's version number | Update checks in the direct-download version only. The Microsoft Store version is updated by the Store. |

Each service handles this information under its own privacy policy. Stormkeep identifies itself to the National Weather Service by name and version, as the Weather Service asks apps to do.

## Your location

Stormkeep uses your location only if you choose **Use my location** or type an address. Windows asks for your permission before sharing your location, and you can turn location access off in **Windows Settings > Privacy & security > Location**. You can always type an address instead.

## Your choices and control

- **See or change** your home, places and settings in the app's Settings.
- **Delete everything:** **About > Delete my data** removes your home, places, Telegram details, Weather Wire sign-in, announced-alert memory and debug logs from your PC.
- **Uninstall:** removing Stormkeep removes the app. To also remove your data, use Delete my data first, or delete the `Stormkeep` folders in `%APPDATA%` and `%LOCALAPPDATA%`.
- **Turn off** Telegram alerts, the debug log, or online voices at any time in Settings.

## Children

Stormkeep is a general-audience safety app. It does not knowingly collect information from anyone, including children.

## Security

Secrets (the Telegram token and the Weather Wire password) are encrypted with Windows' data protection for your user account. The app's local voice-helper connection is protected with a random key that changes every time Stormkeep starts.

## Changes to this policy

If Stormkeep starts using information in a new way, this page will be updated before that version is released, and the effective date above will change.

## Contact

Questions about privacy: open an issue at https://github.com/Degederon/stormkeep-download/issues
