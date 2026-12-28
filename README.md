<h1 align="center">könkup</h1>

<p align="center">
  Backup &amp; restore Mozilla-family browser profiles on Windows —<br>
  Firefox, Thunderbird, SeaMonkey and their forks. Local and private: no account, no uploads, no telemetry.
</p>

<p align="center">
  The rebuilt successor to <b>MozBackupSharp</b>,
  in the tradition of the original <a href="https://github.com/JasnaPaka/mozbackup">MozBackup</a>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-2.0.0-blue" alt="Version 2.0.0">
  <img src="https://img.shields.io/badge/.NET%20Framework-4.8-purple" alt=".NET Framework 4.8">
  <img src="https://img.shields.io/badge/platform-Windows%207%20SP1%2B-lightgrey" alt="Windows 7 SP1+">
  <img src="https://img.shields.io/badge/arch-x86%20%7C%20x64-informational" alt="x86 and x64">
  <img src="https://img.shields.io/badge/license-MPL--2.0-orange" alt="License: MPL-2.0">
</p>

---

## Screenshot
 
![Main](https://github.com/gthzee/MozBackupSharp/raw/main/main.png)

---

## Features

- **One-click backup & restore** of browser profiles (`.pcv` archives), with
  per-component selection: bookmarks & history, passwords & keys, cookies, form
  history, preferences, extensions, certificates, mail folders, address books,
  sessions & storage — plus an “include everything else” option.
- **Password protection in two modes:**
  - **AES** (recommended) — PBKDF2 + AES-256-CBC + HMAC-SHA256 container,
    byte-compatible with MozBackupSharp encrypted archives.
  - **Classic ZIP** — ZipCrypto, the same format the original MozBackup
    writes; readable by MozBackup, MozBackupSharp and standard ZIP tools.
- **Fully compatible archives.** Plain backups are standard ZIP files named
  `.pcv`. New backups carry both a `_konkup/manifest.json` and a legacy
  `_mozbackupsharp/manifest.json`; old MozBackup/MozBackupSharp archives
  restore unchanged, including manifest-less legacy files.
- **Smart browser detector**
  - honours `installs.ini` and `[Install…]` sections — since Firefox 67 the
    per-install mapping wins over the legacy `Default=1` flag;
  - finds the installed executable via the registry, shows its **version**,
    and names Firefox channels (ESR / Beta / Nightly / Developer Edition);
  - **auto-detects unknown forks** by profile location (`%APPDATA%`) and
    Firefox-profile character (validated `prefs.js`, `key4.db`, … markers),
    de-duplicated against every built-in product;
  - probes portable **Tor Browser** / **Mullvad Browser** bundle layouts;
  - extensible via `ProfileLocations.ini` next to the EXE — no recompiling
    for new forks.
- **Running-browser protection.** könkup detects a running browser process
  (or a locked profile) *before* you start and warns you; a leftover
  `.parentlock` from a crashed browser is ignored. Files skipped during a
  backup are counted and reported.
- **Safe restore.** Zip-slip entries are refused, lock files are never
  restored, and a failed entry never leaves a corrupt file behind.
- **Cooperative Cancel** — the Start button becomes Cancel while an
  operation runs; cancelled backups leave no partial archive behind.
- **Fast cold start.** The window shell appears immediately; browser
  detection runs afterwards on a background thread. A single-instance
  guard brings the existing window forward on a second launch.
- **Modern themed UI.** Borderless window chrome, rounded cards with an
  accordion collapse (one card open at a time), custom dropdowns and pill
  scrollbars — no native grey boxes. Light / Dark / System themes with
  four accents (Firefox Orange, Blue, Teal, Violet); System mode follows
  Windows live.
- **Truly portable.** A single `könkup.exe` (plus the optional
  `ProfileLocations.ini`).

## Requirements

- Windows 7 SP1, 8.1, 10 or 11 (x86 or x64)
- Microsoft **.NET Framework 4.8** —
  <https://go.microsoft.com/fwlink/?linkid=2088631>
  (4.8 is the newest .NET Framework that runs on Windows 7 SP1; on Windows 7,
  SP1 is required.)

## Download

Grab a portable zip from the Releases page:

- **konkup-2.0.0-Portable-x64.zip** — for 64-bit Windows
- **konkup-2.0.0-Portable-x86.zip** — for 32-bit Windows

Unzip anywhere and run `könkup.exe`. No installation needed.

## Usage

1. Close the browser whose profile you will back up or restore
   (könkup warns you if it is still running).
2. Switch to the **Backup** or **Restore** tab at the top.
3. Choose the browser and profile. If yours is not listed, use
   **Add profiles.ini…** or **Custom folder…** (or drop a
   `ProfileLocations.ini` next to the EXE — see below).
4. For backups, choose what to include (everything checked = complete
   backup) and optionally protect the file with a password.
5. Press **Start backup / Start restore** and follow progress in the log.

## Backup file formats

| Mode | File | Restored by |
|---|---|---|
| No password | standard ZIP named `.pcv` | könkup, MozBackupSharp, original MozBackup, 7-Zip |
| **AES** (recommended) | encrypted container (`MBSPCVENC1`): PBKDF2 + AES-256-CBC + HMAC-SHA256 | könkup & MozBackupSharp |
| **Classic ZIP** | ZipCrypto-protected ZIP, same format as original MozBackup | könkup, MozBackupSharp, original MozBackup, standard ZIP tools |

## Supported browsers

Firefox (incl. ESR / Beta / Nightly / Developer Edition channels),
Waterfox, LibreWolf, Floorp, Zen Browser, Mullvad Browser, Tor Browser,
Pale Moon, Basilisk, K-Meleon, GNU IceCat, Comodo IceDragon, Cyberfox,
Mercury, Mypal, Flock, Thunderbird, Betterbird and SeaMonkey — plus
anything you add in `ProfileLocations.ini`, select manually, or that
könkup auto-detects in `%APPDATA%`.

## Adding a fork without recompiling

Create/edit `ProfileLocations.ini` beside `könkup.exe`:

```ini
[Product:ExampleFox]
Name=ExampleFox
Kind=FirefoxFork        ; Firefox, FirefoxFork, Thunderbird, ThunderbirdFork, SeaMonkey, Custom
Scope=Both              ; Roaming, Local, or Both
Roots=ExampleSoft\ExampleFox|ExampleFox
ExeNames=examplefox.exe ; optional — used for version/channel + running detection
```

Press **Refresh** in könkup and the new product appears.

## Privacy

könkup has no account, no uploads and no telemetry. Backups are created
exactly where you choose; theme, accent, collapse state and the last
archive folder are stored locally
(`könkup.settings.ini` beside the EXE, or in `%APPDATA%\könkup\` when the
install folder is read-only). If something unexpected fails, könkup shows
the error in a dialog — normal runs write no log files.

## Building from source

könkup is a single SDK-style project targeting **.NET Framework 4.8** with
**C# 12** (compile-time only), built with Visual Studio 2022+ or the .NET
SDK CLI on any OS — see source for details.

```bash
# x64
dotnet build source/src/Konkup.csproj -c Release -p:PlatformTarget=x64

# x86
dotnet build source/src/Konkup.csproj -c Release -p:PlatformTarget=x86
```

Outputs:

```text
source/artifacts/Release/x64/könkup.exe
source/artifacts/Release/x86/könkup.exe
```

Unit tests (detector fixtures + backup/restore round-trips):

```bash
dotnet run --project source/tests/Konkup.Tests.csproj -c Release
# Expected: ALL 68 CHECKS PASSED
```

## License & credits

Licensed under the [Mozilla Public License 2.0](LICENSE), consistent with
the upstream projects this work descends from. Please retain all original
license notices when distributing.

könkup is a rebuilt successor to
**MozBackupSharp**, itself a .NET successor to the original
[MozBackup](https://github.com/JasnaPaka/mozbackup) by Francis Gastellu.
Archive formats remain compatible with both.

The icon artwork is the Material Design Icons “folder-sync” glyph
(Apache-2.0, path data unmodified) — see `source/tools/ICON-LICENSE.txt`.
