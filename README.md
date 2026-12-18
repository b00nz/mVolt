# mVolt+

mVolt+ is a Windows utility for NVIDIA GPU tuning and monitoring. It supports
core and fabric voltage limits, clock offsets, power limits, V/F and fan curves,
saved profiles and software BIOS override.

RTX 50 series is the primary target. Support for earlier GeForce generations is
experimental; available controls depend on the GPU, VBIOS and driver.

## Download

**[Latest release](https://github.com/b00nz/mVolt/releases/latest)** ·
**[Download EXE](https://github.com/b00nz/mVolt/releases/latest/download/mVolt+.exe)** ·
**[User guide](docs/guide.md)** ·
**[Report an issue](https://github.com/b00nz/mVolt/issues)**

Run the executable; no installer is needed. Tuning requires administrator
privileges. **Check for updates** in **Settings → General** finds a newer
release and installs it in place. An empty `portable.txt` next to it keeps
settings and profiles in a `Data` folder beside it. **Uninstall mVolt+** in
**Settings → General** removes everything mVolt+ set up; then delete the
executable and restart Windows.

This README and the guide cover **mVolt+ v0.51.x**. Check the release page for
the currently downloadable version.

## v0.51.x highlights

- **BIOS override:** Direct and BIOS-file overrides for clock ranges (including **Host** on supported pre-RTX 50 BIOSes), power and current limits, optional **Core power threshold**, NVVDD/MSVDD voltage limits, experimental RTX 50 **NVVDD / MSVDD PWM offsets**, **Black-screen fix**, **Voltage offsets (experimental)**, Speedo, and fan settings. Voltage limits above 1.15 V enable **XOC voltage range** automatically. [Guide](docs/guide.md#bios-override) · [Voltage on 621.01+](docs/guide.md#raising-voltage-and-ocp-on-driver-62101-and-later).
- **Clocks and curves:** Core and fabric V/F editing across wider Core V/F layouts (with Flatten above and warming preview), experimental RTX 20 secondary clock offsets, an automatic **Host clock offset** tile (`--host-offset` CLI flag) when supported, safer secondary clock minimum floors, and improved curve preservation during Apply and Reset.
- **Power and current:** percentage or watt-based **GPU power cap** (including power-only laptop support and a **Platform limit** indicator when Dynamic Boost caps power), board input current, and laptop CPU+GPU budget control.
- **Fan control:** unified mVolt / GPU editor with gradient fills and live-point pills, per-fan software curves (GPU temp, hotspot or both), saved GPU policies, and startup Apply, then exit.
- **Thermal limits:** separate GPU, hotspot and memory limits in °C, with profile support and Reset.
- **Dashboard:** Standard and Minimal layouts with live column drag-resize, clean un-maximize transitions, collapsible detail rows, Semibold typography with stronger enabled/disabled contrast, improved Light/Dark/Midnight readability, wider Minimal inputs, per-card Apply beside Reset, and Enter-to-apply.
- **Profiles:** normal profiles and full snapshots, saved clock locks, redesigned selector with active-profile dot, header Save button, compact details or classic Profile Manager, shortcuts, startup logon delay, and applied profile name in `--status`.
- **Telemetry and RTSS:** expanded temperatures, per-GPC voltage deviation bars, firmware Vrel, ASIC/Speedo/copyable ECID, 12V-2x6 per-pin readings (WireView Pro II, MSI Ai1600TS/Ai1300TS, supported ASUS RTX 50 cards), drag-and-drop RTSS overlay editor with optional PawnIO CPU/RAM stats, and smart RTSS idle pause when minimized or in tray.
- **Everyday use:** global profile, Boost Lock, RTSS overlay and benchmark hotkeys; shunt multiplier; portable mode; native Windows tray menu; and optional `"useOldIcon": true` in `appearance.json` for the classic icon.

[Release notes](https://github.com/b00nz/mVolt/releases) · [Get a BIOS copy](docs/guide.md#bios-copy)

[Preset table](docs/guide.md#first-start-and-tile-presets) ·
[V/F curves](docs/guide.md#vf-curve-editor) ·
[Thermal inputs](docs/guide.md#thermal-inputs) ·
[Profile guide](docs/guide.md#profiles)

## Features

- **Voltage limits:** NVVDD/core and MSVDD/fabric cards with a range slider and
  Min/Max fields, or individual VMIN, REL, ALT/OP and supported OV offsets.
  Both views edit offsets and show the current voltage limits.
- **Clocks:** core, memory, XBAR, SYS, video and supported host (HOSTCLK) offsets;
  per-domain voltage demand; core/fabric clock propagation ratio; GPU clock range
  and Boost lock.
- **V/F editor:** Core and supported XBAR/SYS/Video curves, point and region
  editing, wheel zoom, right-drag pan, keyboard selection, Flatten and Undo/Redo.
  Each curve has its own Enabled switch and optional reference line. Core also
  offers a live operating-point marker and immediate voltage-point or maximum-clock locks.
- **Power and cooling:** percentage or watt-based **GPU power cap** control, board input
  current, Voltage Boost, NVVDD/MSVDD OCP, thermal limit, fixed fan duty and
  software fan curves, also per fan, or supported GPU fan-policy editing.
- **BIOS override:** use Direct or a BIOS file to change clock ranges, voltage
  limits, experimental RTX 50 PWM voltage offsets, power and current limits
  (including optional legacy core power thresholds), Speedo, the black-screen fix,
  fan layout and PWM frequency, and to re-enable dashboard voltage offsets on
  RTX 50 with driver 621.01 and later.
  Saved limits persist in this Windows installation until reverted; neither method flashes the card.
- **Monitoring:** rail and ADC readings, clock graphs, power, P-states,
  temperatures, boost-limit reasons, memory timings, memory pressure, PCIe traffic
  and GPU information.
- **Thermal inputs:** fixed temperatures for the GPU's voltage/frequency
  calculations, plus channel 2 for memory temperature and a hotspot input. Default restores the
  GPU-provided input.
- **Dashboard:** Standard and Minimal / Compact layouts, collapsible sections,
  Quick tuning pins, tile visibility, themes, interface sizing and hover help.
- **Multiple GPUs:** adapter selection with separate profiles and preferences
  for each GPU and VBIOS.

See the [control reference](docs/guide.md#dashboard-control-reference) for what
each setting changes and what can limit its effect.

## Profiles and automation

Profiles save applied settings and enabled/disabled switches. Applying a profile
restores its saved switches.

| Mode | What applying it does |
| --- | --- |
| **Normal** (default) | Applies settings enabled in the profile. Other GPU settings stay unchanged. |
| **Full snapshot** | Restores all settings saved in the profile, including disabled controls. Settings missing from the profile stay unchanged. |

The save form's **Full snapshot** checkbox is off by default. A successful
new-profile save remembers your choice for this GPU. Overwriting a profile
keeps its existing mode. Normal previews omit disabled settings; full snapshots
show all captured values.

Saving or overwriting a profile saves applied settings in both modes. Unapplied
edits stay in the editor. Controls enabled only for an unapplied edit are not
saved as enabled. Switching a control off keeps it disabled in the profile.
Existing profiles keep their saved settings until overwritten.

Select a profile from the header menu or use its global shortcut to apply it
immediately. The selector offers **Details**, **Overwrite** and **Delete** beside
each profile, plus **Save current as…**. Its dot is green while the applied
settings match the profile, amber after changes and grey for Custom; the header
**Save** button stores the changes. Details shows the saved settings, lets you
rename the profile or change its shortcut, and offers **Load for editing**.
Shortcut changes save without overwriting tuning values.

On supported GPUs, applying a watt target also aligns the board-power request
with it. Applying a percentage profile releases a cap owned by mVolt+ first.
Full snapshots retain the exact applied power requests.
See [power controls in profiles](docs/guide.md#power-controls-in-profiles).

Both profile modes save held clock locks: Boost lock or the V/F editor's
voltage point, plus a maximum-clock limit. A profile without a lock leaves the
current lock alone; Reset all releases it. Core, XBAR, SYS and Video curves are
saved separately.
Normal profiles save enabled curves that have already been applied. Disabled
curves are left out. Full snapshots save supported curves even when disabled.
A profile that does not contain a curve leaves it unchanged.

In **Settings → General**, enable **Start with Windows** and choose whether to
**Start minimized to tray**. Choose the startup profile in the menu beside
**Start with Windows**; it applies either way. Beside it, **after … s** sets how
long mVolt+ waits after you sign in, from 10 to 300 seconds; **Set** saves it.
With several GPUs, each applies its own startup profile. Enable **Apply startup
profile, then exit** to close after applying it.
Software fan curves require mVolt+ to stay running.
Supported GPU fan policies can also be saved in profiles and used with Apply, then exit.
Set **Toggle Boost Lock**, **Toggle RTSS overlay** and **Toggle RTSS benchmark** in
**Settings → Hotkeys**. They work while mVolt+ is running, including in the tray.

[Profile guide](docs/guide.md#profiles) · [Startup and tray](docs/guide.md#startup-and-tray)

## Tuning Overview

Overview provides a compact view of your applied tuning settings, including
separate curve summaries, thermal inputs, board input current and enforced/requested power limits,
alongside the profile name and GPU BIOS. Power limits are separate from measured
power consumption.
**Copy summary** copies the current applied settings; **Always on top** keeps
the window visible beside another application.

## Telemetry and RTSS

Telemetry groups readings into Rails, Clocks, Power, P-states, Temperatures,
Boost limits, Memory / PCIe and GPU info, opening on Rails by default. Memory / PCIe
includes read-only memory timings on supported GB202 hardware. A 12V-2x6 tab shows
each connector pin when a WireView Pro II, an MSI Ai1600TS / Ai1300TS power supply
or a supported ASUS RTX 50 card provides the readings.
Clock graphs show values on hover. Hotspot, firmware clock history and detailed
limit reasons appear where supported. GPU info shows ASIC information, a copyable
ECID and each rail's firmware-reported Vrel and offset.

RivaTuner Statistics Server is optional and only needed for its on-screen
overlay. Choose the readings in **Settings → Monitoring**, including the applied
profile, Boost Lock, clocks, limit reasons, temperatures, fan duty/RPM, power versus
limit, GPU load, VRAM usage and frame statistics. Average FPS, 1% low and 0.1% low
use RTSS benchmark recording, which **Toggle RTSS benchmark** starts and stops. The
overlay editor arranges them: drag readings into your own rows, drag a gap to set
that line's spacing or **Shift**+drag it for all lines, and right-click for names,
units, colors, opacity, formats and warnings. The **Layout** menu holds unit
spacing, opacity, presets, your saved layouts and Copy / Paste.

CPU clock, temperature and power, and DDR5 RAM temperature, need the free
[PawnIO](https://pawnio.eu) driver, which you install separately. Other CPU and
RAM readings come from Windows.

For a shunt-modded card, **Settings → Advanced tuning → Shunt multiplier** can
correct supported power and current displays. It does not change tuning values.

[Telemetry reference](docs/guide.md#telemetry)

## Compatibility

- **RTX 50 / Blackwell:** primary target.
- **RTX 40 / Ada, RTX 30 / Ampere, RTX 20 / Turing and GTX 10 / Pascal:**
  experimental support, checked per control and sensor.

Compatibility is checked separately for each control and sensor. Support
includes older NVIDIA driver interfaces; available features vary by GPU and
driver. Voltage boost may be available even when voltage-limit editing is not.
On RTX 50 with driver 621.01 and later, the dashboard voltage limits are
unavailable until Voltage offsets are turned on in the [BIOS override](docs/guide.md#raising-voltage-and-ocp-on-driver-62101-and-later),
which also raises voltage and OCP. Other GPUs keep them.

Readings the driver does not provide remain unavailable. Thermal temperatures
that cannot be verified are labelled unconfirmed.
See [compatibility and multiple GPUs](docs/guide.md#compatibility-and-multiple-gpus).

## Safety and persistence

Slider and curve edits stay pending until **Apply**. **Reset**, **Reset all**,
Boost lock and the V/F lock buttons act immediately.
New installations start with all tiles and V/F curves disabled. A successful
dashboard **Reset all** restores defaults, then disables them again.
Changing a tile or V/F switch alone does not create a pending tuning change.

Applied settings are not reverted when mVolt+ exits. A driver reset or reboot
can clear them. **Software fan curves need mVolt+ running to follow temperature**;
the tray is sufficient. Fully exiting leaves the last fan duty fixed.
Resetting fans to auto returns control to the GPU firmware.

**BIOS overrides** remain active across reboots until
reverted. Saving limits does not apply dashboard tuning targets. Follow the
[BIOS override guide](docs/guide.md#bios-override), and keep the saved recovery data.

GPU tuning can cause instability or hardware damage. A setting accepted by the
driver is not proof of stability; a reported device limit is not a safe-voltage
rating.

## Command line

```powershell
.\mVolt+.exe --help | Out-Host
.\mVolt+.exe --list-gpus | Out-Host
.\mVolt+.exe --status | Out-Host
.\mVolt+.exe --vf-curve xbar | Out-Host
.\mVolt+.exe --read-only
```

Use the command line to inspect GPU status, select an adapter, apply a saved
profile or set tuning values and domain curves directly. Direct CLI tuning
applies immediately. The guide covers all options, units and automation examples.
`--status` includes `active_profile`: the verified profile name, `"Custom"` for
changed settings, or `null` when the applied profile cannot be verified.

[CLI reference and automation](docs/guide.md#command-line-and-automation)

## Screenshots

Screenshots from the v0.50.x series.

### Minimal / Compact

![mVolt+ Minimal dashboard](assets/mvolt-minimal.png)

### Tuning Overview

![Tuning Overview](assets/mvolt-overview.png)

<details>
<summary><strong>Standard dashboard and profiles</strong></summary>

![mVolt+ dashboard](assets/mvolt-dashboard.png)

![Profile selector](assets/mvolt-profile-menu.png)

![Profile details](assets/mvolt-profile-details.png)

</details>

<details>
<summary><strong>Fan controllers</strong></summary>

**mVolt software curve**

![mVolt fan curve editor](assets/mvolt-fan-curve.png)

**GPU fan policy — experimental**

![GPU fan policy editor](assets/mvolt-gpu-fan-curve.png)

</details>

<details>
<summary><strong>V/F editor and BIOS override</strong></summary>

![V/F Curve Editor](assets/mvolt-vf-curve-editor.png)

![BIOS override](assets/mvolt-bios-override.png)

</details>

<details>
<summary><strong>Telemetry, temperatures and GPU info</strong></summary>

![Telemetry](assets/mvolt-telemetry.png)

![Temperature readings](assets/mvolt-temperatures.png)

![GPU info and firmware-reported Vrel](assets/mvolt-gpu-info.png)

</details>

## Requirements

- 64-bit Windows with an NVIDIA display driver.
- Administrator privileges for tuning.
- Working NVML support for GPU clock-range control and NVML telemetry.
- RivaTuner Statistics Server only for the optional overlay.
- PawnIO only for some optional CPU and RAM overlay readings.
- Internet access only for Check for updates (GitHub).

mVolt+ is an independent third-party project, not affiliated with or endorsed
by NVIDIA. NVIDIA, GeForce and RTX are trademarks of NVIDIA Corporation.

## Contact

[b00nzamvolt@gmail.com](mailto:b00nzamvolt@gmail.com)

## Credits

Thanks to [Loong0x00](https://github.com/Loong0x00) for discovering the XBAR clock control.
