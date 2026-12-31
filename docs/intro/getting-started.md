---
title: Getting Started
section: Start Here
order: 40
updated: 2026-12-31
---

# Getting Started

A complete walkthrough: choose your edition, download and verify the ISO, install, and configure Shani OS for daily use.

## Choosing Your Edition

Three editions have signed install ISOs. They share the same immutable core, update model and tools; only the desktop and its apps differ.

**Niri Edition** is the default and the AI desktop. Shani Shell draws the whole desktop — a scrolling window layout, one launcher for apps, files and settings, its own everyday apps (Files, Mail, Calendar, Maps, Software, Containers and more), an on-screen keyboard and layouts for desktop, tablet and handheld screens — with Chronoa, the local-first assistant, built in. Vivaldi and OnlyOffice come as Flatpaks.

**GNOME Edition** is the focused choice: fewer moving parts, the GNOME apps, and Shani Cassini as the system manager.

**KDE Plasma Edition** is the choice for gamers and power users: Steam, Proton, Heroic Games Launcher, Lutris and MangoHud pre-installed and configured, the KDE apps (Okular, Kate, Gwenview), and Shani Cassini.

**COSMIC** ships as a base image only, without an install ISO — see [Pre-Installation](../install/pre-install.md).

If you are unsure, start with Niri. Flatpak apps from any desktop run on every edition.

## System Requirements

- UEFI firmware (not legacy/CSM — most PCs made after 2012)
- 64-bit x86 CPU (Intel or AMD)
- Virtualisation enabled in BIOS (Intel VT-x or AMD-V)
- 4 GB RAM minimum, 8 GB recommended
- 32 GB storage minimum, 64 GB recommended
- 8 GB USB drive for installation

## Pre-Installation BIOS/UEFI Setup

Access your BIOS/UEFI via F2, F10, Del, or Esc at startup, then:

1. Disable legacy/CSM mode — enable UEFI boot
2. Disable Fast Boot
3. Leave Secure Boot **enabled** — Shani OS boots MOK-signed UKIs and the installer handles MOK enrollment automatically (MokManager appears on first USB boot to confirm). Only disable it as an exception, if your specific machine's firmware refuses third-party keys.
4. Set SATA mode to AHCI
5. Enable Intel VT-x or AMD-V

## Download and Verify

Download your edition from [downloads.shani.dev](https://downloads.shani.dev/) — [Niri](https://downloads.shani.dev/#niri), [GNOME](https://downloads.shani.dev/#gnome) or [KDE Plasma](https://downloads.shani.dev/#plasma). Each ISO is named `signed_shanios-EDITION-YYYY.MM.DD-x86_64.iso`, with a `.sha256` and an `.asc` beside it; sizes vary by edition and release.

Always verify before writing. Place the three files in the same directory, then:

```bash
iso='signed_shanios-EDITION-YYYY.MM.DD-x86_64.iso'   # the file you downloaded

# Verify checksum
sha256sum -c "$iso.sha256"

# Import signing key (once)
gpg --keyserver keys.openpgp.org --recv-keys 7B927BFFD4A9EAAA8B666B77DE217F3DA8014792

# Verify GPG signature
gpg --verify "$iso.asc" "$iso"
```

Both should report OK / Good signature.

## Write to USB

**Recommended:** [Balena Etcher](https://etcher.balena.io) — select ISO, select USB, flash. Works on Windows, macOS, and Linux.

**Windows alternative:** [Rufus](https://rufus.ie) — select your USB, select the ISO, change the write mode to **DD Image** (not ISO), click Start.

**Linux with dd:**
```bash
lsblk   # find your USB device
sudo dd bs=4M if="$iso" of=/dev/sdX status=progress oflag=sync
```

> **Do not use Ventoy.** Ventoy's ISO mounting method conflicts with the Shani OS bootloader.

## Installation

Boot from the USB (press F12, F2, or Del at startup and select the USB). Select **"Install Shani OS"** from the boot menu.

The installer walks you through:

1. Keyboard layout (always asked)
2. Disk selection (use automatic partitioning unless you need a custom layout)
3. **Encryption** — enable LUKS2 if this is a laptop (strongly recommended)
4. Install

Language/region, timezone, and user account creation are deferred to the first-boot Initial Setup wizard (see [Installation Steps](../install/steps.md) for the per-edition detail). Installation takes 10–15 minutes. The installer creates all Btrfs subvolumes, extracts the system image, builds both Unified Kernel Images, and registers the UEFI boot entry automatically. Remove the USB drive when prompted and reboot.

## First Boot

The boot splash appears. If you enabled encryption, you will be prompted for your passphrase (or, after enrolling TPM2, it unlocks silently). Then the first-boot setup runs: on Niri, Shani Shell's welcome screen asks for language, keyboard, network, location and time zone, creates your account and offers Chronoa, with large text, high contrast and the screen reader available from the start; on GNOME and Plasma, the Initial Setup wizard runs on first login.

Confirm your active slot:

```bash
cat /data/current-slot
# prints: blue
```

## Recommended First Steps

### 1. Add a Nix channel

Nix is pre-installed but needs a channel configured before installing packages:

```bash
nix-channel --add https://nixos.org/channels/nixpkgs-unstable nixpkgs
nix-channel --update
```

After this, `nix-env -i <package>` works for any Nixpkgs package. Installed packages live in `@nix` and survive every OS update.

### 2. Enroll TPM2 for passwordless disk unlock (if LUKS2 is enabled)

```bash
sudo gen-efi enroll-tpm2
```

See [TPM2 Enrollment](../security/tpm2.md) for full details.

### 3. Update the system

```bash
sudo shani-deploy
```

This downloads the latest OS image to the inactive slot, verifies it, builds a new UKI, and sets it as the next-boot default. Reboot when ready. A per-user background timer also checks for new images every 2 hours and prompts you with a dialog before deploying anything — you never have to remember to run `shani-deploy` yourself, and it never deploys without confirmation. If anything goes wrong after the reboot:

```bash
sudo shani-deploy -r  # rollback to previous slot
sudo reboot
```

### 4. Install applications

Flatpak is the primary way to install GUI applications:

```bash
flatpak install flathub com.spotify.Client
flatpak install flathub com.visualstudio.code
flatpak install flathub org.gimp.GIMP
```

Apps install to `@flatpak` and auto-update every 12 hours. For apps not on Flathub, Snap is pre-configured as a fallback:

```bash
snap install some-tool --classic
```

### 5. Set up Waydroid for Android apps (optional)

```bash
sudo waydroid init
waydroid session start
waydroid show-full-ui
```

Firewall rules are pre-configured. Hardware acceleration works on Intel and AMD.

## Installing Developer Tools

**Distrobox** creates a full mutable Linux container with any distro's package manager:

```bash
distrobox create --name arch-dev --image archlinux:latest
distrobox enter arch-dev   # full pacman + AUR inside

distrobox create --name ubuntu-dev --image ubuntu:24.04
distrobox enter ubuntu-dev  # full apt inside
```

The container's home directory is your home directory. Binaries exported from the container appear in your host app launcher.

**Nix** covers CLI tools and language runtimes:

```bash
nix-env -i nodejs rustup python312 ripgrep fd bat htop
```

**Podman** for containerised services and databases:

```bash
podman run -d -p 5432:5432 -e POSTGRES_PASSWORD=secret postgres
```

**AppImages** run directly; Gear Lever (pre-installed) integrates them into your launcher.

## Common Questions

**Can I install packages with pacman?**
No — the immutable root means changes would be overwritten on the next update. The workflow alternatives are: Flatpak for GUI apps, Snap as fallback, Nix for CLI tools and runtimes, Distrobox for a full mutable Linux environment, Podman for containerised services, and AppImages for portable executables.

**What happens to my files if I roll back?**
Nothing. Your home directory is in `@home`, Flatpak apps are in `@flatpak`, Nix packages in `@nix`, Snap packages in `@snapd` — all completely independent of the OS slots. An OS rollback never touches any of them.

**Can I dual boot?**
Possible but not recommended — other OSes may overwrite the Shani OS bootloader. A virtual machine via GNOME Boxes (pre-installed on Niri and GNOME) or virt-manager is the more reliable approach for running Windows alongside Shani OS.

**How do I find apps?**
[Flathub.org](https://flathub.org) has the full Flatpak catalogue. Browse it from the desktop in the **Software** app on Niri (which also searches the Snap Store and Nix command-line tools), GNOME Software, or KDE Discover. For CLI tools, [search.nixos.org](https://search.nixos.org/packages) covers the Nix package set.

## See Also

- [What is Shani OS?](what-is-shanios) — core concepts
- [Migrating from Traditional Linux](migrating) — workflow mapping table
- [What's Included](whats-included) — full software stack
- [Atomic Updates](../concepts/atomic-updates.md) — how `shani-deploy` works
- [TPM2 Enrollment](../security/tpm2.md) — passwordless disk unlock
