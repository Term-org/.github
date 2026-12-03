# Term-org

A terminal for Android, built from scratch, with its own package manager and its own package
repositories. It does not use Termux code and it does not use Termux packages.

> Early development. Expect rough edges, and check the issues of a repository before you rely on it.

## The apps

**TermOne**, **TermTwo**, **TermThree** and **TermFour** are one codebase installed under four
package names, so they can live side by side, each with its own home folder and its own packages.

- A terminal emulator with VT and xterm sequences, sixel and iTerm2 images, OSC 52 clipboard and
  OSC 8 links
- Sessions as tabs on top, and split panes (up to four) with draggable dividers
- Extra keys, volume keys as Ctrl and Alt, pinch to zoom, search in the scrollback
- A keyboard with a clipboard history, and color themes
- A built-in VNC viewer
- Your files in the Android Files app, and commands that other apps can send (off by default)
- Shizuku support through the TermAPI plugin

## Packages

The apps bring `tn`, the package manager. On the first start it installs the base system from the
TP repository, so there is nothing to unpack by hand.

    tn gp:update                 refresh the package lists
    tn bash:install              install a package
    tn "curl;wget:install"       install several packages (quote the semicolon)
    tn <text>:search             search names and descriptions
    tn gp:upgrade                update everything
    tn doctor                    check the installation

Packages are `.deb` files that are built with the Android NDK for the prefix of each app. The
repository lists are signed with Ed25519, and `tn` checks the signature and the SHA-256 of every
package before it installs anything.

## Repositories

| Repository | What it is |
| --- | --- |
| [TermApp](https://github.com/Term-org/TermApp) | The apps: TermOne, TermTwo, TermThree and TermFour |
| [TP](https://github.com/Term-org/TP) | Term Packages: the build system and the main repository, for system software and for packages of organizations and maintainers that many people depend on |
| [TCP](https://github.com/Term-org/TCP) | Term Community Packages: a separate repository for packages by anyone, including people nobody knows yet |
| [TermAPI](https://github.com/Term-org/TermAPI) | Plugin app: Shizuku and commands that need more rights |
| [TermWidget](https://github.com/Term-org/TermWidget) | Home screen widget, shortcuts and scripts that start with the phone |
| [TermStyle](https://github.com/Term-org/TermStyle) | Colors and fonts |
| [TermWeb](https://github.com/Term-org/TermWeb) | The website and the documentation |

## How it fits together

    recipes (TP) --NDK--> .deb packages --> signed repository on GitHub Pages
                                                        |
    TermApp --> tn --- checks the signature and the checksums --- downloads --> your prefix

Releases of the apps are built by CI from a tag, signed, and published in the Releases tab of
TermApp. The version number comes from the tag.

## Contributing

Open an issue in the repository the problem belongs to. A new package for the core system goes to
TP; a package from the community goes to TCP. Every repository describes how to build it and how
to send a change.

## Security

Please report a vulnerability in private, with the private vulnerability reporting of the
repository concerned (its Security tab), and not in a public issue.

## Languages

Kotlin and C for the apps, Rust for `tn` and the other command line tools, and shell for the
build scripts.

Each repository states its own license.