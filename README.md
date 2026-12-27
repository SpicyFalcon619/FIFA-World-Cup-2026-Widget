# World Cup Widget 26

**A small desktop widget for the 2026 FIFA World Cup**: live scores, the schedule, group tables and top scorers in a frameless window that can stay on top of everything else. Built with Tauri: a Rust backend that fetches the data and a React window that shows it.

> **Status: no longer maintained.** The tournament is over and there will be no more releases from this version.

> **If you installed it, please uninstall it.** The private key that signed its updates was once committed to this repository, so an update could be forged. The key file has been removed from the code, but the installed app still trusts it. Building from source for your own use is fine.

## What it does

- **Scoreboard:** live matches with the minute, scorers and match details
- **Schedule:** every match, with filters and a countdown, in your own time zone
- **Standings:** group tables, the knockout grid and top scorers
- **Compact mode:** a small strip with the current or next match
- Always on top, adjustable background opacity, and desktop notifications

## How it works

| Part | Where |
|---|---|
| Polling, caching and parsing of match data | `src-tauri/src/polling/` (Rust) |
| Window effects and commands | `src-tauri/src/window_effects`, `src-tauri/src/commands/` |
| The interface | `src/` (React, TypeScript, Zustand, Tailwind CSS, Framer Motion) |

Live scores come from ESPN's public scoreboard, and teams, fixtures and groups from worldcup26.ir. Neither is an official or guaranteed interface, so the data can stop working at any time.

## Run it from source

You need Node.js 20 or newer, Rust, and [Tauri's prerequisites](https://tauri.app/start/prerequisites/).

```bash
git clone https://github.com/SpicyFalcon619/FIFA-World-Cup-2026-Widget.git
cd FIFA-World-Cup-2026-Widget
npm install
npm run tauri dev
```

## Not affiliated

A student project by Ahmad Maruf Hossain ([@SpicyFalcon619](https://github.com/SpicyFalcon619)). Not affiliated with FIFA or ESPN.
