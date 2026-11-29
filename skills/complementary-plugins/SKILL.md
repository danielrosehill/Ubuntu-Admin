---
name: complementary-plugins
description: List and install plugins that complement ubuntu-admin: ubuntu-security. Use on "what goes with this plugin", "related plugins".
---

# Complementary plugins

Plugins that split a job with `ubuntu-admin` or hand work to and from it.

| Plugin | Marketplace | What it adds | Repo |
|--------|-------------|--------------|------|
| `ubuntu-security` | `danielrosehill` | Host security for Ubuntu desktops and servers: ufw firewall (setup, status, scoped allows, removal, diagnosing blocks), ClamAV/rkhunter/Lynis/AIDE… | https://github.com/danielrosehill/Ubuntu-Security |

## Procedure

1. Show the table above. Mark any plugin already installed (`claude plugins list`).
2. For each one the user wants, install it:
   ```bash
   claude plugins marketplace add danielrosehill/Claude-Code-Plugins   # once per machine
   claude plugins install ubuntu-security@danielrosehill
   ```
3. If the user's setup discovers skills on demand instead of installing plugins (a skills catalogue or
   gateway), say so and don't install: search the catalogue for the plugin name instead.

## How they fit

- ubuntu-admin covers general administration, ubuntu-security the hardening.
