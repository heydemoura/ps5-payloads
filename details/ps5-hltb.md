# PS5 HowLongToBeat

Native HowLongToBeat completion estimates on the PS5 home screen.

## Features

- Main Story, Main + Extra, and Completionist estimates in one native panel
- Displays for games with or without played time, without focusing Play Game
- Works with logo-artwork games, localized names and newly installed games
- Persistent 30-day file cache; results older than 7 days refresh in the background
- Fetches times for the installed library when the payload loads
- Background lookups with bounded resources and cleanup when switching games

## Usage

1. Send `hltb.elf` to the console's ELF loader (port 9021).
2. Highlight a game on the home screen. Its completion metrics appear after the cache check or first lookup.
3. Restart ShellUI or reboot before loading over an older resident version.

v0.3.0 was tested on firmware **13.60**. Firmware **12.20** was tested with v0.2.0, but not yet with v0.3.0. No other firmware has been tested. The original game title and played-time controls are preserved. Estimates depend on HowLongToBeat title matching; unavailable extra/completionist estimates display `N/A`.

## Source

[GitHub Repository](https://github.com/heydemoura/ps5-hltb) · [Releases](https://github.com/heydemoura/ps5-hltb/releases)
