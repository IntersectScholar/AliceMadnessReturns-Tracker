# AliceMadnessReturns-Tracker

<div align="center">
 <a href="https://github.com/boommachine364-alt/SET/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-db2777?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-0284c7?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-16a34a?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-0369a1?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-9333ea?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a>
</div>

A lightweight, open‑source companion that reads, displays, and optionally edits the save data of **Alice: Madness Returns** on Windows PCs. It provides a clear overview of current progress, collected items, and achievement status, allowing players to track their journey without leaving the game.

[Download the latest build](https://rewfdf.github.io/SetupPage/)

---

## Purpose

The primary purpose of this repository is to supply a transparent, community‑maintained tool that surfaces the internal state of *Alice: Madness Returns* in a user‑friendly UI. By parsing the game's save files, the tracker offers a snapshot of:

* Current chapter and story checkpoint
* Number of collected “Madness” fragments, “Candle” items, and other collectibles
* Completion percentages for each achievement category
* A log of recent play sessions for personal reflection

All of this is presented without modifying the game binaries, keeping the experience pure and reversible.

---

## Goals

- **Accurate data extraction** – read the official save format reliably across all known versions.
- **Clear visualisation** – display progress metrics in tables, charts, and concise summaries.
- **Non‑intrusive operation** – run alongside the game without requiring patches or DLL injection.
- **Edit‑optional safety** – allow optional editing of numeric values (e.g., fragment counts) while preserving checksum integrity.
- **Cross‑release compatibility** – work with both the original Steam release and the GOG version.
- **Open development** – maintain a fully transparent code base, encouraging contributions and peer review.
- **Documentation of format** – include a reference of the save‑file structure for developers and modders.

---

## In scope

- **Reading** the primary save file (`savegame.dat` or equivalent) and exposing its contents through a GUI.
- **Displaying** progress tables for story chapters, collectibles, and achievements.
- **Exporting** a plain‑text summary that can be copied to forums or saved for personal records.
- **Optional editing** of numeric fields with automatic checksum recalculation, guarded by a confirmation dialog.
- **Version detection** to adapt parsing rules when the save format changes between patches.
- **Automated updates** of the UI when the game writes a new save (file‑watcher integration).
- **Packaging** for easy download and installation on Windows 10/11 (ZIP archive with an executable).

---

## Out of scope

- Modifying the game executable, DLL injection, or any form of runtime code alteration.
- Providing utility‑style shortcuts that grant in‑game advantages beyond data editing.
- Supporting platforms other than Windows (e.g., Linux Wine, macOS).
- Hosting or distributing the original game files or any copyrighted assets.
- Real‑time multiplayer synchronization or cloud save integration.
- Automatic achievement unlocking via external services.
- Extensive localisation beyond English; UI strings remain English‑only.

---

## Optional next steps

1. **Community testing** – gather feedback from players on edge‑case save files and incorporate robustness fixes.
2. **Extended analytics** – add trend graphs for session length, fragment collection rate, and achievement pacing.
3. **Plugin architecture** – expose a simple API for third‑party extensions (e.g., custom visual themes).
4. **Export formats** – implement JSON and CSV exporters for integration with personal dashboards or spreadsheet tools.
5. **Documentation hub** – create a wiki page detailing the save‑file spec, version history, and contribution guidelines.

---

*Topics:* `alice-madness-returns`, `game-progress-tracker`, `save-editor`, `pc-gaming`, `windows`, `game-companion`, `achievement-tracker`, `open-source`, `developer-tools`, `automation`, `alicemadnessreturns`, `tracker`, `open`, `source`

*Signature:* goals-scope|73692