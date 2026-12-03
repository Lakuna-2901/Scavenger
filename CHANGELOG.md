# Changelog

Changes introduced by this revival port. The original project's own history lives in the original repository ([cnaude/Scavenger](https://github.com/cnaude/Scavenger)) and in this fork's git history.

## [1.8-lakuna.1] — 2026-12-03

Unofficial port of [cnaude/Scavenger](https://github.com/cnaude/Scavenger) to Paper 1.21.1 / Java 21. License: MIT (unchanged from the original).

### Port changes
- Spigot API 1.18 -> Paper API 1.21.1; Java 21. The original Java code is unchanged.
- Removed the broken system-scope Vault jar dependency (VaultAPI alone is sufficient) and the legacy antrun jar-copy step.

### Verification
- Built successfully and verified running on a Paper 1.21.1 test server (survival2).
