# Releases
**Pre-Compiled UF2 Binaries** are available via the [Releases](https://github.com/CyberSamurai0/P2P-Transmitter/releases) page.

# Manual Compilation
## Downloading
For development purposes, we recommend using [GitHub Desktop](https://desktop.github.com/download/).

For a quick deployment, you can use the following command:
```bash
git clone https://github.com/CyberSamurai0/P2P-Transmitter
```

## Building
The easiest approach to compilation is using the [Official Pi Pico VS Code Extension](https://marketplace.visualstudio.com/items?itemName=raspberry-pi.raspberry-pi-pico). Make sure you select `Pico` as the Kit.

Once the project is initialized, build the project using CMake.

## Flashing the Pi Pico
The Pi Pico has a `BOOTSEL` button that allows you to toggle between booting the Pi normally (run the installed code) and booting into write mode. The Pico must be booted into write mode before it can be flashed. To do this, hold the `BOOTSEL` button down, then connect the device to power via USB.

When correctly booted into write mode, the Pi can be flashed by pressing **Run** within VS Code. This utilizes [PicoTool](https://github.com/raspberrypi/picotool) internally to streamline the flashing process.

## Debug
The project is configured to enable Serial I/O over the USB connection. On Windows, a driver is necessary in order to receive Serial over USB. This driver can be obtained via [Zadig](https://zadig.akeo.ie/).

A [VS Code plugin](https://marketplace.visualstudio.com/items?itemName=ms-vscode.vscode-serial-monitor) is available for Serial Monitoring. Alternatively, you can use [PuTTY](https://www.putty.org/) to monitor the connection.