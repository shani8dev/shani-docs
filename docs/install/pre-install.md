---
title: Pre-Installation Setup
section: Install
order: 20
updated: 2026-08-28
---

# Pre-Installation Setup

## BIOS/UEFI Configuration

Configure your firmware before installation (typically accessed via F2, F10, Del, or Esc during startup):

1. **Enable UEFI Boot** — Disable legacy/CSM mode. Shani OS requires UEFI.
2. **Disable Fast Boot** — Fast Boot can interfere with USB boot and Linux installation.
3. **Secure Boot can stay enabled** — Shani OS's installer media is pre-signed with its MOK (Machine Owner Key). If Secure Boot is on, firmware will launch **MokManager** automatically the first time you boot the USB, letting you enroll the key from disk before the live environment starts. If you'd rather skip that extra step during installation, disable Secure Boot temporarily and enroll the key later — the installer stages MOK enrollment for the installed system automatically (see [First Boot](./first-boot.md)).
4. **Set SATA Mode to AHCI** — Ensures optimal disk performance and compatibility.
5. **Enable Virtualization** — Enable Intel VT-x or AMD-V for container support.

## Downloading & Verifying the ISO

Download the Shani OS ISO from [downloads.shani.dev](https://downloads.shani.dev/) (primary, served from Cloudflare R2). SourceForge mirrors the base images and past releases. Three editions have signed install ISOs:

- **Niri Edition** — the default: Shani Shell and Chronoa. [Download](https://downloads.shani.dev/#niri)
- **GNOME Edition** — [Download](https://downloads.shani.dev/#gnome)
- **KDE Plasma Edition** — gaming and power users. [Download](https://downloads.shani.dev/#plasma)

Each release's ISO is `signed_shanios-EDITION-YYYY.MM.DD-x86_64.iso`, next to its `.sha256` checksum and `.asc` signature. Sizes vary by edition and release; the downloads page shows the current one.

> **COSMIC, Kiosk, and Server** profiles are available as base images (`.zst` send-streams) only — they do not have signed install ISOs. See [Cloud Images Beyond AWS](../enterprise/cloud-images.md) for how to deploy these profiles.

> There is no separate "Server" ISO. A server image profile exists but is only built as a cloud image (AWS AMI via the packer pipeline), not as installable install media.

**Always verify before writing.** Every Shani OS ISO is SHA256 checksummed and GPG signed. Verifying the checksum confirms the file downloaded completely and hasn't been tampered with. Place the `.iso`, `.sha256`, and `.asc` files in the same directory before running the commands below.

### Linux / macOS — Verify SHA256 + GPG

```bash
iso='signed_shanios-EDITION-YYYY.MM.DD-x86_64.iso'   # the file you downloaded

# 1. Verify checksum
sha256sum -c "$iso.sha256"

# 2. Import the Shani OS signing key (once)
gpg --keyserver keys.openpgp.org --recv-keys 7B927BFFD4A9EAAA8B666B77DE217F3DA8014792

# 3. Verify GPG signature
gpg --verify "$iso.asc" "$iso"
```

SHA256 expected output: `signed_shanios-EDITION-YYYY.MM.DD-x86_64.iso: OK`. GPG should report `Good signature`, and the primary key fingerprint it prints must be `7B92 7BFF D4A9 EAAA 8B66  6B77 DE21 7F3D A801 4792`. Any other result means the download is corrupt or tampered — delete it and re-download.

### Windows (PowerShell) — Verify SHA256

```powershell
Get-FileHash signed_shanios-EDITION-YYYY.MM.DD-x86_64.iso -Algorithm SHA256
```

Compare the output hash against the contents of the downloaded `.sha256` file — they must match exactly.

## Writing to USB

- **Recommended (all platforms):** [Balena Etcher](https://etcher.balena.io) — select ISO, select USB, flash.
- **Windows alternative:** [Rufus](https://rufus.ie) — use **DD image mode**, not ISO mode.
- **Linux with `dd`:**

```bash
# Find your USB device first — confirm the target before proceeding
lsblk

# Write (replace /dev/sdX with your actual USB device, e.g. /dev/sdb)
sudo dd bs=4M if="$iso" of=/dev/sdX status=progress oflag=sync
```

> **Do not use Ventoy.** Ventoy's ISO mounting method conflicts with Shani OS's bootloader and will cause installation failures. Use Balena Etcher or Rufus instead.

## See Also

- [Installation Steps](steps)
- [System Requirements](requirements)
- [First Boot](first-boot)
- [LUKS after installation](https://blog.shani.dev/post/shani-os-luks-after-installation)
