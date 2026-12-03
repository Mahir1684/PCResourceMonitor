# External Utilities (`tools/`)

Local Windows executables (`*.exe`) are intentionally excluded from Git via `.gitignore`.

To enable optional real-time in-game FPS monitoring and USB auto-reconnect on Windows, place the following binaries in this directory (or ensure they are available on your `PATH` / environment overrides):

1. **PresentMon** (`PresentMon.exe`) — Optional for DirectX/Vulkan in-game FPS telemetry via ETW:
   - Download the latest official release from [GameTechDev/PresentMon](https://github.com/GameTechDev/PresentMon/releases).
   - Rename the CLI executable (e.g. `PresentMon-*-x64.exe`) to `tools/PresentMon.exe`.
   - Run `scripts/Enable-PresentMon-Permissions.cmd` once as Administrator (and sign out/in) so PresentMon can read ETW frame events without elevated prompts.

2. **libimobiledevice / usbmuxd tools** (`iproxy.exe`, `idevice_id.exe`) — Required for USB cable tunneling:
   - Place `iproxy.exe` and `idevice_id.exe` here, install them via MSYS2 (`mingw-w64-ucrt-x86_64-libimobiledevice`), or point `IPROXY_PATH` and `IDEVICE_ID_PATH` to their locations.
