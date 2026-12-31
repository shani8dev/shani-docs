---
title: The Shani Shell Desktop
section: Your System
order: 5
updated: 2026-12-31
---

# The Shani Shell Desktop

**Shani Shell** is the desktop of the Niri edition, the default edition of Shani OS. It is built on [niri](https://github.com/YaLTeR/niri), which lays windows out side by side in a row you scroll through, and [Quickshell](https://quickshell.org). The bar, the dock, the launcher, Settings, the lock screen and the everyday apps are all part of it.

GNOME, KDE Plasma and COSMIC keep their own desktops; there, the system pages are in [Shani Cassini](cassini).

## Find Anything

Press `Super`+`Space` and type. The launcher finds apps, files, settings, contacts, notes and calendar events, and does sums and conversions. `Super` is the Windows or Command key.

- **Settings** has its own search box: type what you want to change, such as "proxy", "lid" or "wallpaper".
- **Help**, one of the built-in apps, opens this guide on your desktop.
- Ask **Chronoa**, the assistant, in your own words with `Super`+`A`.

## Keys Worth Learning First

| Keys | What it does |
|------|--------------|
| `Super`+`Space` | The launcher |
| `Super`+`O` | Every workspace at once |
| `Alt`+`Tab` | Switch windows |
| `Super`+`E` | Files |
| `Super`+`Enter` | A terminal |
| `Super`+`I` | Settings |
| `Super`+`,` | The sidebar: quick settings and notifications |
| `Super`+`V` | Clipboard history |
| `Super`+`Z` | Arrange the window |
| `Super`+`S` | Lens: read or ask about part of the screen |
| `Super`+`A` | Chronoa |
| `Super`+`L` | Lock |
| `Super`+`Shift`+`/` | All the other shortcuts |

Change any of them in **Settings › Personal › Keyboard & input**.

## Where Things Are in Settings

| You want to | Go to |
|-------------|-------|
| Change the wallpaper, colours, dock or bar | Settings › Personal › Personalisation |
| Arrange screens, or change their size | Settings › Personal › Displays |
| Join Wi-Fi, use a VPN | Settings › Connections › Network |
| Add a printer | Settings › Connections › Printers |
| Choose the default browser or mail app | Settings › Apps & AI › Default apps |
| See who may use the camera or microphone | Settings › Privacy & security › Privacy |
| Update, or go back a version | Settings › System › Updates |
| Free up space | Settings › System › Storage |

The full list of system pages, beside their names in Shani Cassini, is on [Shani Cassini](cassini).

## Built-in Apps

Open any of them from the launcher or with `shani app <name>`. They tile and float like any other window, appear in Alt+Tab, and can be pinned to the dock. Alongside everyday apps (Files, Text Editor, Calendar, Notes, Mail, Photos, Maps, Media Player and more), the shell includes:

- **Contacts** — an address book whose vCard files are the same ones Shani Link reads on your phone; sync them with whatever you already use (vdirsyncer, Nextcloud, iCloud, Dropbox).
- **Disks** — see every disk and its SMART health, and erase, format, encrypt, or write an install stick. Destructive actions ask twice and need administrator approval.
- **Models** — download AI models that run on your machine (Ollama, llama.cpp), see what fits in your RAM, and connect cloud providers (OpenAI, Anthropic, Google Gemini, Groq, OpenRouter; Mistral via OpenRouter) with keys kept in Passwords and Keys.
- **Studio** — describe an app and have Chronoa generate a QML app you can open, run, or delete.
- **Terminal** — an SSH connection manager: saved hosts, keys, tunnels, snippets, and connection testing.
- **Backup** — a timeline of snapshots to restore your home from, in whole or just the paths you pick.
- **Mail** — an IMAP mail reader with folders, a message list, reading, and composing.
- **Feeds** — an RSS/Atom reader with subscriptions, unread counts, and OPML import.
- **Firewall** (in Settings) — firewalld zones, services, and ports, with rich rules for the zone you are using.

## Things Worth Knowing You Can Do

- **Notes** have checklists, attachments (an image on the clipboard becomes a file beside the note), and locked notes sealed with gpg. They live in `Documents/Notes` and can be mirrored to a mounted cloud folder (Nextcloud, Dropbox, a network drive).
- **Calendar** has day and year views, time zones, invitations, and natural-language entry — type "lunch Friday at noon".
- **Text Editor** has multiple cursors, column selection, snippets (type a trigger, press Tab), and TextMate grammars for syntax colouring.
- **Document Viewer** annotates PDFs with seven tools — pen, highlight, line, arrow, box, blur, and text — and can merge, split, and export pages.
- **Clipboard** has one-click transforms (plain text, UPPERCASE, lowercase, Title Case, trim) and optional encrypted history.
- **Screenshots** can be pinned in a window above your work, captured as one tall scrolling image, and annotated natively.
- **Global menu** — the focused app's menu bar appears in the top bar, macOS-style, read over D-Bus and AT-SPI.
- **Windows** — hold the bar's maximize/zoom button for a layout palette, snap windows to screen edges, and see everything at once in the workspace map and ribbon. Hovering a dock tile or a file path shows a preview without opening it.
- **Setup** — first-run setup offers to turn Chronoa on or leave it off.
- **Privacy** — locked notes and clipboard history are encrypted at rest, and Passwords and Keys keeps passkey references (metadata, not the credentials themselves) alongside your GPG keys.

## See Also

- [Shani Shell tour](https://shani.dev/shell/) — the desktop in pictures and short films, and what it does not do yet
- [Accessibility](accessibility) — screen reader, larger text, captions, the magnifier
- [System Updates](../updates/system) — updating and going back
- [Your phone on the desktop](../networking/kdeconnect) — calls, texts and files
- [Shani Shell repository](https://github.com/shani8dev/shani-shell) — the full feature list and the source
