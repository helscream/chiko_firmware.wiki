# ChikoBot Firmware: Basic Structure

This document provides an overview of the structure and organization of the ChikoBot firmware, as found in the [chiko_firmware](https://github.com/helscream/chiko_firmware) repository. The firmware is designed for the ESP32-based ChikoBot robot platform and is built using PlatformIO.

---

## Directory Layout

```
chiko_firmware/
├── src/main_code/        # Main application code for ChikoBot
├── src/examples/         # Example sketches and test programs
├── lib/                  # Custom and third-party libraries (BLE, face, sensors, etc.)
├── include/              # Header files for shared definitions
├── .vscode/              # VS Code workspace settings (optional)
├── platformio.ini        # PlatformIO project configuration
└── README.md             # Project overview and instructions
```

### Key Folders
- **src/main_code/**: Contains the main firmware logic, including robot control, sensor integration, and peripheral management.
- **src/examples/**: Example programs and test sketches. Each example can be built and uploaded independently for testing specific features.
- **lib/**: Libraries for BLE gamepad support, face/eye animation (U8g2), accelerometer (BMA250), and other hardware modules.
- **include/**: Shared header files for use across the project.

---


## Build System

- **PlatformIO**: The project uses PlatformIO for building, uploading, and monitoring firmware on the ESP32 board. The `platformio.ini` file defines environments for the main firmware and each example/test.
- **Environments**: Each example or test has its own environment in `platformio.ini`, allowing selective builds (e.g., `chiko_main`, `Example_XboxController`).

---

## Adding New Features or Examples

1. **Add Code**: Place new code in `src/main_code/` (for main firmware) or create a new folder in `src/examples/` for a test/demo.
2. **Update platformio.ini**: Add a new environment for your example, specifying the source filter and board type.
3. **Build & Upload**: Use PlatformIO tasks in VS Code to build and upload the selected environment.

---

## Development Notes

- **VS Code + PlatformIO**: Recommended for development. Use the PlatformIO sidebar for build, upload, and serial monitor tasks.
- **Board Support**: Default configuration targets ESP32 Dev Boards (e.g., ESP32-DevKitC).
- **Serial Monitor**: Default baud rate is 115200.
- **Multiple Environments**: Use `build_src_filter` in `platformio.ini` to control which files are compiled for each environment.

---

## References
- [ChikoBot Firmware GitHub](https://github.com/helscream/chiko_firmware)
- [PlatformIO Documentation](https://docs.platformio.org/)
- [ESP32 Arduino Core](https://github.com/espressif/arduino-esp32)

---

For more details, see the project [README](https://github.com/helscream/chiko_firmware#readme) and the PlatformIO [Getting Started Guide](https://docs.platformio.org/en/latest/introduction.html).
