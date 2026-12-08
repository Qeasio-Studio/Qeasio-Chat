# Qeasio Chat

**A native WhatsApp desktop client for Windows and Linux, built in Rust.**

Qeasio Chat connects to WhatsApp as a linked device and gives it a real desktop
home: fast native rendering, a conversation-first layout, calls, Status,
stickers, media, search, backups, and multiple account profiles - without a
browser engine or an Electron runtime.

> **Source code:** The application source is not public yet. It will be
> published soon.

[![Latest release](https://img.shields.io/github/v/release/Qeasio-Studio/Qeasio-Chat?style=flat-square&label=latest)](https://github.com/Qeasio-Studio/Qeasio-Chat/releases/latest)
[![Platforms](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-lightgrey?style=flat-square)](#requirements)
[![Built with Rust + Iced](https://img.shields.io/badge/built%20with-Rust%20%2B%20Iced-black?style=flat-square)](https://github.com/iced-rs/iced)

<p align="center">
  <img src="assets/qeasio-chat.png" width="860" alt="Qeasio Chat showing the conversation list and an open chat">
</p>

## Why Qeasio Chat

- **Native and light.** The interface is written in Rust with Iced and renders
  through the GPU, with a software fallback. No browser tab, no web runtime.
- **Local-first.** Chats and media live in a folder you own, with local backups,
  readable transcripts, and private file permissions.
- **Desktop-grade.** Voice and video calls, Status, stickers, view-once media,
  drag-and-drop attachments, search, pins, drafts, saved messages, app lock, and
  per-account profiles.
- **At home on both systems.** Windows installer and portable app; Linux
  AppImage or bare binary, with a tray icon, KDE Dolphin integration, taskbar
  unread badge, and PipeWire screen sharing.

## Comparison

Recorded on the same Windows machine, with the same workload: WhatsApp running
in its web runtime next to Qeasio Chat.

| WhatsApp | Qeasio Chat |
| --- | --- |
| ![WhatsApp memory usage](assets/whatsapp-memory.gif) | ![Qeasio Chat memory usage](assets/qeasio-memory.gif) |

**[Watch the full comparison video (3:33)](https://github.com/Qeasio-Studio/Qeasio-Chat/releases/download/v1.1.13/Qeasio-Chat-Comparison.mp4)**

| | Qeasio Chat | WhatsApp in a web runtime |
| --- | --- | --- |
| Interface | Native desktop UI in Rust + Iced | Web UI inside a browser or WebView |
| Runtime | One native process | Browser engine plus its helper processes |
| Memory footprint | Designed to stay small | Driven by the browser engine |
| Local storage | A plain folder you choose | Managed by the browser or app |
| Local backup | Database snapshot, transcripts, cached media | WhatsApp-managed export or backup |
| Multiple accounts | Built-in profiles | One session per browser profile |
| Desktop integration | Tray, taskbar unread badge (KDE), "Send with Qeasio Chat", window and display sharing | Limited to what the browser allows |

## Download

Get every package from the **[latest release](https://github.com/Qeasio-Studio/Qeasio-Chat/releases/latest)**.

| Platform | Package | Notes |
| --- | --- | --- |
| Windows 10/11 (x64) | `Qeasio-Chat-<version>-windows-x86_64-setup.exe` | Per-user installer, no administrator rights |
| Linux (x64) | `Qeasio-Chat-<version>-x86_64.AppImage` | No installation, updates itself |
| Linux (x64) | `Qeasio-Chat-<version>-linux-x86_64` | Bare binary for manual installation, updates in place |

## Install

### Windows

1. Download and run the setup executable.
2. Open Qeasio Chat and scan the QR code with WhatsApp on your phone
   (**Settings -> Linked devices -> Link a device**).

### Linux

AppImage:

```sh
chmod +x Qeasio-Chat-*-x86_64.AppImage
./Qeasio-Chat-*-x86_64.AppImage
```

Bare binary:

```sh
install -Dm755 Qeasio-Chat-*-linux-x86_64 ~/.local/bin/qeasio
~/.local/bin/qeasio
```

On first launch, scan the QR code with WhatsApp on your phone
(**Settings -> Linked devices -> Link a device**).

## Updates

Open **Settings -> Updates** inside the app. Windows installs, and the AppImage
and Linux binary update themselves in place. Installs older than 1.1.11 need a
single manual update from the releases page first.

## Requirements

- **Windows:** Windows 10 or 11, 64-bit.
- **Linux:** x86_64 with glibc 2.35 or newer (Ubuntu 22.04+, Debian 12+,
  Fedora 36+, Arch), X11 or Wayland, and GStreamer for video playback.
- **Phone:** WhatsApp installed and linked to the same account.

## Where your data lives

By default Qeasio Chat uses `%LOCALAPPDATA%\qeasio` on Windows and
`~/.local/share/qeasio` on Linux. Chats, media, and preferences stay there, and
you can move the folder from **Settings -> Storage**. There is no Qeasio cloud
account, and local backups and transcripts can be made from the same settings
page.

## About

Qeasio Chat is made by [Qeasio Studio](https://github.com/Qeasio-Studio). The
application source is not public yet and will be published soon; this repository
is the public download and release-notes channel. Qeasio Chat is MIT licensed.

## Disclaimer

Qeasio Chat is an independent, unofficial client. It is **not affiliated with,
endorsed by, sponsored by, or connected to WhatsApp, Meta, or Microsoft**.
WhatsApp is a trademark of Meta Platforms, Inc. All other names and marks belong
to their respective owners.

Use Qeasio Chat at your own risk. It relies on WhatsApp's linked-device
protocol, which can change at any time, and it is provided without warranty
under the MIT license. Keep WhatsApp available on your phone for linking, and
keep your own backups of anything important.
