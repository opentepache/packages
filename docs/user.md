# debfactory APT repository

*[Español](usuario.md) · English*

debfactory publishes recent versions of free software (command-line and development tools,
editors, terminals and other applications) that is not up to date in Debian or Ubuntu, packaged
as signed `.deb` files for amd64 and arm64. Every package passed lintian and a real installation
test on each distribution before being published.

The public reference, in English and Spanish, is the repository's home page:
<https://apt.opentepache.org/>, with the command to add it (it detects your release) and a page
per package. This guide documents the same steps.

| Package | What it is | Not available on |
|---|---|---|
| `fnm` | Node.js version manager | — |
| `bob` | Neovim version manager | bookworm (needs glibc ≥ 2.39; bookworm has 2.36) |
| `buf` | tools for Protocol Buffers | — |
| `aqua` | declarative CLI tool manager | — |
| `ghostty` | fast, native terminal emulator | bookworm and noble (GTK and libadwaita too old); sid (use `forky`) |
| `k9s` | terminal UI to manage Kubernetes clusters | — |
| `lazygit` | terminal UI for git | — |
| `uv` | fast Python package and project manager | — |
| `fzf` | general-purpose command-line fuzzy finder | — |
| `neovim` | extensible Vim-based text editor | — |
| `atuin` | shell history in a searchable database | — |
| `lazydocker` | terminal UI for Docker and Docker Compose | — |
| `zls` | language server (LSP) for Zig | — |
| `superfile` | terminal file manager (command `spf`) | — |
| `difftastic` | structural diff that understands syntax (command `difft`) | — |
| `hyperfine` | command-line benchmarking tool | — |
| `du-dust` | a more intuitive `du`: which directories take the most space (command `dust`) | — |
| `xh` | friendly and fast HTTP client for the terminal | — |
| `ripgrep` | recursive search that respects `.gitignore` (command `rg`) | — |
| `starship` | minimal, fast and customizable prompt for any shell | — |
| `fresh-editor` | easy and fast terminal text editor (command `fresh`) | — |

**Repository key** (master key; check it before trusting the repository):

```text
Fingerprint: 7267 1CD2 2168 4BF7 FDCD  FB39 65B2 7897 5D4F E04B
```

## Suites

Pick the value of `<suite>` for your distribution. On Debian sid, `/etc/os-release` declares the
testing codename (`forky`): you can use `forky` (the packages are the same) or `sid`.

| Distribution | `<suite>` |
|---|---|
| Debian 12 | `bookworm` |
| Debian 13 | `trixie` |
| Debian 14 (testing) | `forky` |
| Debian sid (unstable) | `sid` |
| Ubuntu 24.04 LTS | `noble` |
| Ubuntu 26.04 LTS | `resolute` |
| Ubuntu 26.10 | `stonking` |

## Add the repository

Copy the block, replace `<suite>` with the value from the table and run it:

```sh
sudo apt-get update && sudo apt-get install -y curl ca-certificates
sudo curl -fsSLo /etc/apt/keyrings/debfactory.gpg https://apt.opentepache.org/debfactory.gpg
sudo tee /etc/apt/sources.list.d/debfactory.sources >/dev/null <<'EOF'
Types: deb
URIs: https://apt.opentepache.org/
Suites: <suite>
Components: main
Architectures: amd64 arm64
Signed-By: /etc/apt/keyrings/debfactory.gpg
EOF
sudo apt-get update
```

The key is only used for this repository (`Signed-By`): it does not affect how apt trusts your
distribution's repositories.

## Verify the key (optional)

Requires `gnupg` (`sudo apt-get install -y gnupg`):

```sh
gpg --show-keys --with-fingerprint /etc/apt/keyrings/debfactory.gpg
```

The master key (`pub`) fingerprint must match the one above. If it doesn't, remove the
repository and don't install anything.

## Install

```sh
sudo apt-get install -y fnm buf aqua bob k9s lazygit uv ghostty
```

Install only the ones you want. On bookworm, without `bob` or `ghostty`; on noble and sid,
without `ghostty`.

Like backports, the repository has low priority (`NotAutomatic` and `ButAutomaticUpgrades`): if
your distribution also has a package, `apt` installs its own, and whatever you install from here
keeps being upgraded from here. Today this happens with atuin, du-dust, fzf, hyperfine, lazygit,
neovim, ripgrep, starship, uv and xh on some Debian and Ubuntu releases. To install the one from
this repository, use the command for your release (neovim as an example):

| Distribution | Command |
|---|---|
| Debian 12 | `sudo apt-get install -t bookworm-opentepache neovim` |
| Debian 13 | `sudo apt-get install -t trixie-opentepache neovim` |
| Debian 14 (testing) | `sudo apt-get install -t forky-opentepache neovim` |
| Debian sid (unstable) | `sudo apt-get install -t sid-opentepache neovim` |
| Ubuntu 24.04 LTS | `sudo apt-get install -t noble-opentepache neovim` |
| Ubuntu 26.04 LTS | `sudo apt-get install -t resolute-opentepache neovim` |
| Ubuntu 26.10 | `sudo apt-get install -t stonking-opentepache neovim` |

Your release is the one in the `Suites:` line of `/etc/apt/sources.list.d/debfactory.sources`.
On Debian sid, if you added the repository with automatic detection, it is the testing one
(`forky`); on derivatives (Linux Mint, Pop!_OS…), the one they are based on.

## Upgrade

```sh
sudo apt-get update
sudo apt-get upgrade -y
```

The repository indexes expire 30 days after being signed and are signed again every week. If
`apt-get update` says the `Release` of `apt.opentepache.org` *is expired*, the repository was not
re-signed in time: don't install anything from it and report it by opening an issue.

## Go back to an earlier version

The repository keeps the last 3 versions of each package. To see which ones are available and go
back to one of them:

```sh
apt-cache policy fnm
```

```sh
sudo apt-get install -y --allow-downgrades fnm=<version>
```

If a version is retired because of a defect, `apt upgrade` doesn't change it for you: use this
same command with the earlier version. To keep `apt upgrade` from upgrading it again until you
want, hold it with `sudo apt-mark hold fnm` (and `sudo apt-mark unhold fnm` to release it).

## Key change

If a key change is announced, download the keyring again with the second line of the block in
"Add the repository":

```sh
sudo curl -fsSLo /etc/apt/keyrings/debfactory.gpg https://apt.opentepache.org/debfactory.gpg
```

The `.sources` file doesn't change.

## Remove the repository

```sh
sudo rm -f /etc/apt/sources.list.d/debfactory.sources /etc/apt/keyrings/debfactory.gpg
sudo apt-get update
```

Installed packages are kept. To uninstall them too:

```sh
sudo apt-get purge fnm bob buf aqua k9s lazygit uv ghostty fzf neovim atuin lazydocker zls superfile difftastic hyperfine du-dust xh ripgrep starship fresh-editor
```

## Request a package

Missing a program? Request it by opening an issue with the
[Request a package](https://github.com/opentepache/packages/issues/new?template=solicitar-paquete.yml)
template. Any free software with stable releases is accepted, as long as Debian and Ubuntu don't
have its current version and its author doesn't maintain an up-to-date APT repository or PPA. If
the repository is useful to you, [give it a star on GitHub](https://github.com/opentepache/packages).
