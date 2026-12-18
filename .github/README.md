# 🏠 boldandbrad's humble dotfiles

![screenshot](./assets/desktop_2026-12-16.png)

---

## 🗝️ Welcome `$HOME`

[🏗️ Foundation](#foundation) | [📐 Layout](#layout) | [🛋️ Furniture](#furniture)
| [📦 Unpack](#unpack) | [🛠️ Maintain](#maintain) |
[💡 Inspiration](#inspiration)

---

<a id="foundation"></a>

## 🏗️ Foundation

This repository contains the blueprint for my digital home. These dotfiles allow
me to easily move into and maintain new workstations by automatically furnishing
them with the appliances and tools I use every day.

Rather than integrate and customize every new shiny tool that comes out, I
prefer to keep my setup lean, practical, and rooted in principle.

A lot of what is here was [inspired](#inspiration) by others. Like many of them,
I have made this repo public to serve as an open house for those on a similar
journey. Feel free to take a look around and copy what you like. However,
[I do not recommend forking](https://github.com/lissy93/dotfiles?tab=readme-ov-file#so-copy-paste-right)
because my setup is both custom and highly
[volatile](https://github.com/boldandbrad/dotfiles/commits/main/).

---

<a id="layout"></a>

## 📐 Layout

To keep things tidy, the floor plan is made up of three rooms:

- 💾 [backup](../backup/README.md) - Static assets and configs that require
  manual setup
- 🗄️ [bin](../bin/README.md) - Small, custom executables to be appended to
  `PATH`
- 🎨 [config](../config/README.md) - Configs to be symlinked into place

---

<a id="furniture"></a>

## 🛋️ Furniture

My preferred fixtures at a glance:

| Operating System        | ![macOS](https://img.shields.io/badge/macOS-_?logo=apple&logoColor=white&color=%23000000)                                                                                                                                                                                                                                                                                                                                                              |
| :---------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Package Manager         | ![homebrew](https://img.shields.io/badge/Homebrew-_?logo=homebrew&logoColor=black&color=%23FBB040)                                                                                                                                                                                                                                                                                                                                                     |
| Dotfile Manager         | ![slinky](https://img.shields.io/badge/🌀_slinky-_?color=grey)                                                                                                                                                                                                                                                                                                                                                                                         |
| Web Browser             | ![duckduckgo](https://img.shields.io/badge/DuckDuckGo-_?logoColor=white&logo=duckduckgo&color=%23DE5833)                                                                                                                                                                                                                                                                                                                                               |
| Password Manager        | ![bitwarden](https://img.shields.io/badge/Bitwarden-_?logo=bitwarden&color=%23175DDC)                                                                                                                                                                                                                                                                                                                                                                  |
| Music Player            | ![tidal](https://img.shields.io/badge/Tidal-_?logo=tidal&color=%23000000) ![cliamp](https://img.shields.io/badge/cliamp-_?color=%233bf6a1)                                                                                                                                                                                                                                                                                                             |
| Note Manager            | ![obsidian](https://img.shields.io/badge/Obsidian-_?logo=obsidian&color=%237C3AED)                                                                                                                                                                                                                                                                                                                                                                     |
| Terminal Emulator & Mux | ![ghostty](https://img.shields.io/badge/Ghostty-_?logo=ghostty&color=%233551f3)                                                                                                                                                                                                                                                                                                                                                                        |
| Shell                   | ![fish](https://img.shields.io/badge/fish-_?color=%2334C534) ![starship](https://img.shields.io/badge/Starship-_?logo=starship&color=%23DD0B78)                                                                                                                                                                                                                    |
| Editor                  | ![neovim](https://img.shields.io/badge/Neovim-_?logo=neovim&logoColor=white&color=%2357A143)                                                                                                                                                                                                                                                                                                                                                           |
| Version Control System  | ![git](https://img.shields.io/badge/git-_?logo=git&color=%23f1f0e9) ![lazygit](https://img.shields.io/badge/Lazygit-_?color=%23303030)                                                                                                                                                                                                                                                                                                                 |
| Typeface                | Roboto Mono                                                                                                                                                                                                                                                                                                                                                                                            |
| Colorscheme             | ![catppuccin-mocha](https://img.shields.io/badge/Catppuccin-Mocha-_?logoColor=%23cba6f7&labelColor=%23b4befe&color=%231e1e2e)                                                                                                                                                                                                                                                                                                                          |
| Programming Languages   | ![golang](https://img.shields.io/badge/Go-_?logo=go&logoColor=white&color=%2300ADD8)  |

For the complete list of packages and apps that get installed, see the
[Brewfile](../backup/mac/Brewfile).

---

<a id="unpack"></a>

## 📦 Unpack

Unpacking is the hardest part of any move. Luckily, these dotfiles come with a
builtin moving crew! The [`unpack.sh`](../unpack.sh) script explains what it
will do, prompts for confirmation before each step, and can be safely re-run to
tidy the house before having company.

In brief, unpacking...

- ✅ Verifies system compatibility
- 🔄 Checks for system updates
- ⬇️ Installs (or updates) packages and apps
- 🔗 Symlinks configs
- ⚙️ Applies system settings

> [!WARNING]
> Before unpacking, review the repo [layout](#layout) and backup any
> pre-existing configs.

Clone this repo and run [`unpack.sh`](../unpack.sh):

```sh
git clone https://github.com/boldandbrad/dotfiles.git ~/Dotfiles
cd ~/Dotfiles && ./unpack.sh
```

### Manual steps

Change the default shell to fish (optional):

1. Check that fish is installed: `which fish`
2. Add fish to the macOS allowed shell list: `echo $(which fish) | sudo tee -a /etc/shells`
3. Change the default user shell: `chsh -s $(which fish)`
4. Restart terminal session

Make neovim (launched in Ghostty) the default application for text files (optional):

1. Build and place NeovimLauncher application in /Applications: `bldnvim`
2. Register NeovimLauncher as a default application: `chedit`
3. Relaunch Finder: `killall Finder`

> First launch will prompt to allow NeovimLauncher to control Ghostty. If you
> deny or rebuild the app and don't get reprompted: `tccutil reset AppleEvents com.boldandbrad.NeovimLauncher`
> Uninstall: `chedit /System/Applications/TextEdit.app`

---

<a id="maintain"></a>

## 🛠️ Maintain

To make system maintanence simpler after unpacking, a handful of convenient cli
tools are provided. See [bin](../bin/README.md) for more details.

| Command  | Description                               |
| :------- | :---------------------------------------- |
| `mac`    | Install dependencies and view system info |
| `slinky` | Manage dotfile symlinks                   |
| `tidyup` | Remove unwanted files and directories     |

---

<a id="inspiration"></a>

## 📚 Learnings

Some quick backstory...

I got my first personal laptop in 2013: a beefy mid-2012 13-inch MacBook Pro
that carried me through college and beyond. To that point the only computers I
had ever used were the Windows XP/Vista/7 desktops available to me at home and
at school. When I finally got the MacBook, OSX opened my eyes to a world of
personal computing I hardly knew existed. Studying computer science at university
only grew my appreciation for
grew to appreciate more and more how linux-adjacent (or perhaps
Windows averse) it was.

While I'm far from an apple shill, all these years later I still enjoy prefer
working on macOS. However, over that time my workflow
preferences have evolved violently. If one thing has been consistent, its that I
love tinkering and customizing.

**ERA 1** - Hello world

For several years I relied mostly on trackpad gestures to swipe between several
full-screened app windows as a basic window management system. It was simple and
it worked. At some point I learned of the `Opt+Arrow` keyboard shortcuts and
began favoring them over the trackpad.

Manually tweaking (and breaking) configurations with the safety off, installing all kinds of custom apps and tools from the internet. Absolute chaos.

Mosty python and java development. Safari / Firefox. Native terminal.

Eclipse/Jet Brains IDEs/ATOM. Spotify. MS Office.

Odd balls: Tether? Flux. Geek Tool

**ERA 2** - Trying things out

Learned about Homebrew. Hyper Term. Rectangle/Magnet / Alfred / Bartender / Rocket Emoji picker / VS Code / AltTab. Amphetamine. AppCleaner
Dvorak?

Google Docs/Sheets.
Mostly python development. Vivaldi browser. Bear. Cheatsheet. iStatMenus


**ERA 3** - Dotfiles repo, Neovim, Catppuccin!

Dotfile era with dotbot. Raycast, zshrc, basic git configs, etc. Raycast for app launching and app switching (no real window management).

Wezterm, a million neovim plugins. Arc browser (RIP)

Re-write in Rust (TM). Cleanshot X. Numi. Glance/Peek.


**ERA 4** - Over-engineering

Raycast + Aerospace + Sketchybar + aliae + ghostty

Brief forray into that tuna launcher. Golang and bash. Duckduckgo browser.

TUIs galore. Vim motions everywhere?

Tidal.

**ERA 5** - Back to the Basics

Good ole (improved) spotlight, `CMD+Tab`, native stage manager, and native tiling shortcuts when needed (since macOS Sequoia). Native menubar.
file over app, minimalism
Obsidian rennasiaance
Simple neovim config with a handful of QoL plugins
Catppuccin but on BLACK.


## 💡 Inspiration

There are plenty of great dotfile repos and machine setup resources out there.
In particular, I took inspiration from these gems:

- [Dotfiles Community 🔗](https://dotfiles.github.io/) - a great collection of
  dotfile resources
- [dotfile repos 🔗](https://github.com/stars/boldandbrad/lists/dotfiles) - my
  favorite github dotfile repositories

### Wallpaper Credits

Many of the wallpaper assets found in this repo have been copied from the
following sources:

- [catppuccin-waves-4k.png](./wallpapers/catppuccin-waves-4k.png) - Credit
  [zhichaoh/catppuccin-wallpapers](https://github.com/zhichaoh/catppuccin-wallpapers/blob/main/waves/cat-waves.png)
- OS Wallpapers. Credit
  [thismoon/catppuccin-wallpapers](https://github.com/thismoon/catppuccin-wallpapers/tree/main/os)

---

<a id="license"></a>

## ⚖️ License

Copyright (c) 2021-present Bradley Wojcik. Released under the MIT License. See
[LICENSE](../LICENSE) for details.
