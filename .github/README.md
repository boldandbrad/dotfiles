# boldandbrad's humble dotfiles

![screenshot](./assets/desktop_2026-12-16.png)

---

## Welcome `$HOME`

[Foundation](#foundation) | [Layout](#layout) | [Furniture](#furniture)
| [Unpack](#unpack) | [Maintain](#maintain) | [Inspiration](#inspiration)

---

## Foundation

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

## Layout

To keep things tidy, the floor plan is made up of three rooms:

- [backup](../backup/README.md) - Static assets requiring manual setup
- [bin](../bin/README.md) - Small, custom executables to be appended to `PATH`
- [config](../config/README.md) - Configs to be symlinked into place

---

## Furniture

My preferred fixtures. For the complete list see my
[Brewfile](../backup/mac/Brewfile).

| Function                | Preferred Solution                                  | Rationale                     |
| :---------------------- | :-------------------------------------------------- | :---------------------------- |
| Operating System        | macOS                                               | The hardware                  |
| Package Manager         | Homebrew                                            | macOS lacks one               |
| Window Manager          | Stage Manager paired with native tiling shortcuts   | Does the 80% that matters     |
| Dotfile Manager         | slinky                                              | Simple and I built it         |
| Web Browser             | Duckduckgo                                          | I like the search engine      |
| Password Manager        | Bitwarden                                           | I don't trust the other ones  |
| Music Player            | cliamp, with Tidal as backup                        | Trying to own my music again  |
| Note Manager            | Obsidian                                            | It runs my life               |
| Terminal Emulator & Mux | Ghostty                                             | Simple and elegant            |
| Shell                   | fish                                                | Friendly and interactive      |
| Shell Prompt Engine     | Starship                                            | Consistency across shells     |
| Editor                  | Neovim                                              | Can't be bothered to emacs    |
| Version Control System  | Git via lazygit                                     | De-facto standards            |
| Typeface                | Roboto Mono                                         | Timeless                      |
| Colorscheme             | Catppuccin Mocha on black                           | I like pastel colors          |
| Programming Languages   | Golang and Bun                                      | I don't like rust or node     |

---

## Unpack

Unpacking is the hardest part of any move. Luckily, these dotfiles come with a
builtin moving crew! The [`unpack.sh`](../unpack.sh) script explains itself,
prompts for confirmation before each step, and can be safely re-run to
tidy the house before having company.

In brief, unpacking...

- Verifies system compatibility
- Installs (or updates) packages and apps
- Symlinks configs
- Applies system settings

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

## Maintain

To make system maintenance simpler after unpacking, a handful of convenient cli
tools are provided. See [bin](../bin/README.md) for more details.

| Command  | Description                               |
| :------- | :---------------------------------------- |
| `mac`    | Install dependencies and view system info |
| `slinky` | Manage dotfile symlinks                   |
| `tidyup` | Remove unwanted files and directories     |

---

## Inspiration

There are plenty of great dotfile repos and machine setup resources out there.
In particular, I took inspiration from these gems:

- [Dotfiles Community](https://dotfiles.github.io/) - a great collection of
  dotfile resources
- [dotfile repos](https://github.com/stars/boldandbrad/lists/dotfiles) - my
  favorite github dotfile repositories

### Wallpaper Credits

Many of the wallpaper assets found in this repo have been copied from the
following sources:

- [catppuccin-waves-4k.png](./wallpapers/catppuccin-waves-4k.png) - Credit
  [zhichaoh/catppuccin-wallpapers](https://github.com/zhichaoh/catppuccin-wallpapers/blob/main/waves/cat-waves.png)
- OS Wallpapers. Credit
  [thismoon/catppuccin-wallpapers](https://github.com/thismoon/catppuccin-wallpapers/tree/main/os)

---

## License

Copyright (c) 2021-present Bradley Wojcik. Released under the MIT License. See
[LICENSE](../LICENSE) for details.
