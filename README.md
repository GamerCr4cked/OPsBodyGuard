# 🛡️ OPsBodyGuard

Personal **Iron Golem bodyguard system** for Paper servers — players buy guards via Vault economy (per-day or discounted bulk packages), control them with attack modes and GUIs, and their guards follow them everywhere. Part of the **OPs project family** by **ITzGamerCracked_**.

This is a **monorepo**: one repository owns the whole product. The root handles git settings, docs, and composition; each component lives in its own folder with code only. Versioned components use the `<version>-<loader>` naming rule — see `REPO-CREATION-RULES.md` at the Projects root.

## Structure

```
OPsBodyGuard/
├── Plugin/
│   └── 1.21-1.21.11-paper/      Java plugin source (Maven, Java 21) — src/, pom.xml
└── docs/                        Internal project documentation
```

## Components

| Component | Stack | Requirements | Build |
|-----------|-------|--------------|-------|
| **Plugin (v3.0.0)** | Java 21, Maven, VaultAPI 1.7.1 | Paper/Spigot 1.21 → 1.21.11, **Vault + an economy plugin** (EssentialsX, CMI, TheNewEconomy, …) | `cd Plugin/1.21-1.21.11-paper` → `mvn clean package` → `target/` |

## Commands & permissions

| Command | Permission | Description |
|---------|------------|-------------|
| `/buyguard` | `opsbodyguard.buy` (default: true) | Opens the bodyguard shop GUI |
| `/greload` | `opsbodyguard.reload` (default: op) | Reloads the plugin config |

## Payment system

- **Per-day** — $50,000 per Minecraft day (configurable), auto-deducted even while the player is offline; unpaid = guard removed
- **Bulk days** — pay upfront for 5–30 days with a linear discount (5 days = 5% → 30 days = 30%): 5d $237.5k · 10d $425k · 15d $600k · 20d $750k · 25d $906.25k · 30d $1.05M (at $50k/day)

## Guard modes

| Mode | Behavior |
|------|----------|
| **Aggressive** | Attacks ANY entity within 10 blocks (players, mobs, animals) |
| **Neutral** | Only attacks what you hit first — 50-block chase range |
| **Hostile** | Only hostile mobs — great for PvE |
| **Passive** | Never attacks, just follows |
| **Custom Attack** | Targets one player by name — 50-block relentless hunt |

**Order Toggle** (per-control GUI): once enabled, free chat commands `gstop` / `gattack` (any capitalization) pause/resume attacking of every guard.

## Guard behavior

- Follows within 10 blocks, teleports to the owner at 15+; 100 HP (configurable)
- Despawns on logout, respawns on login, **persists through server restarts**
- Max 5 guards per player (configurable, `-1` = unlimited)
- Right-click a guard → control GUI; sneak+right-click → control **all** guards at once

## Component folders

| Folder | Built on | Verified through | Loaders |
|--------|----------|------------------|---------|
| `Plugin/1.21-1.21.11-paper` | 1.21 | 1.21.11 | paper |

## Internal documentation ([`docs/`](docs/))

- [`PLUGIN-README-v3.0.0-ARCHIVED.md`](docs/PLUGIN-README-v3.0.0-ARCHIVED.md) — the complete archived standalone guide (v3.0.0): every config key, GUI flow, discount table, server-owner balance tips

## Notes

- Author: **ITzGamerCracked_** (aka GC)
- License: All Rights Reserved — see [LICENSE](LICENSE)
- `GUIDE.txt` ships inside the plugin resources and is saved read-only into the plugin data folder on first run (functional resource — do not remove from `src/main/resources/`).
- The standalone history lives in the archived predecessor of this monorepo.
