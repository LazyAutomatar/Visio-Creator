# Changelog

All notable changes to **Visio Creator** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.1.0] - 2026-12-25

### Inputs
- Every input file is now reported. Empty, binary, damaged or unrecognised files say why they were skipped, and an issues panel lets you filter by errors, warnings or notes, copy the list or save it as CSV.
- Drag and drop backups, folders, `.zip` archives, a workbook or a diagram onto **Inputs**. Chosen backups show as a list you can edit, and missing ones are named before **Generate Diagram** runs.
- Inventory workbooks can have title rows above the column names. Missing columns, duplicate names or addresses and invalid addresses are reported.
- Opening another diagram over one you have edited now asks first and saves a recovery copy.
- Common problems, such as a file that is open in Visio, are explained in plain words.

### Reading backups
- DHCP switches are no longer merged into one device, and adding backups keeps a second uplink between two switches.
- Neighbors on non-Cisco port names, CDP names that carry a serial number and settings in tab-indented configs are no longer lost.
- Switches are no longer mistaken for PCs, and sites are no longer guessed from part of a longer word.

### Live Discovery
- Each device says why it failed or that it was only partly read, and **Retry failed devices** asks only those again.
- Output lines ending in `#` or `>` no longer cut a command short, and a rejected enable secret is reported.
- New settings for maximum hops, parallel sessions and saving captures. Captures are now kept in your user data folder, with a button to open it.
- A warning appears when no subnet filter is set.
- Long replies from a switch take less work to read.

### Export & canvas
- After a Visio or Draw.io export you see what was written and what was left out, with **Open file** and **Show in folder**.
- Importing a `.vsdx` or `.drawio` file lists what had to be guessed or left out.
- <kbd>Ctrl</kbd> + <kbd>S</kbd> saves a project copy and <kbd>Ctrl</kbd> + <kbd>O</kbd> opens a project or diagram.
- Port-channel markers and device details no longer lag behind your edits.
- Role images now match whole words in file names, and `$` or `{ }` in device names stay as written in labels.
- The menu button now sits in the title bar.
- Visio Creator has a new logo.
- Live Discovery number fields, Settings, About and Add Device no longer hide or cut off text, Live Discovery fits small windows, and at start the theme button and Settings show the system theme that is in use.

### Linux
- The Linux packages include `install.sh` and `uninstall.sh`. No root access is needed, and uninstalling keeps your saved data.
- This release has Windows and Linux downloads. There is no macOS download.

---

## [1.0.2] - 2026-12-11

### Desktop Experience
- Startup background update check with a title-bar **Update** pill that opens the review step in **About & System**.
- Adaptive high-DPI scaling with automatic detection, `Auto` / `75%`–`125%` presets in **Settings → Display Density & UI Scaling**, a header zoom pill, and <kbd>Ctrl</kbd> + <kbd>+</kbd> / <kbd>-</kbd> / <kbd>0</kbd>.
- Responsive navigation pane that collapses on narrow windows, and a startup window size that always fits the current screen.
- Four-card **About** view: inline updater with release notes and download progress, developer card with Buy Me a Coffee, expandable release history, and a capabilities overview.
- Floating **Exit Fullscreen** pill on the canvas alongside <kbd>F11</kbd> / <kbd>Esc</kbd>.

### Security & Reliability
- Updates are accepted only from this project's official GitHub releases over HTTPS, require a published SHA-256 checksum, download to a temporary `.part` file, and must pass executable header and checksum verification before the installer runs silently and relaunches the app.
- Device secrets (password hashes, SNMP communities, keys, and pre-shared keys) are masked before any live-discovery capture is written to disk, so saved backups never contain credentials in cleartext. Hostnames, interfaces, VLANs, and IP addresses are preserved.
- Terminal control characters and ANSI sequences are removed from backup captures and from every `.vsdx` and `.drawio` label.

### Topology & Diagrams
- Visio connectors keep their generated right-angle bends when a device is moved in Microsoft Visio, and nearly aligned ports now get a clean dogleg instead of a slightly slanted line.
- Hostnames that differ only by `-` or `_` remain separate devices; IP phone links reported on different switch ports are no longer merged.
- FortiGate firewalls are recognized from the CDP/LLDP platform string, multi-line LLDP system descriptions are read, and access points are never reclassified as switches.
- Chassis MAC identifiers reported as neighbors are left out of the diagram and listed as review notes.

### Live Discovery
- Falls back to `show cdp entry *` on Small Business switches and to `show lldp neighbors detail`, merging CDP and LLDP records per local port.
- Subnet filter accepts CIDR notation (`10.20.0.0/16`) as well as a text prefix.
- Only neighbors with switch or router evidence and a usable unicast management address are contacted; looped networks visit each switch once.

---

## [1.0.1] - 2026-11-24

### Added & Improved (Public Production Release)
- **PNG Foreign Image Stencils & Draw.io Embeddings**:
  - Embedded native Foreign Image shapes in Visio (`.vsdx`) and inline Base64 data URIs in Diagrams.net (`.drawio`) with seamless round-trip preservation.
  - Per-role custom stencil and PNG icon mapping table in Settings with visual previews and file pickers.
- **Dynamic Label Customization Engine**:
  - Configurable displayed fields (Hostname, IP Address, Model, Role, MAC, Serial, Location, Custom text).
  - Placement options (Inside Shape, Below Shape) with dynamic auto-sizing and bottom-port clearance.
- **Multi-Selection Inspector & Layout Alignment**:
  - Multi-node marquee selection with bulk role assignment, bulk location tagging, and multi-node deletion.
  - Visual alignment tools (Align Left, Right, Top, Bottom, Center X/Y) and even horizontal/vertical distribution.
- **Enterprise 250-Device Benchmark Campus**:
  - Instant one-click sample project and synthetic switch backup suite accessible from Inputs and README.
  - Device provenance tracking ("Why is this device here?") and conflicting neighbor identification in the Inspector.
- **Incremental Backup Ingestion & Connection Discovery**:
  - Incremental merge engine preserving manual canvas coordinates while adding newly discovered devices and connections.
  - Multi-file, directory, and `.zip` archive ingestion for Cisco switch configuration backups.
- **Infinite Canvas & Rendering Performance**:
  - Infinite coordinate space with seamless panning across all quadrants.
  - Theme synchronization across Dark, Light, and System Default modes with zero text collisions or label overlaps.

---

## [1.0.1-beta.2] - 2026-11-22

- Open a 250-device example campus from Inputs, or import its sample backups from the README.
- Inspect where a device came from and review conflicting neighbor identities.
- Export visible device layers, including immediately after changing a filter.
- Restore a locally autosaved manual layout from Inputs. Dragging and alignment use smaller undo records.
- Large diagrams can fit in one view. Connector routing and PNG stencil rendering do less repeated work.

## [1.0.1-beta.1] - 2026-11-07

### Added
- **Add missing links by hand:** a dialog pre-selects the devices chosen on the canvas and accepts media (Auto, Copper, Fiber), link type, interfaces, speed, and notes. Open it from the canvas toolbar, the Inspector, or <kbd>Ctrl</kbd> + <kbd>L</kbd>. Self-loops, duplicate wires, and missing devices are rejected.
- **Infinite canvas:** devices can be dragged and the view panned in every direction without hitting a left or top edge. Exports normalize coordinates automatically.
- **FortiGate firewalls** are recognized from configuration backups and placed in the firewall tier. Deep filter rules no longer overwrite the firewall hostname.
- **More device types:** MikroTik routers, Yealink and similar video or phone endpoints, Proxmox virtualization hosts, and common workstation names are classified automatically.

### Changed
- Neighbor hostnames reported with a domain suffix are matched to the same device, so fully qualified and short names no longer create duplicates.
- The command-line `--backups` option accepts a folder as well as individual `.conf`, `.log`, `.cfg`, `.txt`, and `.zip` files.

---

## [1.0.0] - 2026-11-07

### Added
- First stable release for Windows, macOS, and Linux, published on [GitHub Releases](https://github.com/LazyAutomatar/Visio-Creator/releases).
- Vector topology canvas with role color stripes, port badges at both ends of every link, and right-angle link routing that follows device moves.
- Group operations: marquee selection, synchronized group dragging, <kbd>Ctrl</kbd> + <kbd>A</kbd> to select all and <kbd>Esc</kbd> to clear.
- Native Microsoft Visio (`.vsdx`) export with glued dynamic connectors. Microsoft Visio does not need to be installed.
- Native diagrams.net (`.drawio`) export with the same layout and port labels.
- In-app updates verified with SHA-256 checksums before a silent in-place install.

---

## [1.0.0-beta.2] - 2026-11-05

### Changed
- Collapsible navigation pane with **About & System** anchored at the bottom, and a compact custom title bar that leaves room for the window controls.
- **Inputs & Setup** is the first screen. A successful build opens the canvas, and **New Diagram** returns to Inputs with a clean project.
- Full-screen canvas with <kbd>F11</kbd> and <kbd>Esc</kbd>, and a toolbar button to show or hide the device tree.
- Dark, Light, and System themes switch instantly from the title-bar pill.
- Diagnostic activity log in **About & System** with Copy, Clear, and Open Folder actions.
- Infinite canvas with cursor-centered zoom and middle-click, right-click, or <kbd>Space</kbd> + drag panning.
- Port badges sit centered on each wire, with vertical links reading top to bottom.
- Draw.io port labels stay attached to their link ends when devices are moved in diagrams.net. Link colors match the canvas: copper, fiber, port-channel, access point, and IP phone.

---

## [1.0.0-beta] - 2026-10-25

### Added
- Cross-platform desktop application for Windows, macOS, and Linux with an interactive canvas, device search, evidence inspector, and reconciliation log.
- Command-line mode that generates `.vsdx` diagrams from inventory workbooks, Cisco backups, or saved projects for scheduled jobs.
- Rejection of blank, invalid, and self-referencing neighbor records, disambiguation of truncated hostnames, and campus roles for access points, IP phones, and wireless LAN controllers.
- Links detour around devices in their path, and dense access layers wrap into bounded rows.
- Crisp hostname and management IP text in Visio, centered port-channel ovals, and clear errors when a custom `.vssx` stencil cannot be used.
- About view with application details and developer information, plus a persistent log file under the application data folder.

---

## [0.9.0] - 2026-10-15

### Added
- Application icon for Windows, macOS, and Linux.
- Drag-and-drop with magnetic alignment guides on an infinite canvas.
- Layer toggles for access points, IP phones, and port-channels.

---

## [0.8.0] - 2026-10-14

### Added
- Hierarchical layout that places core, distribution, and access switches in rows, with access points grouped below their switch ports.
- Live SSH discovery from a seed switch that follows CDP/LLDP neighbors and skips IP phones and access points.

---

## [0.7.0] - 2026-10-05

### Added
- Native Microsoft Visio (`.vsdx`) generation without Microsoft Visio installed.
- Custom `.vssx` stencil mapping by device role.
