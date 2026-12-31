---
title: What's Included
section: Start Here
order: 30
updated: 2026-08-28
---

# What's Included

Shani OS comes fully equipped with a comprehensive software stack, carefully curated for desktop computing, development, gaming, and professional workloads. Everything works out of the box—no configuration required.

## System Foundation

- **Base:** Arch Linux with rolling release updates, latest stable kernel with Intel and AMD microcode
- **Firmware:** Comprehensive collection split by vendor: AMD GPU, Atheros, Broadcom, Cirrus, Intel, MediaTek, NVIDIA, Radeon, Realtek, and others
- **Bootloader:** systemd-boot with UEFI and Secure Boot support
- **Boot Graphics:** Plymouth with BGRT theme (displays manufacturer logo during boot)
- **Initramfs:** dracut with full UKI (Unified Kernel Image) generation via `gen-efi`
- **Filesystem:** Btrfs with compression, CoW snapshots, automated maintenance and continuous background deduplication via bees
- **Encryption:** LUKS2 (cryptsetup), fscrypt, ecryptfs-utils, gocryptfs
- **Network Storage:** NFS client/server, Samba/CIFS, SSHFS
- **Updates:** Atomic deployment via **shani-deploy** with automatic rollback on failed boot

## Security

- **Mandatory Access Control:** AppArmor enabled by default with policies enforced at boot
- **Firewall:** firewalld active with pre-configured rules for KDE Connect (the protocol Shani Shell's phone link also speaks) and Waydroid
- **Intrusion Prevention:** fail2ban for automated log-based banning
- **TPM:** tpm2-tools and tpm2-tss for hardware security module interaction
- **Smart Card & Hardware Keys:** opensc, ccid, libfido2 (FIDO2/U2F security keys)
- **Remote Access:** OpenSSH 10.x, Tailscale mesh VPN, cloudflared zero-trust tunnels
- **VPN Protocols:** OpenVPN, WireGuard, L2TP, PPTP, strongSwan/IKEv2, Cisco AnyConnect, SSTP, Fortinet SSL, Cisco VPNC — all pre-installed

## Desktop & Applications

- **Desktop Environment:** Niri with Shani Shell (the default), GNOME, KDE Plasma, or COSMIC (chosen at download), Wayland-first with full X11 compatibility
- **Pre-installed Apps (every edition):** Vivaldi browser, OnlyOffice
- **GNOME, Plasma and COSMIC also get:** Gear Lever, Warehouse, Flatseal, Pods, BoxBuddy
- **Niri (Shani Shell):** the shell's own 67 apps — among them Files, Text Editor, Image and Document Viewer, Media Player, Photos, Paint, Mail, Calendar, Contacts, Calls and Messages, Maps, Weather, Notes, Tasks, Calculator, Software (Flathub, Snap Store, Nix tools and AppImages — what Gear Lever, Warehouse and Flatseal do elsewhere), Containers (Podman and Distrobox — Pods and BoxBuddy elsewhere), Backup, Disks, System Monitor and Chronoa; plus KeePassXC, GNOME Boxes, Connections, Network Displays, qBittorrent and a few GNOME games
- **KDE extras:** Kate, Okular, Gwenview, Elisa, Haruna, Kamoso, KolourPaint, KRDC, KGet, KTorrent, KCalc, Skanlite, ISO Image Writer, Filelight (disk usage), Partitionmanager, KBackup, Spectacle (screenshots), Sweeper (cache/history cleaner), Print Manager, and games
- **GNOME extras:** Papers, Loupe, Showtime, Decibels, GNOME Text Editor, GNOME Calculator, GNOME Calendar, GNOME Maps, Simple Scan, Gnote, Meld, Boxes, GPaste (clipboard manager), Malcontent (parental controls), Rygel (DLNA/UPnP media sharing), Deja Dup (backup), GNOME Firmware, GSmartControl, and games
- **COSMIC extras:** COSMIC Terminal, COSMIC Text Editor, COSMIC Files, COSMIC Settings, COSMIC Applets, COSMIC Panel — a complete Rust-built desktop from System76
- **Package Formats:** Flatpak (primary, from Flathub, auto-updates every 12 hours), AppImage via Gear Lever (or Software on Niri), Nix package manager (pre-installed)
- **Containers:** Podman (rootless), podman-docker, buildah, skopeo, Distrobox, LXC, LXD, Apptainer, Snap

### Image Profiles

Shani OS ships in seven build profiles, each a distinct set of packages and system configuration:

| Profile | Desktop | Best for |
|---|---|---|
| `niri` | Niri + Shani Shell | The default and the AI desktop: one launcher, the shell's own apps, Chronoa built in, desktop/tablet/handheld layouts |
| `gnome` | GNOME | Touchpad/laptop users, GNOME ecosystem |
| `plasma` | KDE Plasma | Customization-heavy workflows, KDE ecosystem |
| `cosmic` | COSMIC | Modern Rust-based desktop, System76 hardware |
| `kiosk` | Cage + labwc (Firefox) | Single-purpose deployments — digital signage, kiosks, locked-down environments. Runs full-screen Firefox in a Cage/LabWC Wayland session with tmpfs home. |
| `gamescope` | gamescope + Steam Big Picture | A gaming console: boots straight into Steam, with a maintenance desktop behind it |
| `server` | None (headless) | Cloud instances, VMs, homelab servers |

All desktop profiles share the same base packages (`shani-core`, `shani-deploy`, `shani-settings`, networking, printing, scanning, multimedia, Bluetooth). They differ only in the desktop metapackage and edition-specific Flatpak sets. The server profile replaces the GUI stack with `systemd-networkd`, `cloud-init`, and container tooling. See [Fleet Deployment](../enterprise/fleet.md) for full profile details.

## Multimedia

- **Audio:** PipeWire 1.4.x with full ALSA, JACK, and PulseAudio compatibility; WirePlumber session manager — see [Audio (PipeWire)](../system/audio.md)
- **Audio Codecs:** FLAC, OPUS, Vorbis, MP3, AAC, AC3/DTS, ALAC, Speex, SBC, LDAC, aptX, LC3, WavPack
- **Video:** Complete GStreamer plugin suite; FFmpeg (full build); AV1, HEVC, VP8/VP9, H.264, H.265, AVIF, HEIF, JPEG XL, WebP
- **Image Processing:** ImageMagick, camera RAW via libraw; HDR via libplacebo and libdovi

## Graphics Drivers & APIs

- **OpenGL/GLES:** Mesa 3D 25.x for Intel, AMD, NVIDIA (nouveau), and software rendering
- **Vulkan:** Drivers for Intel, AMD, NVIDIA open, software, VMs, DirectX-on-Vulkan, Qualcomm, Apple Silicon
- **Hardware Video Acceleration:** Intel iHD driver, NVIDIA open kernel module, VDPAU, VA-API
- **Hybrid Graphics:** nvidia-prime (PRIME render offload), switcheroo-control

## Printing & Scanning

- **Print System:** CUPS 2.4 with filters, PDF printer, network browsing, ipp-usb for driverless printers
- **Printer Drivers:** HP, Canon, Brother, and generic PCL/Foomatic/Gutenprint drivers
- **Scanning:** SANE with sane-airscan (driverless network scanning via IPP)

Full setup and troubleshooting guide: [Printing & Scanning](../system/printing.md).

## Networking

- **Connection Management:** NetworkManager 1.54.x, ModemManager (3G/4G/5G), wpa_supplicant
- **Mesh VPN / Tunneling:** Tailscale, cloudflared
- **DNS & Discovery:** dnsmasq, openresolv, Avahi (mDNS/DNS-SD)
- **Web Server:** Caddy 2.10.x with automatic HTTPS via Let's Encrypt
- **Remote Desktop:** FreeRDP client; kRDP/kRFB (KDE); gnome-remote-desktop (GNOME); on Niri, **Settings › Connections › Sharing › Share this screen** (VNC through wayvnc, off until switched on, always with a password) and GNOME Connections to reach other computers
- **Bluetooth:** Full BlueZ stack, active by default — see [Bluetooth](../networking/bluetooth.md)

## Gaming

- **Controllers:** 8BitDo, PlayStation DS3/DS4/DualSense, Xbox, Nintendo Switch Pro, Joy-Cons, and many more
- **Racing Wheels:** Logitech, Thrustmaster, Fanatec with full force feedback
- **RGB Peripherals:** OpenRGB udev rules for keyboards, mice, headsets, fans from all major manufacturers
- **GameMode:** Auto-applies CPU governor, I/O priority, and GPU performance mode when games are launched
- **Full stack (KDE Plasma only):** Steam, Heroic, Lutris, RetroArch, Bottles, GOverlay, Oversteer, Piper, AntiMicroX pre-installed as Flatpaks — install the same apps yourself on GNOME or Niri (on Niri, `Super`+`G` opens the shell's game overlay)

Full guide: [Gaming](../software/gaming.md).

## Shell Experience

- **Default Shell:** Zsh 5.9 with fish-style syntax highlighting, autosuggestions, and history substring search
- **Prompt:** Starship — two-line Saturn prompt with git, toolchain, exit status and timing (Nerd Font glyphs; FiraMono Nerd Font ships)
- **Smart History:** McFly — neural network command history search
- **Fuzzy Finder:** FZF — Ctrl+T (files) and Alt+C (cd) in Zsh, Bash and Fish; Ctrl+R is McFly
- **Modern CLI tools:** eza (`ls`), bat (`cat`, coloured `man`), fd, ripgrep, zoxide (`z`), delta (git diffs), tealdeer (`tldr`), fastfetch greeting
- **Configured for you:** tmux, git, micro (default editor), nano and vim, in the Saturn colours; see [Shell & Environment](../updates/shell.md)
- **Alternatives:** Bash 5.3 and Fish 4.5 also installed

## Fonts & Accessibility

- **Fonts:** Noto fonts family (including CJK, emoji); Indian language support pre-configured via fontconfig for Devanagari, Bengali, Gujarati, Gurmukhi, Kannada, Malayalam, Oriya, Tamil, and Telugu
- **Input Methods:** IBus with typing booster, Chinese (Pinyin), Japanese (Anthy), Korean (Hangul), Vietnamese (Unikey), and Indic scripts
- **Accessibility:** Orca screen reader, espeakup (speech synthesis via espeak-ng), brltty (braille) — full guide: [Accessibility](../system/accessibility.md)

## See Also

- [What is Shani OS?](what-is-shanios)
- [COSMIC edition announcement](https://blog.shani.dev/post/shani-os-cosmic-edition)
- [Release notes (full package tables)](https://blog.shani.dev/post/2026-04-15-release-notes)
- [Fleet Deployment (image profiles)](../enterprise/fleet.md)
