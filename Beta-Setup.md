Install extension with `code --install-extension path-to.vsix` or in the GUI `Extensions > three dots > install vsix`.

## Make sure you meet following requirements:
### Windows
- Pico-SDK v1.5.0 is installed thought Windows Installer

### macOS & Linux
- Pico-sdk installed (don't have to be in PATH)
- toolchain installed (don't have to be in PATH)
- Add via `pico-sdk-manager add 1.5.0 /path/to/pico-sdk /path/to/toolchain/bin`

### Gerneral
- Visual Studio Code v1.80.0 or later
- cmake executable in PATH
- ninja executable in PATH
- python3 executable in PATH

## Getting started 
- Open VS Code
- Ctrl+Shift+P or Cmd+Shift-P (Mac)
- Type `Raspberry Pi Pico: New Pico Project`
- ... follow instructions in GUI...
- A new VS Code Window will open (currently it is recommended to close both Windows again an open the new folder like normal)
- You'll see a SDK selector in the bottom right bar
- Launch configurations currently require cmake-tools and OpenOCD (couldn't test these but they are from the pico project generator project)