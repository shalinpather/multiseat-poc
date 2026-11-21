<!--
SPDX-License-Identifier: 0BSD
-->

# Single-GPU Linux Multiseat Proof-of-Concept

A single-GPU Linux multiseat proof-of-concept using AGL's [`drm-lease-manager`](https://github.com/AGLExport/drm-lease-manager) and a [patched](https://forum.level1techs.com/t/drm-lease-manager-service/197584) X.Org modesetting driver.
DRM leasing is used to provide direct access to each monitor to its respective seat, achieving true isolation and native graphics acceleration.
The server uses static `evdev` input mappings and a single launch script.
This bypasses `udev` and `systemd`, except for the single replaceable startup service, making it portable to other Linux distributions with alternative init systems.

- [Reference setup photo](https://github.com/user-attachments/assets/d8b43931-7927-4293-a216-e6b0125902e5)

- [LinkedIn demo video](https://www.linkedin.com/posts/shalin-pather-4116502a5_nelsonmandela-linux-opensource-ugcPost-7409843537153871876-0H4V)

- [YouTube demo video](https://youtu.be/wQKtQv9OMv4?si=Vgjsybwzh1__o54M) (same as LinkedIn)

## Table of Contents

- [Overview](#overview)
- [Prerequisites and Baseline Hardware](#prerequisites-and-baseline-hardware)
  - [Target Baseline](#target-baseline)
- [Hardware](#hardware)
  - [Specifications](#specifications)
  - [UEFI Settings](#uefi-settings)
- [Hardware Discovery](#hardware-discovery)
  - [DRM Connectors](#drm-connectors)
  - [Keyboards and Mice](#keyboards-and-mice)
- [Installation and Usage](#installation-and-usage)
  - [Safety Warning](#safety-warning)
  - [Dependencies](#dependencies)
  - [Setup](#setup)
- [Limitations](#limitations)
- [Licence](#licence)
  - [Third-Party Attribution](#third-party-attribution)
- [Contributions](#contributions)

## Overview

This project aims to produce a proof-of-concept for a contemporary graphical [multiseat](https://en.wikipedia.org/wiki/Multiseat_configuration) system using [Debian GNU/Linux Trixie (13)](https://www.debian.org/).
This enables a single GNU/Linux system to serve multiple physical users simultaneously, each with a dedicated monitor, keyboard and mouse, as opposed to the traditional model of one computer per user.
It is the modern graphical equivalent to historic text-based [time-sharing systems](https://en.wikipedia.org/wiki/Time-sharing).

The ability to scale a single computer to multiple users enables frugal innovation.
Linux provides the technology required for this setup.
By design, it enables a secure, efficient, and robust multi-user system.
Moreover, it allows older computers rendered unusable by [planned obsolescence](https://endof10.org) to continue serving users.
In constrained and under-resourced environments, such as schools and public libraries across the [Global South](https://en.wikipedia.org/wiki/Global_North_and_Global_South), this improves the efficiency, feasibility, and accessibility of mass computing.

The project was motivated by such applications and the lack of relevant, recent documentation required to produce a functional multiseat system.
Using modern Linux primitives, such as [DRM/KMS](https://docs.kernel.org/gpu/drm-kms.html), a robust setup can be achieved for production environments.
These were unavailable in previous multiseat deployments, such as the Brazilian [C3SL](https://multiterminal.c3sl.ufpr.br/) architecture.

This proof-of-concept is not suitable for production deployments.
For instance, peripheral identifiers and video connectors must be hardcoded.
Hotplugging may cause malfunction.
Next, no robust lifecycle management and recovery mechanisms have been implemented.
Finally, intimate technical knowledge is required simply to bring up and maintain this setup, and to recover from errors.
The human reality of computing, especially in a public setting, necessitates handling them seamlessly.
Thus, future work involves the development of a more robust, highly available, and automated setup.

Nevertheless, this proof-of-concept provides a platform for hackers to explore.
It is fully functional within the aforementioned constraints.
While future work aims to focus on the internal mechanism that supports multiple seats, the user-facing interface (i.e., the graphical desktop environment) remains unchanged.
Thus, the multiseat setup may be explored and used feasibly today in a limited or testing capacity for daily work.
Moreover, necessary improvements may be explored and implemented, such as per-seat audio.

Overall, this project aims to benefit the open-source community with new relevant information on multiseat computing.
It aims to deliver a functional *contemporary* multiseat setup.
Being a crude proof-of-concept, it is not open to direct contributions or pull requests.
However, it aims to start a broader movement and revive interest in multiseat computing as an efficient solution to issues facing society.
Moreover, it does not pretend to have invented a generic setup wizard for any machine.
The code in this repository simply automates the creation of the functional multiseat environment for the test setup used in this project's development.
Interested users may fork and modify this repository for further exploration.

## Prerequisites and Baseline Hardware
### Target Baseline
- Clean [Debian GNU/Linux Trixie (13)](https://debian.org) installation
- Internet access or pre-staged APT, source, and Git repos
- No pre-existing desktop environment or display manager (disabled if present)

## Hardware
### Specifications
- [Lenovo ThinkCentre M73 Tiny](https://support.lenovo.com/uu/en/solutions/pd029621-detailed-specifications-for-thinkcentre-m73-tiny-form-factor) ([Intel Core i3-4130T](https://www.intel.com/content/www/us/en/products/sku/77481/intel-core-i34130t-processor-3m-cache-2-90-ghz/specifications.html), 4 GiB DDR3 RAM, 120 GB SATA SSD)
- Two (2) displays (`HDMI-A-1` via DP adapter, `VGA-1`)
- Two (2) USB mouse-keyboard pairs

### UEFI Settings
- Serial port (`COM1/ttyS0`) enabled for out-of-band management and recovery with IRQ 4, address `3F8h`.
- UEFI boot with Secure Boot disabled
- Default settings otherwise

## Hardware Discovery
### DRM Connectors
To list all video connectors for seats, issue the following command inside the shell:

```sh
for c in /sys/class/drm/card*-*/status
do
	printf "%s %s\n" "$(dirname "$c")" "$(cat "$c")"
done
```

Strip the `card*` prefix when using in configuration files.
For instance, `card1-HDMI-A-1` becomes `HDMI-A-1`.

To know which monitor belongs to each seat, each monitor can be plugged in, one at a time, and this command can be rerun to note the change in connector status.

### Keyboards and Mice
To find the file paths to keyboards and mice, list the contents of the directory `/dev/input/by-id` for human-readable names when using distinct peripherals per seat.
Alternatively, list the contents of `/dev/input/by-path` if using identical keyboards and mice across seats to ensure the correct assignment using unique names.

To know which keyboard and mouse belong to each seat, the command `dmesg | tail` can be issued after connecting each seat's peripherals, one at a time.
Alternatively, the above directories can be listed after each connection to identify new `evdev` paths.
If using the main text-mode console on a minimal clean installation of Debian, these messages will be printed by default.

## Installation and Usage
**Note**: this repository's code assumes the exact setup used on the test hardware (see [Hardware](#hardware)).
It is not a generalised setup wizard made to work on any machine.
Manual changes to the installation script will be required for a successful setup.
The installation script has been written to facilitate this.

### Safety Warning
The installation script is **not** idempotent.
It clobbers the `src` subdirectory (if it exists) within the current directory as well as the system's modesetting and Glamor driver modules for X.Org (backed up on replacement).
Moreover, any existing display managers are disabled.
A **clean, expendable machine** is assumed for this setup.

### Dependencies
All dependencies are listed in the package installation section of `install.sh`.

### Setup
1. Read through the script `install.sh` to identify any changes to be made.
2. Edit the script as required (relevant lines are marked with `ADJUST:`).
3. Run the script `./install.sh` **as root**.
4. Reboot the system or issue the command `systemctl start multiseat`.
The service is automatically enabled by the script.

## Limitations
- The system only works with a patched X.Org server (i.e., Wayland, `kmscon`, and other DRM/KMS applications are not supported).
- Hardware graphics acceleration is not supported on GPUs with separate render and scanout drivers (e.g., the Raspberry Pi 4's `vc4`/`v3d` drivers).
A single render/scanout driver (e.g., `i915`) is assumed.
Software rendering may be used as a workaround.
- Only one monitor/connector is supported per seat (the patch binds a single `kmsdev` instance per X server).
- A single-GPU machine is assumed (the code may be modified to support multiple GPUs).
- No login greeter or display manager is started per seat; autologin is used with hardcoded users and standard Unix DAC for security.
- VT switching is disabled, limiting the system to graphical use only. **An out-of-band UART or SSH management console is strongly recommended during experimentation.**
- Peripheral hotplugging is not supported. **Unplugging and replugging the keyboard or mouse will result in a soft-locked user session.**
- Audio is not supported.
- No clean lifecycle management (e.g., teardown and restarting) or namespace isolation (e.g., per-seat peripheral visibility and tmpfs mounts, etc.) is implemented.

Despite the aforementioned limitations, the system is functional for daily use and provides a suitable platform to build on.

## Licence

&copy; 2026 Shalin Pather [shalin.pather01@gmail.com]

Unless otherwise noted, all code and documentation in this repository are licensed under the BSD Zero Clause License (`0BSD`).
See [LICENSE.md](LICENSE.md) in the project root, or https://opensource.org/licenses/0BSD for full license information.

The [SPDX](https://spdx.dev) license identifier for this project is `0BSD`.

### Third-Party Attribution

- **`xserver_multiseat.patch`**: Authored by **Pixo** and originally shared on the [Level1Techs Forum](https://forum.level1techs.com/t/drm-lease-manager-service/197584) (2024/12/19 20:03:00) as a patch against upstream `xorg-server`
(MIT/X11 license).
  The patch was modified around the `if (fd < 0)` block to add missing braces, ensuring conditional fallback to a DRM render node only if opening the primary node fails.

## Contributions
This project is presented as a crude proof-of-concept.
Limitations have been acknowledged and are thus not considered bugs.
Consequently, this repository is considered final and not open to contributions.
Instead, users are encouraged to fork it to explore future directions for multiseat computing.
