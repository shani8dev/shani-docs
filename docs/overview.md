---
title: Overview
section: Start Here
order: 10
updated: 2026-12-31
---

# Shani OS Technical Documentation

How to install Shani OS, use it, keep it healthy, and how it works underneath.

Shani OS is an **immutable Linux desktop** built on Arch Linux. The OS core is permanently read-only — nothing running on your machine can modify it, not even root. It always keeps two complete, bootable copies of the OS on disk. You run on one; updates are prepared on the other. When you're ready, reboot into the new one. If anything goes wrong, reboot back. It ships in three desktop editions with install ISOs — **Niri** (the default: Shani Shell and the Chronoa assistant), **GNOME**, and **KDE Plasma** — plus **COSMIC**, **Kiosk** and headless **Server** profiles built as base images. It works out of the box with no post-install tweaking required.

## Common Tasks

Start with what you came to do:

- **[Install an app](software/flatpak)** — open the **Software** app and search; that is the normal way. The terminal commands on that page are optional.
- **[Print a document](system/printing)** — Settings → Printers → Add Printer.
- **[Back up your files](system/backup)** — set up a backup drive in the Backup app.
- **[Share files with other computers](networking/samba)** or **[connect to Wi-Fi](networking/wireless)**.
- **[Set up email](servers/mail)** — the Mail app talks to your provider; **[send and receive texts](networking/kdeconnect)** with Shani Link.
- **[Something went wrong](troubleshooting)** — start with the golden rule at the top of that page.

## If You Are New

1. [What is Shani OS?](intro/what-is-shanios) — the ideas behind it, in one page
2. [Getting Started](intro/getting-started) — download, check, install, first sign-in
3. [Switching from Windows & macOS](intro/switching-from-windows) or [from another Linux](intro/migrating) — what the things you know are called here
4. [The Shani Shell Desktop](system/shani-shell) — finding your way around the default edition

## Editions

| Edition | Install media | Best For |
|---------|---------------|----------|
| **Niri** (default) | Signed ISO | The AI desktop — Shani Shell's launcher, apps and layouts for desktop, tablet and handheld, with Chronoa built in |
| **GNOME** | Signed ISO | A focused desktop — Windows/macOS switchers, office work, students, OEM deployments |
| **KDE Plasma** | Signed ISO | Gamers and power users — full gaming stack pre-installed, full KDE suite |
| **COSMIC** | Base image | System76's COSMIC desktop — tiling, keyboard-driven |
| **Kiosk** | Base image | Single-purpose deployments — digital signage, kiosks, locked-down environments |
| **Server** | Cloud image | Headless servers — minimal footprint, no desktop environment |

ISO sizes vary by edition and release; [downloads.shani.dev](https://downloads.shani.dev/) shows the current ones.

## How It Stays Working

Shani OS keeps two complete copies of itself. You run one while an update is written to the other, and a restart switches over. If the new copy does not start, the old one starts instead. Your files, settings and apps live outside both, so neither an update nor going back touches them. [What is Shani OS?](intro/what-is-shanios) explains each part, and **How It Works** in the sidebar goes all the way down.

## Current Release

**Stable:** 2026.12.26 (Niri) and 2026.12.05 (GNOME, KDE Plasma) · **Channels:** latest, stable

All images are SHA256 checksummed and GPG-signed. Verify downloads using the signatures at [downloads.shani.dev](https://downloads.shani.dev).

## Source Code

| Repo | Purpose |
|------|---------|
| [shani-platform](https://github.com/shani8dev/shani-platform) | Fleet management server (FastAPI) |
| [shani-fleet](https://github.com/shani8dev/shani-fleet) | Fleet agent (heartbeat, commands) |
| [shani-insights](https://github.com/shani8dev/shani-insights) | Workforce analytics server |
| [shani-deploy](https://github.com/shani8dev/shani-deploy) | Transactional deployment scripts |
| [shani-builder](https://github.com/shani8dev/shani-builder) | Build environment + package publisher |
| [shani-install-media](https://github.com/shani8dev/shani-install-media) | ISO/image build pipeline |
| [shani-pkgbuilds](https://github.com/shani8dev/shani-pkgbuilds) | Package build scripts |
| [shani-keyring](https://github.com/shani8dev/shani-keyring) | Pacman trust root |
| [shani-repo](https://github.com/shani8dev/shani-repo) | Published package repository |
| [shani-settings](https://github.com/shani8dev/shani-settings) | Filesystem overlay |
| [os-installer-config](https://github.com/shani8dev/os-installer-config) | Installer scripts |
| [shani-website](https://github.com/shani8dev/shani-website) | Marketing site |
| [shani-docs](https://github.com/shani8dev/shani-docs) | Documentation (this site) |
| [shani-wiki](https://github.com/shani8dev/shani-wiki) | Technical wiki |
| [shani-blog](https://github.com/shani8dev/shani-blog) | Engineering blog |

## See Also

- [Troubleshooting](troubleshooting) and [FAQ](faq)
- [shani.dev](https://shani.dev) — downloads and an introduction
- [Release notes and guides](https://blog.shani.dev) on the blog
