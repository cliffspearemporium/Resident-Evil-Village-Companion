# Resident Evil Village Companion

**Author:** cliffspearemporium

**Category:** Gaming Tools – Resident Evil Village

---

## Overview

Resident Evil Village Companion is an open‑source helper application designed for fans of *Resident Evil Village*. It provides quick access to in‑game statistics, helpful guides, and save‑file management, all from a convenient overlay while you play.

---

## Features

- **Live Stats Tracker** – View health, ammo, and key item counts in real time.
- **Interactive Guides** – Step‑by‑step walkthroughs for puzzles, boss fights, and secret locations.
- **Save Management** – Export, import, and back up your save files safely.
- **Overlay Integration** – Small on‑screen panel that can be toggled on/off without leaving the game.
- **Automation Helpers** – Simple scripts to automate repetitive tasks such as inventory sorting.
- **Cross‑Platform** – Works on Windows 10/11 and compatible with popular game launchers.
- **Open Source** – Fully transparent codebase under the MIT License; contributions are welcome.

---

## Installation

1. Download the latest release from the setup page:
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Run the installer and follow the on‑screen prompts.

3. After installation, launch **Resident Evil Village Companion** before starting the game.

---

## Usage

| Action | How to Perform |
|--------|----------------|
| **Open Overlay** | Press <kbd>Ctrl + Shift + O</kbd> while in-game. |
| **Show Stats** | The overlay automatically displays core stats; customize via the Settings panel. |
| **Access Guides** | Click the **Guide** tab in the overlay or open the standalone guide window from the tray icon. |
| **Manage Saves** | Use the **Save Manager** tab to export or import `.sav` files. |
| **Configure Automation** | Open **Settings → Automation** and enable desired scripts. |

All settings are saved to a local configuration file (`config.json`) located in the app’s data folder.

---

## Contributing

We welcome contributions!

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/YourFeature`).
3. Implement your changes and ensure the code follows the existing style.
4. Submit a pull request with a clear description of the changes.

Please see the [CONTRIBUTING.md](CONTRIBUTING.md) file for detailed guidelines.

---

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

## Support

If you encounter any issues or have questions, please open an **Issue** on GitHub. For quick help, you can also join the community Discord (link in the repository Wiki).

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```