# boldandbrad's humble dotfiles

![screenshot](./docs/assets/desktop_2026-12-18.png)

---

## Welcome `$HOME`

[Foundation](#foundation) | [Layout](#layout) | [Furniture](#furniture) |
[Unpack](#unpack) | [Maintain](#maintain) | [Inspiration](#inspiration)

---

## Foundation

This repository is the blueprint for my digital home. It affords me the ability
to easily reproduce my environment should I ever need to reset or replace my
workstation.

My goal is for everything contained here to be intentional. I have spent more
than enough time over-engineering my digital world to recognize the benefits of
a system with a simple mental model. These days, my primary focus is on
adopting idiomatic ways of working with a handful of proven tools.

Much of what's here was [inspired](#inspiration) by others. And like many of
them, I have made this repo an open house for anyone on a similar journey. Feel
free to take a look around and copy what you like. However,
[I do not recommend forking](https://github.com/lissy93/dotfiles?tab=readme-ov-file#so-copy-paste-right).

---

## Architecture

### Symlink Configs

[Symlinking dotfiles is imperfect](https://dotfiles.pro/blog/role-vs-symlink),
but for a relatively small number of configuration files that are primarily
updated by the user rather than the tool, they can work well enough. Besides,
I'd argue a tool should only update its config at the user's request or when
migrating to a new version - changes the user would likely want to commit
anyway. State should be maintained elsewhere.

In my case the tradeoffs of symlinks are worth it because I rarely work outside
of macOS, and [I built a simple tool](https://github.com/boldandbrad/slinky)
that takes the pain out of managing broken or dangling links.

### Enforce Base Directories

While macOS does not natively follow or enforce the
[XDG Base Directory Specification](https://specifications.freedesktop.org/basedir/latest/index.html),
*most* modern *nix tools do.

To keep `$HOME` free of clutter, XDG environment variables are set during shell
startup and most configs are symlinked into `$XDG_CONFIG_HOME`.

---

## Layout

To keep things tidy, the floor plan is divided into four rooms:

- `backup`: Static assets used by scripts or requiring manual setup
- `bin`: Scripts to be appended to `$PATH` during shell startup
- `config`: Configs to be symlinked into place by slinky
- `docs`: Supporting documentation and screenshots

---

## Furniture

Notable fixtures and appliances. For the complete list, see my
[Brewfile](./Brewfile).

| Function                | Preferred Solution                                  | Rationale                     |
| :---------------------- | :-------------------------------------------------- | :---------------------------- |
| Operating System        | macOS                                               | The hardware                  |
| Package Manager         | Homebrew                                            | macOS lacks one               |
| Window Manager          | Stage Manager paired with native tiling shortcuts   | Does the 80% that matters     |
| Dotfile Manager         | slinky                                              | Simple and I built it         |
| Web Browser             | Duckduckgo                                          | I like the search engine      |
| Password Manager        | Bitwarden                                           | I don't trust the other ones  |
| Music Player            | cliamp, with Tidal plugin as backup                 | Trying to own my music again  |
| Note Manager            | Obsidian                                            | It runs my life               |
| Terminal Emulator & Mux | Ghostty                                             | Simple and elegant            |
| Shell                   | fish for interactive, bash for scripting            | Best of both worlds           |
| Shell Prompt Engine     | Starship                                            | Consistency across shells     |
| Editor                  | Neovim                                              | Can't be bothered to emacs    |
| Version Control System  | Git via lazygit                                     | De-facto standards            |
| Typeface                | Roboto Mono                                         | Timeless                      |
| Colorscheme             | Catppuccin Mocha on black                           | I like pastels, and my eyes   |
| Programming Languages   | Golang and Bun                                      | I don't like rust or node     |

---

## Unpack

Unpacking is the hardest part of any move. Luckily, these dotfiles ship with a
moving crew! The [`unpack`](./bin/unpack) script explains itself, prompts for
confirmation before each step, and can be safely re-run to tidy the house before
having company.

Unpacking...

1. Installs (or updates) dependencies listed in [Brewfile](./Brewfile)
2. Symlinks configs tracked by [slinky](./slinky.psv)
3. Applies system settings

> WARNING: Before unpacking, review the repo [layout](#layout) and backup any
> pre-existing configs.

Clone this repo and run [`unpack`](./bin/unpack):

```sh
git clone https://github.com/boldandbrad/dotfiles.git ~/Dotfiles
cd ~/Dotfiles && ./bin/unpack all
```

> NOTE: Rebooting may be necessary for all changes to take effect.

### Manual steps

Change the default shell to fish (optional):

1. Check that fish is installed: `which fish`
2. Add fish to the macOS allowed shell list: `echo $(which fish) | sudo tee -a /etc/shells`
3. Change the default user shell: `chsh -s $(which fish)`
4. Restart terminal session

Make neovim (launched in Ghostty) the default application for text files
(optional):

1. Build and place NeovimLauncher application in /Applications: `bldnvim`
2. Register NeovimLauncher as a default application: `chedit`
3. Relaunch Finder: `killall Finder`

> NOTE: First launch will prompt to allow NeovimLauncher to control Ghostty. If
> you deny or rebuild the app and don't get reprompted:
> `tccutil reset AppleEvents com.boldandbrad.NeovimLauncher`
> Uninstall: `chedit /System/Applications/TextEdit.app`

---

## Maintain

To make system maintenance simpler after moving in, a handful of tools are
provided for convenience. See [bin](./bin/README.md) for more details.

| Command   | Description                               |
| :-------- | :---------------------------------------- |
| `slinky`  | Manage dotfile symlinks                   |
| `this`    | View system info                          |
| `unpack`  | Install assets in this repo               |
| `update`  | Check for and install macOS updates       |

---

## Inspiration

There is no shortage of great dotfile examples and resources out there. These
are the ones I found most useful:

- [Dotfiles Community](https://dotfiles.github.io/) - a great collection of
  dotfile resources
- [dotfile repos](https://github.com/stars/boldandbrad/lists/dotfiles) - my
  favorite github dotfile repositories

---

## License

Copyright (c) 2021-present Bradley Wojcik. Released under the MIT License. See
[LICENSE](./LICENSE) for details.
