Scavenger
====================
Scavenger is a Minecraft Bukkit plugin that allows players to recover their items on death.

---

## Revival port — Paper 1.21.1

This repository is an unofficial revival fork of [cnaude/Scavenger](https://github.com/cnaude/Scavenger). The original project is no longer maintained for current servers, so it has been ported to **Paper 1.21.1** (Java 21). All credit for the original plugin goes to its original author(s). The original license and copyright notices are preserved unchanged — see `LICENSE.txt` in this repository (license: MIT).

Current port version: **1.8-lakuna.1** — see [CHANGELOG.md](CHANGELOG.md) for the port's change history.

What changed in the port:
- Spigot API 1.18 -> Paper API 1.21.1; Java 21. The original Java code is unchanged.
- Removed the broken system-scope Vault jar dependency (VaultAPI alone is sufficient) and the legacy antrun jar-copy step.
