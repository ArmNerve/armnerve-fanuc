# ArmNerve for FANUC

Real-time motion for FANUC 6-axis robots from a PC: a local HTTP API (Python SDK included) and a setup screen. Stream
joints or follow a TCP target from your own code, read the controller's state, and add options as you need them -- with
the robot's own limits checked on every cycle.

This repository holds the release packages only (no source). Download the newest one from
[Releases](../../releases/latest).

## Install or update

Windows:

1. Download `armnerve-fanuc-<version>-windows.zip` from Releases and unzip it.
2. Run `START_ARMNERVE_FANUC.bat`. The first run sets up WSL (Ubuntu 24.04 with ROS 2 Jazzy) and installs the release;
   later runs update it and keep your cells and settings.
3. The setup screen opens at `http://127.0.0.1:8765/`.

Linux (Ubuntu 24.04):

1. Download `armnerve-fanuc-<version>-linux.tar.gz` and unpack it.
2. Run `sudo bash install_linux.sh`, then `sudo ./START_ARMNERVE_FANUC.sh` (see `README_LINUX.txt`; a real-time kernel
   is used when present).

`README.txt` in the package has the details: what the PC needs, RoboGuide, the trial, and the Python SDK.

## Base and options

The base (real-time motion streaming) opens with every unlock code. Options, each opened by its own code: controller
link, teleoperation, point moves and programs, visual tracking, cell scan. A 14-day trial on Windows opens the base with
the first three options; Linux runs with unlock codes only.

## Check the download

Each release lists the SHA256 of its files. In PowerShell:

```powershell
Get-FileHash .\armnerve-fanuc-<version>-windows.zip -Algorithm SHA256
```

On Linux: `sha256sum armnerve-fanuc-<version>-linux.tar.gz`.

## Support

support@armnerve.com — attach the support file from the screen ("Save support file") when something goes wrong.

## License

Proprietary software, not open source: see `LICENSE.txt` in the package. Copyright (c) 2026 ArmNerve.
FANUC is a trademark of FANUC Corporation; ArmNerve is not affiliated with or endorsed by FANUC.
