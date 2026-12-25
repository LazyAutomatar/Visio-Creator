<img src="assets/logo.png" alt="Visio Creator" width="80">

# Visio Creator

[![Version](https://img.shields.io/badge/version-1.1.0-0078D4.svg)](CHANGELOG.md)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-555555.svg)](#download)
[![License](https://img.shields.io/badge/license-Freeware%20EULA-brightgreen.svg)](EULA.txt)
[![Developer](https://img.shields.io/badge/developer-Yash%20Nalawde-orange.svg)](#author)

---

Turn saved Cisco and FortiGate CLI backups, or a read-only SSH walk of your CDP/LLDP neighbors, into a clean, editable network diagram. Visio Creator reconciles neighbor records with an optional inventory workbook, lays the campus out in tiers with right-angle links, and exports native Microsoft Visio (`.vsdx`), diagrams.net (`.drawio`), and high-resolution `.png` files. Microsoft Visio does not need to be installed to create a `.vsdx`.

[Download](#download) · [Try the 250-device campus](#example) · [Quickstart](#quickstart) · [What to capture](#what-to-capture) · [Canvas](#features) · [Deliverables](#deliverables) · [Updates](#updates) · [Get help](#support) · [Changelog](CHANGELOG.md)

<a id="screenshots"></a>

![Visio Creator canvas showing the 250-device synthetic campus in the dark theme with the topology inspector](assets/screenshots/canvas-dark.png)

*The 250-device synthetic campus at 30% zoom in the dark theme. Distribution switches feed access stacks, which feed their access points. The inspector counts switches, access points, phones, fiber links, and port-channel bundles.*

<a id="changelog"></a>

> [!NOTE]
> **What's New in v1.1.0** (25 December 2026)
> - **Nothing disappears silently:** every input file is reported, skipped ones say why, and you can drag and drop files onto **Inputs**.
> - **Better reading of backups:** fixes for devices that were merged, dropped or placed on the wrong site.
> - **Clearer live discovery:** each failed or partly read device says why, and you can retry only the failed ones.
> - **Clearer exports:** see what was written and what was left out, then open the file or its folder.
> - **Linux installer:** install, update and uninstall without root access.
> - [Read the complete changelog](CHANGELOG.md)

---

<a id="download"></a>

## Download and install

Each package includes everything the app needs to run. No separate .NET runtime and no Microsoft Visio installation is required.

| Platform | Package | How to start |
| :--- | :--- | :--- |
| **Windows** x64 | [Setup wizard](https://github.com/LazyAutomatar/Visio-Creator/releases/latest/download/VisioCreator_Setup.exe) | Run the installer, then open **Visio Creator** from Start. No administrator rights are needed. |
| **Windows** x64, portable | [Portable ZIP](https://github.com/LazyAutomatar/Visio-Creator/releases/latest/download/VisioCreator-win-x64.zip) | Extract the archive and run `VisioCreator.exe`. |
| **Linux** | [x64](https://github.com/LazyAutomatar/Visio-Creator/releases/latest/download/VisioCreator-linux-x64.tar.gz) · [ARM64](https://github.com/LazyAutomatar/Visio-Creator/releases/latest/download/VisioCreator-linux-arm64.tar.gz) | Extract the archive and run `./install.sh` ([steps below](#install-on-linux)). |

[All release packages](https://github.com/LazyAutomatar/Visio-Creator/releases). This release has no macOS download.

### Install on Linux

1. Download `VisioCreator-linux-x64.tar.gz` (or `VisioCreator-linux-arm64.tar.gz`) from the [releases page](https://github.com/LazyAutomatar/Visio-Creator/releases).
2. Extract the archive and run the installer (no `sudo` required):
   ```bash
   tar -xzf VisioCreator-linux-x64.tar.gz
   cd linux-x64
   ./install.sh
   ```
3. Start the app by running `visiocreator` (or `~/.local/bin/visiocreator` if `~/.local/bin` is not in your `PATH`), or launch **Visio Creator** from your applications menu.
4. To update, extract the newer archive and run `./install.sh` again; your saved data and settings remain untouched. For ARM64, use the `linux-arm64` names in step 2.
5. To uninstall without removing your saved data, run `~/.local/share/visio-creator/uninstall.sh` (or `./uninstall.sh` from the extracted folder).

<details>
<summary><b>System requirements</b></summary>

| Item | Requirement |
| :--- | :--- |
| Operating system | Windows 10 or 11 (x64), or a Linux x64 / ARM64 desktop session |
| Display | 1280 × 720 or larger; 100%–175% display scaling is detected automatically |
| Live discovery | SSH (TCP 22) reachability to the seed switch and a read-only CLI account |
| Opening the results | Microsoft Visio for `.vsdx`, diagrams.net (desktop or web) for `.drawio`; any image viewer for `.png` |

</details>

<details>
<summary><b>Check the download</b></summary>

Each release publishes [`update_manifest.json`](https://github.com/LazyAutomatar/Visio-Creator/releases/latest/download/update_manifest.json) with the Windows installer's SHA-256 checksum and size. To check a download in PowerShell:

```powershell
Get-FileHash .\VisioCreator_Setup.exe -Algorithm SHA256
```

Compare the hash with the `sha256` field in the manifest. If it does not match, stop and do not run the file. Windows may show an unknown publisher warning for this installer.

</details>

### Dark, Light, or System theme

Pick a theme under **Settings → Appearance** or with the title-bar pill. **System** follows your operating system setting.

| | Dark | Light |
| :--- | :---: | :---: |
| **Inputs & Setup** | ![Inputs and Setup in the dark theme](assets/screenshots/inputs-dark.png) | ![Inputs and Setup in the light theme](assets/screenshots/inputs-light.png) |
| **Topology canvas** | ![Topology canvas in the dark theme](assets/screenshots/canvas-dark.png) | ![Topology canvas in the light theme](assets/screenshots/canvas-light.png) |
| **Settings** | ![Settings in the dark theme](assets/screenshots/settings-dark.png) | ![Settings in the light theme](assets/screenshots/settings-light.png) |
| **About & System** | ![About and System in the dark theme](assets/screenshots/about-dark.png) | ![About and System in the light theme](assets/screenshots/about-light.png) |

---

<a id="quickstart"></a>

## Quickstart

```text
  ┌─────────────────────────┐      ┌─────────────────────────┐      ┌─────────────────────────┐
  │  1. Load evidence       │ ───► │  2. Build and refine    │ ───► │  3. Export              │
  │  Backups, SSH, workbook │      │  Tiered canvas          │      │  VSDX, Draw.io, PNG     │
  └─────────────────────────┘      └─────────────────────────┘      └─────────────────────────┘
```

1. **Load evidence.** In **Inputs & Setup**, select device backups (`.log`, `.txt`, `.cfg`, `.conf`, a folder, or a `.zip`), start **CDP Live Discovery** over read-only SSH, or add an optional inventory workbook (`.xlsx`). You can also import an existing `.drawio`, `.vsdx`, or `.vcproj`, or drag files and folders onto the page. Files that are skipped or unreadable are listed with the reason.
2. **Build the diagram.** Click **Generate Diagram**. Neighbor records, both ends of each link, port-channel bundles, and device roles are matched into a tiered diagram.
3. **Refine.** Drag devices with snap guides, marquee-select to align or bulk-edit roles and locations, add a missing link with <kbd>Ctrl</kbd> + <kbd>L</kbd>, and check where each device came from in the Inspector.
4. **Export.** Click **Export** for an editable `.vsdx` or `.drawio`, a high-resolution `.png`, or a `.vcproj` project you can reopen later.

<details>
<summary><b>Live SSH discovery</b></summary>

![CDP Live Discovery dialog with seed switch, credentials, traversal options, and discovered device counters](assets/screenshots/live-cdp-discovery.png)

*Enter one or more seed switches and a read-only account. Discovery follows CDP neighbors hop by hop, adds LLDP neighbors on the same ports, and only contacts devices that report switch or router capabilities. Use the subnet filter (`10.10.0.0/16` or a prefix such as `10.10.`) to stay inside your management range; without one, your credentials are tried on every advertised neighbor. Devices that fail show the reason and can be retried on their own.*

</details>

---

<a id="example"></a>

## Try the 250-device campus

Select **Inputs & Setup → Open 250-device example**, or download the files and import them yourself:

[Example project (.vcproj)](assets/examples/campus-250.vcproj) · [Synthetic switch backups (.zip)](assets/examples/campus-250-backups.zip)

| Device or link | Count |
| :--- | ---: |
| Core switch | 1 |
| Distribution switches | 10 |
| Access switches | 40 |
| Wireless access points | 140 |
| IP phones | 59 |
| **Total devices** | **250** |
| Logical connections | 289 |
| Port-channel bundles | 10 |
| **Physical wires** | **299** |

Things to try:

1. **Find a switch.** Click **Fit** to frame the campus, then search for `CAMPUS-ACC-01-01-SW` in **Devices** to center it.
2. **Trace a device.** Select `AP-01-01` and expand **Why is this device here?** in the Inspector to see the capture and neighbor record that placed it.
3. **Filter layers.** Turn off the access point and IP phone layers to see the 51-switch backbone. Exports include only the visible layers.

![A small synthetic site at 90% zoom in the light theme with port badges, a port-channel oval, and a building container](assets/screenshots/canvas-detail-light.png)

*At readable zoom each link shows the interface at both ends. The purple oval marks a two-link port-channel between the core and distribution switches.*

---

<a id="what-to-capture"></a>

## What to capture

Visio Creator never changes a device. It reads CLI output that you have already saved, or runs read-only `show` commands during live discovery. Neighbors that appear only in another device's CDP or LLDP output are still placed on the diagram.

| Platform or source | Required | Helpful extras | What it adds |
| :--- | :--- | :--- | :--- |
| **Cisco Catalyst / IOS-XE** | `show cdp neighbors detail` or `show lldp neighbors detail`, and `show running-config` | `show ip interface brief`, `show inventory`, `show etherchannel summary` | Hostnames, interfaces, fiber or copper hints, port-channel bundles, models, serial numbers |
| **Cisco Nexus / NX-OS** | `show cdp neighbor detail`, `show running-config` | `show interface brief`, `show inventory` | Inter-switch links, high-speed uplinks, peer-link bundles |
| **FortiGate firewalls** | Configuration backup, LLDP neighbor output | Alias and hostname headers | Firewall tier placement, management IP, switch uplink ports |
| **CDP Live Discovery (SSH)** | `show cdp neighbors detail`, with `show cdp entry *` and `show lldp neighbors detail` as fallbacks | `show version`, `show running-config` | Multi-hop discovery with optional local backups of each switch |
| **Inventory workbook (.xlsx)** | A sheet with hostname and management IP columns | Model, serial, site, location, and role columns | Hardware details, mismatch warnings, and site containers |

> [!IMPORTANT]
> Keep the CLI prompt and command line (`SWITCH-01# show cdp neighbors detail`) in each saved capture, including any error output. Visio Creator uses them to find where each command's output starts.

---

<a id="features"></a>

## Canvas and routing

Routers, firewalls, and core switches sit in the top tier. Distribution and access switches are grouped by site or location, and access points and IP phones sit below the switch they connect to. Links run at right angles through clear lanes between tiers, so nothing crosses a device.

| Area | What you can do |
| :--- | :--- |
| **Canvas** | Pan and zoom around the cursor, marquee-select, align and distribute, snap to guides, and watch links reroute as you drag. |
| **Device inspector** | Edit hostname, management IP, model, role, and location. See which capture reported the device and jump to conflicting neighbor records. |
| **Link inspector** | Set local and remote interfaces (available ports or all ports), media (Auto, Copper, Fiber), speed, port-channel membership, and notes. |
| **Settings** | Theme, display scaling, layout density (`Default`, `Dense`, `Spaced`), custom `.vssx` masters, PNG icons per role, and label fields or templates. |

<details>
<summary><b>Keyboard shortcuts</b></summary>

| Shortcut | Action |
| :--- | :--- |
| <kbd>F11</kbd> | Enter or leave full-screen canvas |
| <kbd>Esc</kbd> | Leave full screen, or clear the selection |
| <kbd>Ctrl</kbd> + <kbd>+</kbd> / <kbd>-</kbd> / <kbd>0</kbd> | Zoom the canvas on the canvas page, or scale the interface on other pages |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>+</kbd> / <kbd>-</kbd> / <kbd>0</kbd> | Scale the interface on any page |
| <kbd>Ctrl</kbd> + <kbd>A</kbd> | Select every visible device |
| <kbd>Ctrl</kbd> + <kbd>E</kbd> | Edit the selected device or link |
| <kbd>Ctrl</kbd> + <kbd>L</kbd> | Add a link between two devices |
| <kbd>Ctrl</kbd> + <kbd>S</kbd> | Save a project copy |
| <kbd>Ctrl</kbd> + <kbd>O</kbd> | Open a project or diagram |
| <kbd>Ctrl</kbd> + <kbd>Z</kbd> / <kbd>Ctrl</kbd> + <kbd>Y</kbd> | Undo or redo moves, additions, deletions, and link edits |
| <kbd>Delete</kbd> | Remove the selected devices or link |
| <kbd>Space</kbd> + drag | Pan the canvas |
| <kbd>Ctrl</kbd> or <kbd>Shift</kbd> + click | Add or remove a device from the selection |
| <kbd>Alt</kbd> + drag | Move a device without snapping |

</details>

<details>
<summary><b>Multi-selection inspector</b></summary>

![Two access switches selected with bulk role, location, and align and distribute controls in the inspector](assets/screenshots/multi-selection-inspector.png)

*With several devices selected, set a role or location for all of them at once, or align and distribute them.*

</details>

<details>
<summary><b>Add a device and connect it</b></summary>

![Add device dialog with backup import, device details, and connection fields](assets/screenshots/device-link-dialogs.png)

*Add a device by hand or from backups, then connect it to an existing device. Port lists show only free interfaces unless you choose All Ports.*

</details>

---

<a id="deliverables"></a>
<a id="export"></a>

## Deliverables

| Deliverable | Format | Contents |
| :--- | :---: | :--- |
| **Microsoft Visio drawing** | `.vsdx` | Glued dynamic connectors that keep their right-angle bends when shapes move, location containers, custom `.vssx` masters or embedded PNG icons, and the label fields you choose. |
| **diagrams.net drawing** | `.drawio` | The same layout with port labels attached to each link end, optional embedded PNG icons, collapsible site containers, and link colors that match the canvas. |
| **Image** | `.png` | A high-resolution snapshot of the visible layers. |
| **Project** | `.vcproj` | Devices, links, your manual positions, stencil choices, and history, ready to reopen or merge with new backups. |

<details>
<summary><b>Labels and stencils</b></summary>

![Settings page with appearance, display scaling, label fields, and stencil options](assets/screenshots/stencils-labels-settings.png)

*Choose which device fields appear on canvas cards, Visio shapes, and Draw.io cells, place stencil labels inside or below the shape, or map each role to a Visio master or PNG icon.*

</details>

---

<a id="updates"></a>

## Review changes before upgrading

Open **About & System → Release Changelog & History** to read the installed release notes offline. When the title-bar **Update** pill appears, or after you choose **Check for Updates**, the About page shows the new version and its notes. On Windows, **Download & Install Update** asks you to confirm, downloads the installer, checks it against the published SHA-256 checksum, then installs silently and reopens Visio Creator. On Linux, choose **Browse Releases**, download the matching package and run its `./install.sh` again.

<a id="support"></a>

## Get help

Open an issue on the [public issue tracker](https://github.com/LazyAutomatar/Visio-Creator/issues), or choose **About & System → Report Issue / Request Feature**. Include the build identity shown on the About page, your operating system, what you did, and a sanitized backup or `.vcproj` that reproduces the problem. **About & System → Open Application Logs Folder** opens the local log files. Remove hostnames, addresses, and other internal details before you post anything.

<a id="author"></a>
<a id="license"></a>

## Author and license

Designed and built by **Yash Nalawde**, independent developer. Visio Creator is closed-source freeware for personal and commercial use under its [End-User License Agreement](EULA.txt) and [license terms](LICENSE.md). You may redistribute the unmodified official packages with the EULA and attribution.

> [!TIP]
> **Want to contribute or ask about source access?** Contact Yash on [LinkedIn](https://www.linkedin.com/in/yash-nalawde) or [GitHub](https://github.com/Majordean0303).
>
> **Support the project:** [Buy Me a Coffee](https://buymeacoffee.com/yashn0303)

[License agreement](EULA.txt) · [Changelog](CHANGELOG.md) · [Releases](https://github.com/LazyAutomatar/Visio-Creator/releases) · [Issues](https://github.com/LazyAutomatar/Visio-Creator/issues)

Cisco, Catalyst, IOS, and Nexus are trademarks of Cisco Systems, Inc. Microsoft and Visio are trademarks of the Microsoft group of companies. FortiGate is a trademark of Fortinet, Inc. diagrams.net is a trademark of JGraph Ltd. This independent project has no affiliation with any of these companies. Check the commands you run against your change-control policy before using live discovery on production equipment.
