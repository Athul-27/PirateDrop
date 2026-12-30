<p align="center">
  <img src="assets/icon.ico" width="104" alt="PirateDrop icon" />
</p>

<h1 align="center">PirateDrop</h1>

<p align="center">
  <b>Peer-to-peer file sharing, made effortless.</b><br />
  A polished Windows desktop app powered by <a href="https://github.com/schollz/croc">croc</a>.<br />
  Send files and folders without touching a terminal.
</p>

<p align="center">
  <a href="https://www.python.org/downloads/"><img src="https://img.shields.io/badge/Python_3.12-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.12" /></a>
  <a href="https://pypi.org/project/PySide6/"><img src="https://img.shields.io/badge/PySide6-41CD52?style=for-the-badge&logo=qt&logoColor=white" alt="PySide6" /></a>
  <a href="https://github.com/schollz/croc"><img src="https://img.shields.io/badge/croc_v11.5.4-bundled-0078D4?style=for-the-badge" alt="croc v11.5.4 bundled" /></a>
  <a href="https://www.python.org/downloads/windows/"><img src="https://img.shields.io/badge/Windows-ready-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Windows ready" /></a>
</p>

<p align="center">
  <a href="https://github.com/Athul-27/PirateDrop/releases"><img src="https://img.shields.io/badge/Download_PirateDrop.exe-000000?style=for-the-badge&logo=windows&logoColor=white" alt="Download PirateDrop.exe" /></a>
</p>

---

> **Drop. Share. Done.**<br />
> PirateDrop turns the reliable [croc](https://github.com/schollz/croc) transfer engine into a clean, high-contrast desktop experience. No terminal commands, no fragile setup, and no account required.

## Quick start

1. **Download** the latest `PirateDrop.exe` from the [Releases page](https://github.com/Athul-27/PirateDrop/releases).
2. **Launch** the app. The bundled croc engine is detected automatically.
3. **Send or receive** using file pickers, drag and drop, share codes, links, or tokens.

> **Windows SmartScreen or antivirus warning?**<br />
> This is a one-file PyInstaller build, so unsigned or newly built executables can trigger a warning. For this project's own release, choose **More info** then **Run anyway** if you trust the download.

## The PirateDrop experience

<p align="center">
  <img src="assets/UI.png" alt="PirateDrop interface" width="720" />
</p>

<p align="center">
  <b>Neo-brutalist by design.</b> Pure black and white, sharp edges, readable monospace codes, and a UI that scales comfortably on Windows.
</p>

## Features

| **Feature** | **Details** |
|:---|:---|
| **Send files and folders** | Pick with a dialog or drag and drop. Queue multiple transfers and keep the workflow moving. |
| **Direct or stored transfers** | Connect peer to peer directly, or store an encrypted copy for flexible sharing. |
| **Flexible receiving** | Paste a share code, URL, or store token, then choose where the files should land. |
| **Live transfer progress** | Real percentages, speeds, and ETAs parsed from croc output, never invented. |
| **Useful controls** | Cancel transfers gracefully, with bounded cleanup when a process will not exit. |
| **Transfer history** | The last 200 transfers stay private on your machine. |
| **Configurable storage** | Set stored-transfer expiration from 30 minutes to 2 weeks and download limits from 1 to 20. |
| **Portable by design** | croc v11.5.4 and the application icon are packaged with the Windows executable. |

## Security, plainly explained

> **Codes and links are keys to your transfer.** Anyone who has one can download the files, so share them only with people you trust.

- **Direct mode** keeps the transfer peer to peer.
- **Stored mode** uploads an encrypted copy to [getcroc.com](https://getcroc.com) with your chosen expiration and download limit.
- **History is local** and stored in `%APPDATA%\PirateDrop\history.json`; clear share codes and links from the **HISTORY** tab when you no longer need them.
- **croc is checked at startup**, and its location can be configured in the **SETTINGS** tab.

## Build from source

**Requirements:** Windows, Python 3.12+, and Git.

```powershell
git clone https://github.com/Athul-27/PirateDrop.git
cd PirateDrop
pip install -r requirements.txt

# Run in development
python app.py

# Build dist\PirateDrop.exe
.\build.ps1
```

`build.ps1` cleans previous outputs, generates the icon if needed, and runs PyInstaller with `app.spec`. The build bundles `croc.exe` and `assets/icon.ico`.

## Tests

```powershell
# Unit tests with mocked croc processes and offscreen Qt
python -m pytest

# Real end-to-end transfer using the bundled croc engine
python -m pytest --run-integration
```

The integration test requires network access.

## Project map

<details>
<summary><b>Explore the source tree</b></summary>

```text
PirateDrop/
├── app.py              # Application entry point
├── app.spec            # PyInstaller build configuration
├── build.ps1           # Clean and build script
├── croc.exe            # Bundled croc v11.5.4 executable
├── assets/             # Icon and interface screenshot
├── ui/                 # Qt screens, dialogs, and styles
├── services/           # Transfer service, progress parsing, config, history
├── scripts/            # Icon generator
├── tests/              # Unit and integration tests
└── docs/               # Implementation and croc integration notes
```

</details>

## Tech stack

| Layer | Technology |
|---|---|
| Language | Python 3.12 |
| Interface | PySide6 (Qt for Python) |
| Transfer engine | croc CLI v11.5.4, bundled |
| Packaging | PyInstaller one-file, windowed build |
| Testing | pytest |

## Good to know

- **Windows only** for the packaged desktop app.
- Direct transfers need a reachable relay or direct connection; croc's `--no-local` option may help on restrictive networks.
- Progress parsing depends on croc's output format.
- Send and Receive run independently, so a send and a receive can be active at the same time.

<p align="center">
  <br />
  <b>PirateDrop</b><br />
  <i>Simple transfers. Sharp design.</i>
  <br />
  <br />
  <a href="https://github.com/Athul-27/PirateDrop/releases">Get the latest release</a>
</p>
