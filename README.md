# Goop

A native NIP-17 client to chat with your clankers (and friends)

Goop is Gigi's fork of [Coop](https://git.reya.info/reya/coop), available for macOS, Windows, and Linux.

[Website](https://goop.dergigi.com/) · [Download the latest release](https://github.com/dergigi/goop/releases/latest) · [User manual](https://dergigi.com/goop/) · [Nostr mirror](https://gitworkshop.dev/npub1dergggklka99wwrs92yz8wdjs952h2ux2ha2ed598ngwu9w7a6fsh9xzpc/relay.ngit.dev/goop).

Goop is designed for people who love the keyboard and would rather reach for a shortcut than a mouse.

### Install with Homebrew (macOS)

```sh
brew install --cask dergigi/tap/goop
```

The [shared Homebrew tap](https://github.com/dergigi/homebrew-tap) supports Apple Silicon and Intel Macs and tracks published stable releases. Current macOS builds are ad-hoc signed and not notarized; installation through Homebrew does not remove macOS's first-launch security checks.

### Install on macOS / Linux

Run as your desktop user (without `sudo`):

```sh
bash <(curl -fsSL https://goop.dergigi.com/install.sh)
```

The installer uses Homebrew on macOS (setting it up if needed), yay or paru on Arch/Omarchy x86_64, and Flatpak on other Linux desktops. It can install missing dependencies with apt, dnf, zypper or pacman. Linux downloads support x86_64 and ARM64 and are checksum-verified. Run it again to update. On immutable distributions, Flatpak and its prerequisites must already be available.

### Install on Windows

Paste into PowerShell:

```powershell
irm https://goop.dergigi.com/install.ps1 | iex
```

Downloads the latest x64 or ARM64 installer, verifies its checksum and opens setup.

### Features

- Encrypted direct and group chats, attachments, and Note to self.
- Search conversations, message contents, and profiles.
- Local voice dictation in 25 languages with Parakeet v3.
- Archive and pin chats, with conversations grouped by date.
- A keyboard-friendly interface with tabs and resizable sidebars.

For setup, everyday use, and keyboard shortcuts, see the [user manual](https://dergigi.com/goop/).

### Versioning and changelog

Goop follows [Semantic Versioning 2.0.0](https://semver.org/) and [Keep a Changelog 1.0.0](https://keepachangelog.com/en/1.0.0/). See [CHANGELOG.md](CHANGELOG.md) for released and upcoming changes, and the [release guide](docs/releasing.md) for compatibility rules and the release process.

Upstream: https://git.reya.info/reya/coop.git

### License

Copyright (C) 2025 Ren Amamiya & other Coop contributors

Copyright (C) 2026 Gigi & other Goop contributors

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program. If not, see https://www.gnu.org/licenses/.
