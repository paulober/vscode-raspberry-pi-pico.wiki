Install extension with `code --install-extension path-to.vsix` or in the GUI `Extensions > three dots > install vsix`.

## Make sure you meet following requirements:
### Windows
- be `x86_64`, no `arm64` supported on Windows

### macOS & Linux
- `x64` and `arm64` supported

### Gerneral
- Visual Studio Code v1.82.0 or later
- cmake executable in PATH
- ninja executable in PATH
- python3 (v3.9+) executable in PATH

## Getting started 
- Open VS Code
- Ctrl+Shift+P (Win/Lin) or Cmd+Shift-P (Mac)
- Type `Raspberry Pi Pico: New Pico Project`
- ... follow instructions in GUI...
- (Wait while it is generating the new project in the background)
- A new VS Code Window will open (or the current one will be used if empty)
- You'll see a SDK selector in the bottom right bar (together with the "Compile" button)
- Launch configurations currently require cmake-tools and OpenOCD (couldn't test these but they are from the pico project generator project)