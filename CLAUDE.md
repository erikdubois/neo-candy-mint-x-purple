# CLAUDE.md — neo-candy-mint-x-purple

## Project overview

Standalone repo for the **neo-candy-mint-x-purple** folder-icon theme — the same folder set as
`erikdubois/surfn-mint-x-purple` re-based onto the neo-candy-icons fallback.

## Current state

Ships one theme: `usr/share/icons/neo-candy-mint-x-purple/` — folders only. Packaged as `neo-candy-mint-x-purple-icons-git`
(recipe in `~/KIRO-PKG-BUILD-ICONS/neo-candy-mint-x-purple/`), `depends=('neo-candy-icons-git')`.

## Patterns & decisions

- Folders only; everything else inherits neo-candy-icons. `icon-theme.cache` gitignored.
  Payload reused verbatim from the Surfn counterpart; only Name/Inherits/dir name differ.
