# maze-meta

The Maze Linux metapackages. They ship no files, they only pull in packages, so
a single `pacman -Syu` brings every Maze machine to the current default set.

| Package | What it pulls in |
|---|---|
| `maze-meta` | The system: branding, desktop configuration, hardening, the Secure Boot and snapshot machinery, the terminal, `paru`, the recovery kernel (`linux-lts`) — and `maze-apps` |
| `maze-apps` | Every default Maze application, the gaming defaults and firejail |
| `maze-apps-custom` | Nothing. It takes the place of `maze-apps`, so applications can be removed one by one |

## Removing a default application

Maze Store does this for you. By hand:

```bash
sudo pacman -S maze-apps-custom     # answer "y" when asked to replace maze-apps
sudo pacman -Rns maze-ai            # now any default application can go
```

The first command removes no application. From then on the machine keeps its own
selection: new default applications are not installed automatically. To go back
to the full set:

```bash
sudo pacman -S maze-apps
```

## Changing the default set

Add a system package to `depends` of `maze-meta`, or an application to `_apps`,
and bump `pkgrel`. Publish every package it depends on to `[mazelinux]`
**before** publishing a new `maze-meta`; otherwise `pacman -Syu` stops on every
existing machine.

## Installation

Every Maze Linux system already has it. If it was removed:

```bash
sudo pacman -S maze-meta
```

It is built around Maze's own system layout: it brings its own boot chain, SSH,
sudo and kernel settings. **Installing it on another distribution is not
supported.** The applications can be installed there one by one; see their own
pages.

## Removing the metapackage

```bash
sudo pacman -R maze-meta
```

Use `-R`, **not** `-Rns`: with `-s` pacman also removes what the metapackage
brought in, which is the Maze desktop itself. Without `maze-meta` the machine no
longer receives new default packages.

### Build from source

```bash
sudo pacman -S --needed base-devel git
git clone https://github.com/berk-kucuk/maze-meta.git
cd maze-meta
makepkg -si
```

## License

Copyright © 2026 Berk Küçük

Released under the GNU General Public License v3.0 — see [LICENSE](LICENSE).
