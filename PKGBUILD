# Maintainer: Berk Küçük <dev.berkkucukk@gmail.com>
#
# maze-meta — the single source of truth for "what is a Maze Linux system".
#
# Three pure metapackages, no files in any of them:
#
#   maze-meta         the system itself: boot chain, snapshots, hardening,
#                     desktop configuration, terminal, recovery kernel. It also
#                     depends on `maze-apps`.
#   maze-apps         every default Maze application (hard dependencies).
#   maze-apps-custom  stands in for maze-apps (provides + conflicts) but only
#                     lists the applications as OPTIONAL. Installing it removes
#                     nothing; it makes every application removable on its own.
#
# Why maze-apps-custom exists: with only hard dependencies, pacman refuses to
# remove a single application, and the one way out was to remove maze-meta —
# which took the desktop with it (-Rns) and ended the delivery of new defaults.
# The applications stay optional dependencies there, so pacman does not report
# them as orphans and an orphan clean-up leaves them alone.
#
# Why it exists — pushing new defaults to ALREADY-INSTALLED systems:
#   `pacman -Syu` only updates installed packages and pulls their NEW deps. A
#   brand-new standalone package is never auto-installed. So to add a package to
#   every existing Maze machine, add it to `depends` of maze-meta (system) or to
#   `_apps` (application) below and bump pkgrel: on the next `pacman -Syu` the
#   metapackage updates and pacman installs the new dependency automatically.
#   A machine on maze-apps-custom chose its own set and is not given new apps.
#   Publish the new package BEFORE this one (`maze-publish add` checks it).
#
# Delivery:
#   * New ISOs: list `maze-meta` in packages.x86_64 (it pulls the rest).
#   * Existing systems: every ISO since September 2026 ships maze-meta. A machine
#     without it (older, or removed by hand) is not reached by an update;
#     maze-doctor reports that and names the command: pacman -S maze-meta
#
# NOTE: maze-installer is intentionally NOT listed — it is the live-ISO-only
# Calamares installer and must never land on an installed desktop.

pkgbase=maze-meta
pkgname=('maze-meta' 'maze-apps' 'maze-apps-custom')
pkgver=1.14.0
pkgrel=1
arch=('any')
url="https://mazelinux.com.tr"
license=('GPL-3.0-only')
source=()

# The default applications. One list for both maze-apps and maze-apps-custom, so
# the two can never disagree.
_apps=(
  'maze-guard'        # network security monitor (MITM / MAC / firewall)
  'entropy-shield'
  'qlam'
  'hazedrop'
  'haze'
  'maze-ai'           # local models via Ollama — nothing leaves the machine
  'maze-connect'
  'maze-cloak'
  # The app store: browses [mazelinux] and runs installs in a terminal behind
  # `sudo -k`, so it holds no privilege of its own. Its user timer checks for
  # Maze app updates every 6 hours — one ~15 KiB fetch from the Maze repo,
  # nothing else leaves the machine — and can be switched off in the app.
  'maze-store'
  # The official donation addresses, always one click away in the menu. Shows
  # an address only after gpgv has verified the signed list against the Maze
  # package key; it touches the network only when the user asks it to check
  # for new addresses. No service, no timer, no privilege.
  'maze-donate'
  # Separate encrypted spaces for files and folders, on gocryptfs through FUSE
  # as the user — no root, no network. Its only background piece is a user
  # service that does nothing until logout, then locks every open capsule.
  'maze-capsule'
  # Password manager: a Bitwarden-compatible CLIENT for the user's own
  # Vaultwarden (or a vault kept only on this computer). Everything is
  # encrypted locally before it goes anywhere; it contacts only the server
  # the user signs in to. No service, no timer, no telemetry.
  'maze-vault'
  # Metadata cleaner: shows what photos and documents reveal (GPS position,
  # name, device serial) and removes it with mat2, which it pulls in. Writes a
  # cleaned copy by default; replacing sends originals to the Trash. No root,
  # no service, no network.
  'maze-scrub'
  # Opens a suspicious file in a sealed box: a copy, with the usual app, in an
  # unprivileged bubblewrap sandbox with no network, no real home and no
  # D-Bus; deleted when the app closes. No root, no service.
  'maze-glovebox'
  # AI Usage widget: plan limits for coding agents (Claude Code / Desktop,
  # Codex, Gemini CLI, Copilot, OpenCode). INSTALLED, but deliberately NOT
  # placed on the panel by maze-plasma-config: most Maze users are not
  # developers, so it only appears in "Add Widgets…" for those who want it.
  # It contacts a provider only through that tool's own existing login; with
  # nothing signed in it reads local files and stays offline.
  'plasma6-applets-ai-usage'
  # NOT listed, on purpose: linux-chan-ai and sentinai.
  #
  # Both talk to Google Gemini. Linux Chan has no offline mode at all, and it
  # reads files and screenshots for you — everything it sees goes to Google.
  # SentinAI now prefers a local Ollama backend, but the cloud path is still
  # there, and its PassGen/OSINT tooling is aimed at authorised penetration
  # testing rather than at the everyday desktop this metapackage defines.
  #
  # A distribution whose promise is that nothing leaves the machine by default
  # cannot install either of them without being asked. They stay in the
  # [mazelinux] repo and remain one `pacman -S` away for anyone who wants them.
  # Both now show a notice the first time the cloud backend is used.
  # ── Gaming ─────────────────────────────────────────────────────────────
  # Fast Steam shader pre-compilation, bigger shader caches, GameMode with a
  # sched_ext gaming scheduler, ntsync, MangoHud, gamescope. No global security
  # relaxation: anything that trades security for speed is scoped to a running
  # game. Does NOT pull in Steam itself (not preinstalled: `pacman -S steam`).
  'maze-gaming'
  # ── Curated third-party security tooling ───────────────────────────────
  'firejail'          # application sandbox
  # NOT listed: said360. It is a decorative Plasma widget, not a security
  # tool, and not part of the default Maze desktop. It stays in [mazelinux]
  # for anyone who installs it by hand; dropping it here leaves it on machines
  # that already have it (it simply becomes an orphan dependency).
)

package_maze-meta() {
  pkgdesc="Maze Linux metapackage — the Maze system set (boot chain, snapshots, hardening, desktop) and the default apps"
  depends=(
    # ── Maze configuration & branding ──────────────────────────────────────
    'maze-branding'
    'maze-hardening'
    'maze-plasma-config'
    # Listed here ON PURPOSE. This is the one subsystem whose failure mode is
    # "the machine does not boot", and a maze-meta dependency is what gives
    # ALREADY-INSTALLED machines an update path for it (they were shipped the
    # same scripts as unowned files by the installer; the package takes over).
    'maze-secureboot'
    # Automatic btrfs snapshots around every pacman transaction. Covers the half
    # maze-secureboot does not: a bad library or a half-applied upgrade leaves a
    # running system unusable without ever touching the boot chain.
    'maze-snapshots'
    'maze-tools'
    'mazelinux-keyring'
    # The default terminal (QTerminal fork): paste guard, Tor and incognito
    # tabs, OLED window. maze-plasma-config >= 1.2.6 makes it the terminal
    # Dolphin, KRunner and Ctrl+Alt+T open; Konsole stays installed.
    'maze-terminal'
    # ── Recovery kernel ────────────────────────────────────────────────────
    # A SECOND, independent kernel, kept permanently. With one kernel installed, a
    # bad update is a live-USB recovery; with two, the previous known-good image is
    # already built and signed on the ESP. maze-sb-sign keeps mainline as the boot
    # default (it picks the highest version) and leaves every installed kernel's
    # UKI in place, so this costs one extra image on the ESP and nothing else.
    # No -headers here any more. NVIDIA comes prebuilt from Arch (nvidia-open /
    # nvidia-open-lts) — maze-gpu-driver installs headers itself on the DKMS path
    # it still uses for non-Arch kernels — and the installer keeps
    # broadcom-wl-dkms, marking both header packages explicit, only on machines
    # with Broadcom wireless. Depending on them here made every machine download
    # and keep ~60 MB of LTS headers per kernel update for nothing.
    'linux-lts'
    # ── Desktop settings ───────────────────────────────────────────────────
    # The "Boot Splash Screen" page in KDE System Settings, where the user picks
    # one of the Maze boot animations (maze-branding). On its own its choice would
    # never reach the boot image; maze-secureboot's maze-splash-sync.path rebuilds
    # the UKI when the setting changes.
    'plymouth-kcm'
    # ── Updates ────────────────────────────────────────────────────────────
    # paru, from [mazelinux]. Maze's own update instructions (the installer's
    # summary, maze-doctor) say `paru -Syu`, because several default desktop
    # apps come from the AUR and pacman alone never updates them. A machine
    # without paru cannot follow that — and machines installed from ISOs that
    # predate paru being in the repo may not have it. As a dependency here every
    # Maze machine gets it, and gets it updated by pacman from now on.
    'paru'
    # ── Default applications ───────────────────────────────────────────────
    # Provided by maze-apps (everything) or maze-apps-custom (the user's choice).
    # Unversioned on purpose: either one must satisfy it.
    'maze-apps'
  )
}

package_maze-apps() {
  pkgdesc="Maze Linux metapackage — every default Maze application"
  depends=("${_apps[@]}")
}

package_maze-apps-custom() {
  pkgdesc="Replaces maze-apps when you want to remove default Maze applications one by one"
  provides=("maze-apps=${pkgver}")
  conflicts=('maze-apps')
  optdepends=("${_apps[@]/%/: default Maze application}")
}
