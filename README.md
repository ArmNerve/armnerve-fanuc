# ArmNerve for FANUC

Real-time motion for FANUC 6-axis robots from a PC: a local HTTP API (Python SDK included) and the License Manager.
Follow a TCP target from your own code (joint streaming moves simulator robots only), read the controller's state, and
add options as you need them.

This repository holds the release packages only (no source). Download the newest one from
[Releases](../../releases/latest).

## Who it is for

Integrators and research institutions (the research and development departments of businesses included) that carry
out, or have an integrator carry out, the risk assessment of the robot cells in which they use it, and the end customers
their integrators hand it over to (`LICENSE.txt` section 2.1). It is not offered or licensed in the European Union, the
European Economic Area, Northern Ireland or the United States (its territories included): do not use it on a robot or
computer there, and do not deliver it, or a robot cell that contains it, into any of them (section 2.2).

## Before you use a physical robot

This software moves industrial robots. It is not a safety component and provides no safety function: its speed limits,
collision checks and confirmations are operator aids, and people are protected by the cell's certified safety measures.
Read `LICENSE.txt` sections 8 to 14 in the package before you use it on a physical robot, and brief every operator with
the operator safety card at the end of `README.txt` (`README_LINUX.txt` on Linux). The TCP speed of a physical robot
(streaming and straight-line point moves) is 250 mm/s by default, up to 500 mm/s only for the next ARM after a person
confirms it on this PC (within 10 minutes), or, in a cell whose high-speed confirmation a person turned off, for each ARM
that sends high_speed and an operator name. Point moves' joint motion (J) is slowed automatically, move by move: its
joint speed percent is lowered until the predicted peak speed of the TCP stays within 90 % of that limit and the flange's
within 90 % of 500 mm/s (a CNT corner with a J move is counted as the sum of its two moves); a move that would need less
than 1 % is refused, and a physical robot's ARM fails when the controller's joint speed limits cannot be read. The limit
is that of the selected UTool's TCP; straight-line point moves (L) keep their mm/s at the TCP of the UTool active on the
controller, which this software neither sets nor compares with the selected one (a longer real tool moves its tip
faster). Near the wrist a long tool can move the flange faster than 500 mm/s. These limits are operator aids: if the
speed must be held as a safety function, set up the controller's certified safety function (for example DCS Cartesian Speed Check). Try
every cell in ROBOGUIDE first.

## Install

Windows:

1. Download `armnerve-fanuc-<version>-windows.zip` from Releases, check its SHA256 (see "Check the download" below),
   unblock it (right-click, Properties, tick "Unblock") and unzip the whole package. `Setup.exe` and `LicenseManager.exe`
   are not code-signed: when Windows shows "Windows protected your PC", click "More info", then "Run anyway". On a
   Windows 11 PC with Smart App Control on, unsigned programs do not start.
2. Run `Setup.exe` (as yourself, not "Run as administrator"). It shows the license agreement first: select the country of
   your place of business, read the summary and the terms for all countries, type your name and company, tick the five
   boxes; Decline installs nothing. Then it installs with a progress bar: WSL (Ubuntu 24.04 with ROS 2 Jazzy) and the
   release. When WSL itself must be installed, Windows restarts once and Setup goes on after you sign in. At the end it
   starts the service, records the agreement on this PC and opens the License Manager.
3. Put in your trial ticket or unlock codes in the License Manager. The API is at `http://127.0.0.1:8765/` (no web
   screen); until the agreement is recorded it answers `423` `terms_required`.
4. After that, start ArmNerve with `START_ARMNERVE_FANUC.bat`. It never installs: when something must be installed or
   updated, it opens `Setup.exe`; when its check of this PC fails, it shows why and starts nothing.

Linux (Ubuntu 24.04):

1. Download `armnerve-fanuc-<version>-linux.tar.gz` and unpack it.
2. In a terminal, run `sudo bash install_linux.sh`. It asks for the license agreement there before anything is installed
   (the country, the summary language, your name and company, five y/N questions; any No installs nothing), then
   installs and records the agreement.
3. Start the service with `sudo ./START_ARMNERVE_FANUC.sh` (see `README_LINUX.txt`; a real-time kernel is used when
   present), and the License Manager with `./START_LICENSE_MANAGER.sh`.

Installing a newer release is your choice (run the new package's `Setup.exe`, or its `install_linux.sh`); it keeps your
cells and settings, and it first tells you if a licensed item would not unlock in it (maintenance ended). No update is
promised, except that when we become aware of a defect that may affect the safety of persons, we notify the licensees we
can reach and make a correction or workaround available free of charge (it may be an instruction not to use the affected
function; `LICENSE.txt` 9.3).

`README.txt` (Windows) and `README_LINUX.txt` (Linux) in the package have the details: what the PC needs, the installer,
the License Manager, the license agreement, the trial and unlock codes, maintenance, the physical-robot speed, what the software
leaves on a controller, the HTTP routes and codes, the tested configurations and the operator safety card. The Python
SDK and its examples are in `sdk/fanuc_stmo`.

## Base and options

The base (real-time motion streaming) opens with every unlock code. Options, each opened by its own code: controller
link, teleoperation, point moves and programs, visual tracking, cell scan. Joint streaming, visual tracking and the cell
scan apps move simulator (ROBOGUIDE) robots only: with a physical robot they are refused. A 14-day trial on Windows opens
the base with the first three options, for evaluation only (no production or commercial use); Linux runs with unlock
codes only.
Each item includes the releases whose feature date falls within two years after its code was issued.

## Check the download

Each release lists the SHA256 of its files. In PowerShell:

```powershell
Get-FileHash .\armnerve-fanuc-<version>-windows.zip -Algorithm SHA256
```

On Linux: `sha256sum armnerve-fanuc-<version>-linux.tar.gz`.

## Support

support@armnerve.com, answered by e-mail when possible (no support level or response time). When something goes wrong,
attach the support file that `POST /api/support/save` writes under `local/support`. Report there a defect that may
affect the safety of persons, and tell us when the e-mail address we have for you changes: the notice of `LICENSE.txt`
section 9.3 goes to the licensees we can reach.

## License

Proprietary software, not open source: see `LICENSE.txt` in the package (the license agreement; the English text
governs, the Japanese, Korean and Chinese translations are provided for convenience). Copyright (c) 2026 ArmNerve.
FANUC is a trademark of FANUC Corporation; ArmNerve is not affiliated with or endorsed by FANUC.
