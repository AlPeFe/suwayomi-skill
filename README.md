# suwayomi-skill

Hermes Agent skill for managing [Suwayomi Server](https://github.com/Suwayomi/Suwayomi-Server) — a self-hosted manga reader compatible with Tachiyomi extensions.

## What this does

- Search and browse manga from any installed source
- Add manga to your library
- View manga details and chapter lists
- Download chapters

## Requirements

- [Hermes Agent](https://github.com/outsourc-e/hermes-agent) with Playwright enabled
- Suwayomi Server running on a machine accessible from where Hermes runs

## Setup

Copy `SKILL.md` into your Hermes skills directory:

```bash
cp SKILL.md ~/.hermes/skills/gaming/suwayomi/SKILL.md
```

## Usage

When you ask Hermes to manage manga in Suwayomi, it will load this skill automatically and use the API for reading operations + browser automation for write operations (adding to library, etc).

## API vs Browser Automation

Suwayomi's API handles **read** operations (search, manga details, chapters). **Write** operations (adding to library) require browser automation because the library is a Single Page Application backed by IndexedDB.

## License

MIT
