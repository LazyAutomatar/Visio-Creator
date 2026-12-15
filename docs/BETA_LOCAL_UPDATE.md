# Beta Builds & Local In-Place Updates Guide

This document describes the workflow, installation isolation, and security boundaries of the **Local Repository In-Place Update** feature in Visio Creator Beta.

---

## 1. Overview & Purpose

During active development and beta testing, reinstalling via the Inno Setup wizard (`VisioCreator_Setup_v...exe`) after every build adds unnecessary clicks.

Visio Creator Beta provides a seamless **In-Place Local Beta Update** workflow:
1. Beta installers (`VisioCreator_Setup_v<Ver>-beta.*.exe`) install per-user to `%LocalAppData%\Programs\Visio Creator Beta` — so updates require **zero Windows UAC prompts**.
2. Once you browse your local repo (or run a local beta build/update script), Visio Creator remembers the repo path in `%LocalAppData%\VisioCreator\local_beta_repo.txt`.
3. Inside **About -> Software Updates & Releases -> BETA TESTING: In-Place Local Update**, you can use **Update Now** (1 click to apply an already-built `dist\win-x64\VisioCreator.exe`) or **Rebuild & Update** (1 click to compile Release `win-x64` from source and update in-place).

---

## 2. Strict Security Boundary: Beta Builds Only

> [!IMPORTANT]
> **Production Protection Invariant**: Local in-place updating and rebuilding are **exclusively permitted on Beta builds** (`*-beta*`, `*-rc*`, `*-preview*`, `*-dev`). They are **strictly prohibited on public production releases**.

### Multi-Layer Defense Matrix

| Layer | Mechanism | Behavior on Public Release |
| :--- | :--- | :--- |
| **UI Presentation** | `AboutView.axaml` (`IsVisible="{Binding IsBetaBuild}"`) | Section is **completely hidden** and not rendered. |
| **ViewModel Logic** | `MainViewModel.ApplyLocalBetaUpdateAsync` / `RebuildAndApplyLocalBetaUpdateAsync` | Checks `IsBetaBuild`; refuses execution if false. |
| **Core Service Guard** | `UpdateService.ApplyLocalUpdateAndRestart` / `RebuildLocalBetaAsync` | Checks running assembly + source binary/csproj version; throws `InvalidOperationException` if non-beta. |
| **Automation Script** | `scripts/update-local-beta.ps1` | Verifies repo, source binary, and target slot are Beta; refuses to overwrite genuine public Production installs. |

Public release builds verify updates strictly against `https://github.com/LazyAutomatar/Visio-Creator/releases/latest/download/update_manifest.json` with HTTPS, trusted host validation, PE `'MZ'` validation, and SHA-256 checksum parity.

---

## 3. How It Works (Under the Hood)

1. `UpdateService.LocateExecutableInFolder` locates the newest valid **standalone single-file** `VisioCreator.exe` in standard locations (`dist\win-x64\VisioCreator.exe`, Release publish, etc.) while excluding framework-dependent apphosts alongside `VisioCreator.dll` / `.deps.json`.
2. If you click **Rebuild & Update**, `UpdateService.RebuildLocalBetaAsync` runs `dotnet publish -c Release -r win-x64 --self-contained true /p:PublishSingleFile=true` (staging in `%TEMP%` if you launched directly from `dist\win-x64`).
3. `ApplyLocalUpdateAndRestart` validates the PE `'MZ'` header and Beta version, checks `CanWriteToDirectory` (only requesting UAC elevation if installed in a protected folder such as `Program Files`), spawns a detached PowerShell worker, and shuts down cleanly.
4. The detached worker waits for the PID to exit, retries replacement up to 15 times with `.bak` backup/rollback protection, logs any unexpected failure to `%LocalAppData%\VisioCreator\Logs\beta_update_error.log`, relaunches the updated binary, and deletes itself.

---

## 4. Cleaning Up Start Menu Clashes & Older Installs

Older beta setups installed without `-DBetaBuild=1` registered under the public Production AppId (`Visio Creator`) in `C:\Program Files (x86)\Visio Creator`, creating two Start Menu entries (`Visio Creator` vs `Visio Creator Beta`).

To audit or clean stale HKLM / mis-mapped installations and install the clean per-user Beta build:
```powershell
# Inspect installed entries & Start Menu shortcuts (read-only)
.\scripts\cleanup-beta-installs.ps1 -WhatIf

# Clean stale/mis-mapped Beta installs (preserves any genuine non-beta Production release) and install fresh Beta per-user
.\scripts\cleanup-beta-installs.ps1 -InstallFresh
```

---

## 5. Developer CLI Commands

```powershell
# 1. Build clean canonical Beta EXE, portable ZIP, Setup Installer, and SHA256SUMS.txt into dist/
.\scripts\build-beta-installer.ps1

# 2. Update installed Beta in-place using latest compiled binary (or add -Build to compile first)
.\scripts\update-local-beta.ps1 -Build

# 3. Verify branding compliance and empirical installer/PE/ZIP integrity
.\scripts\audit-branding.ps1
.\scripts\test-release-empirical.ps1
```

Canonical outputs produced in `dist/`:
- `dist\win-x64\VisioCreator.exe` (Self-contained single-file win-x64 binary)
- `dist\VisioCreator-v<Version>-win-x64-portable.zip` (Portable ZIP archive)
- `dist\VisioCreator_Setup_v<Version>.exe` (Per-user Beta Inno Setup Installer)
- `dist\SHA256SUMS.txt` (SHA-256 checksum manifest)
