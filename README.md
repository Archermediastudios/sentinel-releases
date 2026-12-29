# Sentinel — Official Linux Releases

**Sentinel** is a precision Linux hardware monitor, system diagnostics suite, floating telemetry overlay, and optional local AI telemetry assistant by **Archer Media Studios**.

This repository hosts official public Linux release installers and SHA256 verification manifests for Sentinel.

## Latest Release

Download the latest installers and checksums from the [Releases](https://github.com/Archermediastudios/sentinel-releases/releases) page.

## Supported Platforms

- **Architecture:** `x86_64` (`amd64`) Linux
- **Primary Target:** Ubuntu / Kubuntu 24.04 LTS and newer (Debian-based distributions)
- **Desktop Environments:** KDE Plasma, GNOME, and X11/Wayland desktops
- **Optional Local AI:** Sentinel's built-in **AI Engine Manager** detects, guides setup of, and manages local [Ollama](https://ollama.com) models on demand. Ollama binaries and AI models are **not** bundled in Sentinel installers.

## Installation

### Option 1: AppImage (Universal x86_64 Linux)

```bash
chmod +x Sentinel-1.0.0-x86_64.AppImage
./Sentinel-1.0.0-x86_64.AppImage
```

### Option 2: Debian / Ubuntu / Kubuntu (`.deb`)

```bash
sudo apt install ./sentinel_1.0.0_amd64.deb
```

Launch **Sentinel** from your application menu or run `sentinel` in a terminal.

To uninstall:

```bash
sudo apt remove sentinel
```

User preferences and profiles are stored in `~/.config/sentinel`.

## Verifying Downloads

Verify your download against `SHA256SUMS.txt`:

```bash
sha256sum -c --ignore-missing SHA256SUMS.txt
```

---

Copyright © 2026 Archer Media Studios. All rights reserved.
