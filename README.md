# ArmNerve for FANUC

Real-time motion for FANUC 6-axis robots from a PC: a local HTTP API (Python SDK included), the License Manager, the
Safety Console and a GUI example. Follow a TCP target or joint targets from your own code (a physical robot's joint
streaming in a cell with its cell speed setting), jog, make point moves and run programs, and read and write the
controller's I/O and registers.

This repository holds the release packages only (no source). Download the newest one from
[Releases](../../releases/latest). Website: [www.armnerve.com](https://www.armnerve.com) (the product, its pricing and the
license terms).

## Who it is for

Integrators and research institutions (the research and development departments of businesses included) that carry
out, or have an integrator carry out, the risk assessment of the robot cells in which they use it, and the end customers
their integrators hand it over to (`LICENSE.txt` section 2.1). It is not offered or licensed in the European Union, the
European Economic Area, Northern Ireland or the United States (its territories included): do not use it on a robot or
computer there, and do not deliver it, or a robot cell that contains it, into any of them (section 2.2).

## What you need

- A FANUC 6-axis robot whose controller has these software options, or a ROBOGUIDE cell with the same options (the
  cell setup reads them from the controller and refuses one without them; on the teach pendant, FULL MENUS, then MENU,
  STATUS, Version ID, CONFIG lists the controller's options; a missing option is ordered from FANUC):
  - J519 Stream Motion: lets a PC send the robot a new position every few milliseconds.
  - R912 Remote Motion Interface (RMI; "Remote Motion" in the controller's list): lets a PC give the controller
    commands over the network.
  - Or, in place of both, S636 External Control Package: J519 and R912 in one option.
  - And R553 HMI Device (SNPX): lets a PC read and write the controller's I/O and registers.
- A PC: Windows 11 22H2 or later with 8 GB of memory, about 10 GB of free disk and virtualization on in the BIOS (the
  internet for the first installation), or Ubuntu 24.04 (x86_64). `README.txt` in the package has the details.

## Safety notices

None at this time. A notice of a defect that may affect the safety of persons (`LICENSE.txt` 9.3) is put here, with the
releases it concerns and what to do, and is sent by e-mail to the licensees we can reach.

## Before you use a physical robot

This software moves industrial robots. It is not a safety component and provides no safety function: its speed limits,
collision checks and confirmations are operator aids, and people are protected by the cell's certified safety measures.
Read `LICENSE.txt` sections 8 to 14 in the package before you use it on a physical robot, and brief every operator with
the operator safety card at the end of `README.txt` (`README_LINUX.txt` on Linux). Who moves a physical robot decides
its TCP speed limits. The GUI example moves it within 250 mm/s in every kind of motion and calls no TP program. Your
program moves it within the cell speed setting's limits: within 250 mm/s until your integrator makes that setting for
the cell, once, after the cell's own risk assessment (in the Safety Console or through the API; its record names the
company and the person given at the license agreement); then a TCP target and point moves up to the cell's move limit
and the replay of a recorded motion up to the cell's replay limit, each within the robot's own top speed. Raising a
limit is your choice and your responsibility (`LICENSE.txt` 8.10). A jog always stays within 250 mm/s, and so does every
motion of a robot used on the trial. A TP program you call moves at its own speeds; on a physical robot only your
program calls one, in a cell with its cell speed setting. A recording replays above 250 mm/s only after it went to its
end at 250 mm/s or less on this robot in this cell (a record only: checking the path for collisions and hazards is
yours). Speeds above 500 mm/s were not tested by the supplier on a physical robot. The flange center is limited too, by
the rule of the controller's T1 mode: within 250 mm/s in a jog and in every motion of the GUI example, within the
motion's own TCP limit for your program, except in straight-line point moves (L). Point moves' joint motion (J) is
slowed automatically, move by move: its joint speed percent is lowered until the predicted peak speeds of the TCP and
the flange stay within 90 % of the point moves' limit (a CNT corner with a J move is counted as the sum of its two
moves); a move that would need less than 1 % is refused, and a physical robot's ARM fails when the controller's joint
speed limits cannot be read. The limit is that of the selected UTool's TCP; straight-line point moves (L) keep their
mm/s at the TCP of the UTool active on the controller, which this software neither sets nor compares with the selected
one (a longer real tool moves its tip faster). Near the wrist a long tool can move the flange past its limit while a
Cartesian jog or a TCP target starts, reverses or stops. These limits are operator aids (a program on this PC can
pretend to be the GUI example or the screen): if the speed must be held as a safety function, set up the controller's
certified safety function (for example DCS Cartesian Speed Check) at or below the limits you enter. Validate every cell
first: in ROBOGUIDE, or without it on the physical robot within 250 mm/s (the GUI example, or your program before the
cell's limits are raised; a TP program you call moves at its own speeds); then raise the speed step by step, with this
software's speed settings rather than the controller's override, which the motion stream needs at 100 % (LICENSE.txt
8.5).

## Install

Windows:

1. Download `armnerve-fanuc-<version>-windows.zip` from Releases, check its SHA256 (see "Check the download" below),
   unblock it (right-click, Properties, tick "Unblock") and unzip the whole package. `Setup.exe`, `LicenseManager.exe`
   and `SafetyConsole.exe` are not code-signed: when Windows shows "Windows protected your PC", click "More info", then "Run anyway". On a
   Windows 11 PC with Smart App Control on, unsigned programs do not start.
2. Run `Setup.exe` (as yourself, not "Run as administrator"). It shows the license agreement first: select the country of
   your place of business, read the summary and the terms for all countries, type your name and company, tick the five
   boxes; Decline installs nothing. Then it installs with a progress bar: WSL (Ubuntu 24.04 with ROS 2 Jazzy) and the
   release. When WSL itself must be installed, Windows restarts once and Setup goes on after you sign in. At the end it
   starts the service, records the agreement on this PC and opens the License Manager and the Safety Console.
3. The 30-day trial starts by itself, with ROBOGUIDE on this PC (no trial ticket needed); a physical robot needs a trial
   ticket (ask support@armnerve.com), a 30-day evaluation code (see "What a code opens") or an unlock code. Put them in in
   the License Manager. The API is at `http://127.0.0.1:8765/`; until the
   agreement is recorded it answers `423` `terms_required`. The same address serves a GUI example in a browser (an
   example operator screen with its source; a screen you change from it is your program). STOP, E-STOP and the
   confirmations a person answers on this PC are in the Safety Console (`SafetyConsole.exe`).
4. After that, start ArmNerve with `START_ARMNERVE_FANUC.bat` (it opens the License Manager and the Safety Console). It
   never installs: when something must be installed or updated, it opens `Setup.exe`; when its check of this PC fails,
   it shows why and starts nothing.

Linux (Ubuntu 24.04):

1. Download `armnerve-fanuc-<version>-linux.tar.gz` and unpack it.
2. In a terminal, run `sudo bash install_linux.sh`. It asks for the license agreement there before anything is installed
   (the country, the summary language, your name and company, five y/N questions; any No installs nothing), then
   installs and records the agreement.
3. Start the service with `sudo ./START_ARMNERVE_FANUC.sh` (see `README_LINUX.txt`; a real-time kernel is used when
   present), the License Manager with `./START_LICENSE_MANAGER.sh` and the Safety Console with
   `./START_SAFETY_CONSOLE.sh` (both as your desktop user).

Installing a newer release is your choice (run the new package's `Setup.exe`, or its `install_linux.sh`); it keeps your
cells and settings, and it first tells you if a licensed item would not unlock in it (maintenance ended). No update is
promised, except that when we become aware of a defect that may affect the safety of persons, we notify the licensees we
can reach and make a correction or workaround available free of charge (it may be an instruction not to use the affected
function; `LICENSE.txt` 9.3).

`README.txt` (Windows) and `README_LINUX.txt` (Linux) in the package have the details: what the PC needs, the installer,
the License Manager, the Safety Console, the GUI example, the license agreement, the trial and unlock codes, maintenance, the physical-robot speed, what the software
leaves on a controller, the HTTP routes and codes, the tested configurations and the operator safety card. The Python
SDK and its examples are in `sdk/fanuc_stmo`.

## What a code opens

The base: real-time motion streaming, the controller link (the controller's I/O, numeric and position registers,
override, extended status and coordinates), jogging, and point moves and programs. A robot code opens it for that
physical robot, a simulator code for one PC's ROBOGUIDE controllers. No option is sold apart in this release. Joint
streaming moves simulator (ROBOGUIDE) robots only: with a physical robot it is refused. A 30-day trial on Windows opens
the whole base with ROBOGUIDE on this PC, for evaluation only (no production or commercial use on a robot or PC used on
the trial); it starts within one year of the release's feature date. A physical robot on the trial needs a trial ticket,
handed out on request: it opens physical robots for 30 days from its first use, within 250 mm/s. To evaluate your own
robot at full speed before buying, create a request code in the License Manager and send it to support@armnerve.com,
asking for a 30-day evaluation code: it opens what the request names for 30 days from the day you put it in, as an unlock
code does, for evaluation only. A robot or PC that an unlock code opens is used under that code, also
while the trial runs (`LICENSE.txt` 3.2). Linux runs with unlock codes only. A site code
opens the controller link only, on up to three PCs named in it, for any robot (no ARM).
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

Questions are taken by e-mail only: this repository has no issues, discussions or pull requests. Do not post unlock
request codes, unlock codes, robot IDs, PC numbers, robot serial numbers or IP addresses publicly; send them by e-mail.

## License

Proprietary software, not open source: see `LICENSE.txt` in the package (the license agreement; the English text
governs, the Japanese, Korean and Chinese translations are provided for convenience). Copyright (c) 2026 ArmNerve.
ArmNerve is not affiliated with FANUC. FANUC and ROBOGUIDE are trademarks of FANUC CORPORATION.
