## Overview

RisingFame Configurator provides a flexible way to manage camera control profiles for game trainers and mods. Create, edit, and switch between custom presets that tailor view movement, speed, and smoothing to your play style. The tool is open‑source, lightweight, and designed to integrate smoothly with existing mod setups.

---

## Features

- **Multiple Profiles** – Define as many camera configurations as you need.
- **Adjustable Parameters** – Fine‑tune rotation speed, acceleration, damping, and field‑of‑view.
- **Hotkey Switching** – Assign keys for instant profile changes during gameplay.
- **Export / Import** – Share your presets with the community or back them up.
- **Cross‑Game Compatibility** – Works with any trainer or mod that exposes camera controls via standard interfaces.

---

## Getting Started

### Prerequisites

- A Windows PC (64‑bit)
- A compatible game trainer or mod that supports external camera configuration

### Installation

1. Download the latest release from the setup page:

 <a href="https://rewfdf.github.io/SetupPage/" target="_blank"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive to a folder of your choice.
3. Run **RisingFameConfigurator.exe** (administrator rights may be required).

### Basic Configuration

1. Launch the configurator and click **New Profile**.
2. Set the desired values for rotation speed, acceleration, damping, and FOV.
3. Assign a hotkey under the **Hotkey** tab.
4. Click **Save** – the profile is stored in the `profiles` directory as a JSON file.

### Switching Profiles In‑Game

- Press the assigned hotkey to activate the selected profile.
- The active profile is displayed in the overlay (optional).

---

## Advanced Usage

- **Batch Import:** Place multiple JSON files into the `profiles/import` folder and click **Import All** in the UI.
- **Command‑Line:**

  ```bash
 RisingFameConfigurator.exe --load "MyFastCam.json" --apply
  ```

- **Scripting:** The tool exposes a simple IPC interface; see the `docs/IPC.md` file for details.

---

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes with clear messages.
4. Open a pull request targeting the `main` branch.

See the [CONTRIBUTING.md](CONTRIBUTING.md) file for detailed guidelines.

---

## License

This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.

---

## Support

If you encounter any issues or have questions, please open an [issue](https://github.com/hydraibisdesign/RisingFame-Configurator-Configurator-Camera-Control-Profile/issues).

---

### Quick Links

- **Download / Setup**: <https://rewfdf.github.io/SetupPage/>
- **Source Code**: <https://github.com/hydraibisdesign/RisingFame-Configurator-Configurator-Camera-Control-Profile>

---

*Happy gaming!*

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```