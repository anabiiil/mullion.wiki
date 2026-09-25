<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/anabiiil/mullion/v2.0.0/docs/assets/brand/mullion-logo-dark.svg">
    <img src="https://raw.githubusercontent.com/anabiiil/mullion/v2.0.0/docs/assets/brand/mullion-logo.svg" alt="Mullion" width="260">
  </picture>
</p>

<p align="center">
  <strong>A zero-setup local development environment for Windows and macOS.</strong><br>
  PHP and Node projects on <code>.test</code> domains with trusted HTTPS, plus MySQL, PostgreSQL and MongoDB, all from one binary.
</p>

Mullion is a single binary that gives every project on your machine its own `.test` domain with a trusted padlock, the right PHP or Node version, and a managed dev server it wakes up on demand. Commands, queue workers, Git and a built-in terminal for each project all live in one control panel — no Docker, no VM, and no config files to write.

<p align="center">
  <img src="https://raw.githubusercontent.com/anabiiil/mullion/v2.0.0/docs/assets/screenshots/hero.png" alt="The Mullion control panel showing linked sites as cards" width="820">
</p>

```
cd ~/code/shop       && mullion link   →  https://shop.test
cd ~/code/storefront && mullion link   →  https://storefront.test
```

## Wiki contents

**Start**
- [Getting Started](Getting-Started) — install, link your first projects, and open the panel
- [Installation](Installation) — Homebrew, Scoop, the install script, and uninstalling

**Using Mullion**
- [Sites and Domains](Sites-and-Domains) — linking, HTTPS, aliases, wildcard DNS and dev servers
- [Project Page](Project-Page) — commands, workers, packages, Git, terminal, domains and settings for one project
- [Terminal](Terminal) — the built-in terminal, its runtimes and its suggestions
- [Git](Git) — status, diff, commit, sync, branches, stashes and conflicts
- [Databases](Databases) — MySQL/MariaDB, PostgreSQL, MongoDB, admin tools and backups
- [PHP](PHP) — versions, extensions, php.ini and Composer
- [Node](Node) — versions, `.nvmrc`, npm versions and diagnostics
- [Ports and SSL](Ports-and-SSL) — ports and conflicts, the local CA, wildcard DNS
- [Settings](Settings) — TLD, terminal placement, backups and diagnostics

**Reference**
- [CLI Reference](CLI-Reference) — every `mullion` command, from the real help output
- [Troubleshooting](Troubleshooting) — `doctor`, passwords, certificates, ports and push
- [Changelog](Changelog) — what changed in each release
- [Building from Source](Building-from-Source) — requirements and build commands for contributors

## Install

Download the latest release from **[Releases](https://github.com/anabiiil/mullion/releases/latest)** — a single file with nothing else to install.

**macOS (Homebrew)**

```bash
brew tap anabiiil/tap
brew trust anabiiil/tap
brew install mullion
mullion setup
```

**Windows (Scoop)**

```powershell
scoop bucket add mullion https://github.com/anabiiil/scoop-bucket
scoop install mullion
mullion setup
```

See [Installation](Installation) for the one-line script, manual downloads, and what `mullion setup` does.

## More

- Full documentation site: **https://anabiiil.github.io/mullion/**
- Source and issues: **https://github.com/anabiiil/mullion**
- Latest release: **https://github.com/anabiiil/mullion/releases/latest**
