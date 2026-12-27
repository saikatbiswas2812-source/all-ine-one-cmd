# Vaynx Panel — Server & Panel Installer

A community-maintained toolkit for deploying and managing game-server infrastructure.

> **Status:** The dashboard, theme and extension menus are available. Bundled Blueprint package files are looked up from `thame/UI/` and `thame/Extension/` and copied into the Panel directory after ZIP integrity checks. Package authenticity, upstream provenance, and compatibility still require independent review; successful menu navigation does not guarantee that every add-on works with every Panel/Blueprint version.

## Features

- Pterodactyl Panel and Wings installer modules
- Additional panel installers (Reviactyl, Paymenter, Mythical, Convoy, and others where included)
- VPS, themes, toolbox and extra utilities
- Terminal-based server dashboard

## Requirements

- Ubuntu/Debian versions supported by the selected installer
- Root or sudo access
- A clean VPS is recommended for panel installations
- Domain and DNS pointed to the server for HTTPS setup
- Required ports opened in your provider firewall

## Run from a local clone

```bash
git clone https://github.com/saikatbiswas2812-source/all-ine-one-cmd.git
cd all-ine-one-cmd
chmod +x menu/run.sh menu/UI.sh
sudo bash menu/run.sh
```

## Important safety notes

- Read the selected installer before execution. Installers can change packages, services, firewall rules and databases.
- Back up existing panel data and configuration before upgrades or removal.
- The dashboard launcher runs local files only; it does not download and execute a remote menu payload.
- Theme and extension installers use bundled `.blueprint` archives. They verify ZIP structure before handing the package to Blueprint, but ZIP integrity is not a malware scan or proof of publisher authenticity. Review third-party packages and back up the Panel before installation.
- Legacy panel, Wings, toolbox, VM, and Extras scripts are still separate modules and must be audited and tested on supported systems before production use.
- Do not use destructive uninstall options on an existing server without a verified backup.
- Destructive removal actions are intentionally not offered by the dashboard.
- Never publish API keys, passwords, tokens, panel credentials or private configuration files.

## One-command installer

On Ubuntu/Debian, run:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/saikatbiswas2812-source/all-ine-one-cmd/main/install.sh)
```

This clones or fast-forward-updates the repository under `~/Vaynx Panel` and launches the dashboard. It does **not** install Pterodactyl, Wings, Docker, Blueprint, or server services.

Run repository checks after cloning:

```bash
cd ~/Vaynx Panel
bash tests/smoke.sh
```

## One-line installer domain

The target command is:

```bash
bash <(curl -fsSL https://l4xxyhost.in)
```

The Cloudflare Worker endpoint is provided in `cloudflare/worker.js`. It serves the current public `install.sh` from this repository as plain text at the domain root (and at `/install.sh`).

### Deploy on Cloudflare

1. Add `l4xxyhost.in` to the Cloudflare account and make sure the zone is **Active**.
2. From the `cloudflare` directory, deploy the Worker using Wrangler:
   ```bash
   npx wrangler deploy
   ```
3. Confirm the route `l4xxyhost.in/*` is attached to the Worker. The included `wrangler.toml` declares this route.
4. Verify the endpoint before sharing it:
   ```bash
   curl -fsSL https://l4xxyhost.in
   ```
   The response must begin with the Vaynx Panel installer shebang (`#!/usr/bin/env bash`).

**Not live yet:** committing these files does not grant access to your Cloudflare account or change DNS. The short command will work only after the Worker is deployed and the domain zone is active in Cloudflare.

## License and provenance

The existing repository license file is retained. This project is a rebranded fork; upstream sources and third-party components remain subject to their respective licenses and terms.