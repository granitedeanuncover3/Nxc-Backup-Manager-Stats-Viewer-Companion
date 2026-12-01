# Nxc-Backup-Manager-Stats-Viewer-Companion

**Author:** granitedeanuncover3

A lightweight companion application that helps you back up game save files and view player statistics in a clear, organized interface.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Installation](#installation)
- [Quick Start Guide](#quick-start-guide)
- [Configuration](#configuration)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

Nxc-Backup-Manager-Stats-Viewer-Companion is an open‑source tool designed for gamers who want a reliable way to protect their save data and keep track of in‑game statistics. It runs alongside your favorite titles, automatically copying save files to a secure location and presenting statistical information through a clean overlay.

---

## Key Features

- **Automatic Save Backups** – Detects supported games and creates timestamped copies of save files.
- **Statistics Viewer** – Parses game logs and displays player performance metrics (scores, levels, achievements, etc.).
- **Cross‑Platform Support** – Works on Windows and Linux (experimental).
- **Customizable Paths** – Define source and destination folders for each game.
- **Overlay Dashboard** – Quick glance at stats without leaving the game.
- **Open‑Source** – Fully transparent codebase under the MIT license.

---

## Installation

1. Click the button below to go to the download page.
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Download the latest release archive for your operating system.

3. Extract the contents to a folder of your choice.

4. (Optional) Add the folder to your system’s `PATH` to run the program from any terminal.

---

## Quick Start Guide

```bash
# Navigate to the installation folder
cd path/to/Nxc-Backup-Manager-Stats-Viewer-Companion

# Run the program (Windows)
.\nxc-companion.exe

# Run the program (Linux)
./nxc-companion
```

The first launch will open a setup wizard where you can:

1. Select the games you want to manage.
2. Choose backup destinations (local drive, external storage, or cloud folder).
3. Configure which statistics to display in the overlay.

After saving the configuration, the companion will start monitoring the selected games automatically.

---

### Example `config.json`

```json
{
 "games": [
    {
      "name": "Example Game",
      "savePath": "C:\\Users\\%USERNAME%\\SavedGames\\ExampleGame",
      "backupPath": "D:\\GameBackups\\ExampleGame",
      "statsFile": "C:\\Users\\%USERNAME%\\AppData\\Roaming\\ExampleGame\\stats.log"
    }
 ],
 "overlay": {
    "enabled": true,
    "refreshIntervalSec": 10,
    "position": "top-right"
 },
 "logging": {
    "level": "info",
    "file": "logs/app.log"
 }
}
```

- **`savePath`** – Folder where the game stores its save files.
- **`backupPath`** – Destination for copied saves.
- **`statsFile`** – Path to the file that contains raw statistics data.
- **`overlay.enabled`** – Turn the on‑screen display on or off.

Edit the JSON file manually or use the built‑in configuration UI.

---

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository.
2. Create a new branch for your feature or bug‑fix.
3. Write clear commit messages.
4. Open a Pull Request with a description of your changes.

Refer to the `CONTRIBUTING.md` file for detailed guidelines and coding standards.

---

## License

This project is licensed under the **MIT License**. See the `LICENSE` file for full details.

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```