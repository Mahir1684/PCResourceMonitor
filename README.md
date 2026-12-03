# PCResourceMonitor

A high-performance, lightweight Windows 11 hardware telemetry server and dedicated native iOS dashboard engineered specifically for legacy devices such as the **iPad mini 1** (iOS 9.3.5 / 32-bit Apple A5).

Turn a vintage iPad into a sleek, dedicated, low-latency PC telemetry display sitting on your desk over a USB cable or trusted local link.

Developed by [Mahir Patel](https://github.com/Mahir1684).

---

## Features

- **Real-Time Hardware Telemetry:**
  - **CPU:** Total & per-core utilization, clock frequency, and thermal sensing (via LibreHardwareMonitor bridge when available).
  - **GPU:** Dedicated NVIDIA NVML metrics (core load, VRAM usage, temperature, clocks, power) paired with Windows DXGI adapter/memory detection for AMD/Intel GPUs.
  - **In-Game FPS:** Optional PresentMon ETW integration (`tools/PresentMon.exe`) measuring live DirectX/Vulkan frames per second and frame times silently (`CREATE_NO_WINDOW`).
  - **Memory:** Physical RAM total, used, available, and usage percentage.
  - **Storage:** Dynamic partition detection supporting NVMe/SATA SSDs, HDDs, hotplugged removable USB drives, and read/write throughput.
  - **Network:** Real-time upload and download rates with active interface tracking.
- **Native iOS 9.3.5 / ARMv7 Dashboard Client:**
  - Pure Objective-C application (`native/`) built for iPad mini 1 (1024x768 landscape) with custom Home Screen icon assets.
  - Zero-allocation per-tick UI rendering path keeping Apple A5 CPU/memory overhead minimal for smooth Notification Center pull-down.
  - Includes a fallback HTML5/CSS3/ES5 web dashboard (`frontend/`) served by Flask for legacy Mobile Safari.
- **Silent USB Plug-and-Play Reconnection:**
  - Automated headless watchdog (`PCResourceMonitor-Watchdog.ps1` + `Start-PCResourceMonitor-Watchdog.vbs`) tracks USB connect/disconnect events.
  - Automatically restores `iproxy` port forwarding (`2222 -> 22`) and the SSH reverse tunnel (`5002 -> 5001`) with zero visible console windows.
- **Secure by Default:**
  - Waitress/Flask server binds strictly to loopback (`127.0.0.1:5001`) — wildcard bindings (`0.0.0.0` / `::`) are rejected by configuration validation.
  - Source IP allowlisting (`127.0.0.1/32`, `::1/128`) ignores spoofable forwarding headers (`X-Forwarded-For`, `X-Real-IP`).

---

## Architecture

```
+-------------------------------------------------------------+
|                     Windows 11 Host PC                      |
|                                                             |
|  [Hardware Sensors]      [Optional PresentMon ETW]          |
|   psutil / NVML / DXGI     tools/PresentMon.exe             |
|           |                     |                           |
|           +----------> + <------+                           |
|                        |                                    |
|           [Python Waitress/Flask Telemetry API]             |
|                 (127.0.0.1:5001 / JSON)                     |
|                        |                                    |
|                 [iproxy / SSH Tunnel]                       |
|           (Port 2222 -> Port 22 / Reverse 5002)             |
+------------------------|------------------------------------+
                         | Apple Lightning / 30-pin USB Cable
+------------------------v------------------------------------+
|               iPad mini 1 (iOS 9.3.5 / ARMv7)               |
|                                                             |
|             [Native PCResourceMonitor.app]                  |
|            - PRMTelemetryClient (127.0.0.1:5002)            |
|            - PRMDashboardViewController (1024x768)          |
|            - Zero-Allocation Glassmorphic UI Engine         |
+-------------------------------------------------------------+
```

---

## Directory Structure

```
PCResourceMonitor/
├── backend/                  # Python telemetry server
│   ├── api/                  # Flask REST endpoints (/api/v1/status, /api/v1/health)
│   ├── monitoring/           # Collectors: CPU, GPU, RAM, Storage, Network, FPS
│   ├── app.py                # Flask application factory
│   ├── config.py             # Configuration defaults & validation
│   └── run.py                # Waitress WSGI server entry point
├── config/                   # Optional local deployment configuration notes
├── dist/                     # Precompiled release binaries
│   └── PCResourceMonitor.ipa # Ready-to-install native iOS 9.3.5 ARMv7 IPA
├── docs/                     # Technical architecture & USB setup guides
│   ├── ARCHITECTURE.md
│   └── USB_CONNECTIVITY.md
├── frontend/                 # Web fallback dashboard (HTML5/CSS3/ES5 JS)
├── native/                   # Native iOS 9 Objective-C client & icons
│   ├── src/                  # Controllers, Views, Models, Services
│   ├── assets/               # Source icon artwork (app_icon.png)
│   ├── Resources/            # Generated iPad/iOS AppIcon bundle assets
│   ├── Info.plist            # App bundle & CFBundleIcons configuration
│   └── Makefile              # Theos build specification
├── scripts/                  # Automation, deployment, and watchdog scripts
│   ├── PCResourceMonitor-Watchdog.ps1     # Headless USB watchdog
│   ├── Start-PCResourceMonitor-Watchdog.vbs # Silent VBScript launcher
│   ├── Register-PCResourceMonitor-Task.ps1  # Task Scheduler registration
│   ├── Start-PCResourceMonitor-Backend.ps1  # Backend runner
│   ├── Start-PCResourceMonitor-Iproxy.ps1   # iproxy bridge runner
│   ├── Start-PCResourceMonitor-Tunnel.ps1   # SSH reverse tunnel runner
│   ├── Stop-PCResourceMonitor.ps1           # Clean shutdown helper
│   ├── Install-App-USB.ps1                  # USB deployment via scp/appinst
│   └── Enable-PresentMon-Permissions.cmd    # ETW group setup helper
├── tests/                    # Automated unit tests (100 tests)
├── tools/                    # Local external binaries (*.exe ignored by git)
├── requirements.txt          # Python dependencies
├── LICENSE                   # MIT License
├── SECURITY.md               # Security model & disclosure policy
├── CONTRIBUTING.md           # Contribution guidelines
└── README.md
```

---

## Getting Started

### 1. Prerequisites

- **Windows PC:**
  - Windows 10 or 11 (64-bit)
  - Python 3.11+ (with `pip`)
  - [iTunes for Windows](https://www.apple.com/itunes/) or Apple Mobile Device Support (for USB multiplexing)
  - USB tools (`iproxy.exe`, `idevice_id.exe` from `libimobiledevice`) placed in `tools/` or on `PATH`
- **iOS Device:**
  - iPad mini 1 (or any iPad / iPhone running iOS 9.0 through 9.3.6)
  - Jailbroken device (recommended for OpenSSH USB reverse tunneling and `appinst`) or a sideloading tool such as [Sideloadly](https://sideloadly.io/) / [AltStore](https://altstore.io/).

---

### 2. Backend Setup

1. Open PowerShell and navigate to the repository root:
   ```powershell
   cd PCResourceMonitor
   ```

2. Create and activate a Python virtual environment:
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

3. Install required Python packages:
   ```powershell
   pip install -r requirements.txt
   ```

4. Verify that the unit test suite passes:
   ```powershell
   pytest tests/
   ```

5. Start the Waitress/Flask backend manually:
   ```powershell
   python -m backend.run
   ```
   The server listens on `http://127.0.0.1:5001`. Check `http://127.0.0.1:5001/api/v1/status` for live telemetry JSON, `http://127.0.0.1:5001/api/v1/health` for health checks, or `http://127.0.0.1:5001/` for the web fallback UI.

### 3. Optional: Enabling In-Game FPS Monitoring (PresentMon)

Local `.exe` binaries are excluded from Git. To enable live in-game FPS telemetry:
1. Download the official PresentMon CLI executable from [GameTechDev/PresentMon Releases](https://github.com/GameTechDev/PresentMon/releases).
2. Save the executable as `tools\PresentMon.exe`.
3. Right-click `scripts\Enable-PresentMon-Permissions.cmd` and choose **Run as administrator** (then sign out and back in) to add your account to `Performance Log Users` for ETW access.

---

### 4. Installing the Native iOS App

A precompiled IPA is included in `dist/PCResourceMonitor.ipa`.

#### Option A: Direct USB Deployment (Jailbroken Device with AppSync & OpenSSH)
If your iPad has OpenSSH and `appinst` installed and `iproxy` is running on port `2222`:
```powershell
.\scripts\Install-App-USB.ps1
```

#### Option B: Sideloadly / AltStore
1. Open [Sideloadly](https://sideloadly.io/) and connect your iPad via USB.
2. Drag `dist/PCResourceMonitor.ipa` into Sideloadly, enter your Apple ID, and click **Start**.
3. On the iPad, trust your developer certificate in **Settings > General > Device Management**.

---

### 5. Automatic Headless USB Watchdog

To automatically launch the backend and restore USB tunneling whenever your iPad is plugged in:

1. Register the silent logon task in Windows Task Scheduler:
   ```powershell
   powershell.exe -ExecutionPolicy Bypass -File .\scripts\Register-PCResourceMonitor-Task.ps1
   ```
2. The watchdog starts silently via `scripts\Start-PCResourceMonitor-Watchdog.vbs` with zero console windows. Whenever the iPad is detected via `idevice_id.exe`:
   - Starts the Python backend (`127.0.0.1:5001`) using `pythonw.exe` if not running.
   - Starts `iproxy.exe` bridging local port `2222` to iPad SSH port `22`.
   - Establishes the SSH reverse tunnel forwarding iPad `127.0.0.1:5002` to PC `127.0.0.1:5001`.
   - Reconnects automatically within seconds after cable unplug/replug.

---

## Configuration & Environment Variables

### Backend (`backend/config.py`)

| Variable | Default | Description |
|---|---|---|
| `PC_MONITOR_HOST` | `127.0.0.1` | Bind IP address (wildcard `0.0.0.0` / `::` prohibited) |
| `PC_MONITOR_PORT` | `5001` | Local HTTP port for the Waitress/Flask server |
| `PC_MONITOR_SAMPLING_INTERVAL` | `1.0` | Background collector polling interval in seconds |
| `PC_MONITOR_ALLOWED_CLIENTS` | `127.0.0.1/32,::1/128` | Comma-separated client IP/CIDR allowlist |

### Scripts (`scripts/`)

| Variable | Default | Description |
|---|---|---|
| `PC_MONITOR_TUNNEL_PORT` | `5002` | Reverse-forwarded port opened on the iOS device |
| `PC_MONITOR_IPROXY_PORT` | `2222` | Local TCP port used by `iproxy.exe` |
| `PC_MONITOR_DEVICE_PORT` | `22` | Target SSH port on the iOS device |
| `IPROXY_PATH` | `tools\iproxy.exe` | Override path to `iproxy.exe` (falls back to `PATH`) |
| `IDEVICE_ID_PATH` | `tools\idevice_id.exe` | Override path to `idevice_id.exe` (falls back to `PATH`) |
| `SSH_PATH` | `C:\Windows\System32\OpenSSH\ssh.exe` | Override path to `ssh.exe` |
| `SSH_KEY_PATH` | `%USERPROFILE%\.ssh\id_rsa` | Path to SSH private key for USB tunnel auth |

---

## Building the iOS Client from Source

The native iOS client is written in Objective-C and built with [Theos](https://theos.dev/).

### Requirements
- macOS, Linux, or Windows Subsystem for Linux (WSL)
- Theos installed (`git clone --recursive https://github.com/theos/theos.git ~/theos`)
- iOS 9.3 SDK in `~/theos/sdks/iPhoneOS9.3.sdk`

### Build Command
```bash
cd native
make clean && make
```
The compiled `.ipa` package is generated inside `native/.theos/obj/debug/PCResourceMonitor.ipa` (or set `THEOS` via environment variable if installed elsewhere).

---

## Security

See [SECURITY.md](SECURITY.md) for the threat model, IP allowlisting rules, hardened HTTP response headers, and vulnerability reporting instructions.

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a Pull Request.

---

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

Copyright (c) 2026 [Mahir Patel](https://github.com/Mahir1684).
