# OPsBodyGuard

OPsBodyGuard adds purchasable Iron Golem bodyguards to Paper servers. Players purchase guard contracts through Vault, choose behavior modes, and manage one or multiple guards through in-game GUIs.

The plugin targets **Paper 1.21.x** and requires **Java 21**, **Vault**, and a Vault-compatible economy provider.

> **Known runtime issues:** The existing source audit records two major and two minor open findings. These include cross-world behavior failures and GUI state leaking across player sessions. Review [Known issues](docs/KNOWN-ISSUES.md) before deploying this build on a production server.

## Features

- Per-Minecraft-day or prepaid custom-day guard contracts.
- Configurable daily price, custom-day range, discounts, and player guard limit.
- Five guard modes: Aggressive, Neutral, Hostile, Passive, and Custom Attack.
- Individual and all-guards control GUIs.
- Optional order toggle with `gstop` and `gattack` chat inputs.
- Configurable guard health, follow distance, and teleport distance.
- Vault economy integration.
- Guard contract data stored in the plugin data directory.

## Requirements

- JDK 21
- Maven 3.9+
- Paper 1.21.x
- Vault
- A Vault-compatible economy plugin (for example, EssentialsX with its Vault bridge)

## Build

From the repository root:

```bash
mvn --batch-mode --no-transfer-progress clean verify -f Plugin/1.21-1.21.11-paper/pom.xml
```

Output:

```
Plugin/1.21-1.21.11-paper/target/OPsBodyGuard.jar
```

Vault and the economy provider are server dependencies and are not bundled into the plugin JAR.

## Commands

| Command | Alias | Description |
| --- | --- | --- |
| `/guardbuy` | `/gb` | Open the bodyguard shop |
| `/guardcontrol` | `/gc` | Open guard control |
| `/guardall` | `/ga` | Open all-guards control |
| `/guardcancel` | `/gx` | Cancel all of your guards |
| `/guardhelp` | `/gh` | Show the in-game guide |
| `/guardreload` | `/gr` | Reload configuration (admin) |

Permissions:

- `opsbodyguard.default` — player-facing commands; default true.
- `opsbodyguard.admin` — administrative commands; default op and inherits the default permission.

## Payment model

- **Per-day:** charges `price.per-day` when a new Minecraft day begins. If payment fails, the guard is removed.
- **Custom days:** pays up front for a configurable number of Minecraft days. The discount is interpolated between `custom-days.discount.min-discount` and `max-discount`.

The default configuration uses a price of 50,000 per Minecraft day, custom purchases from 5 to 30 days, and a 5%–30% discount range. Actual pricing is configuration-driven; see [config.yml](Plugin/1.21-1.21.11-paper/src/main/resources/config.yml).

## Guard modes

| Mode | Behavior |
| --- | --- |
| Aggressive | Attacks nearby entities according to the mode's target rules |
| Neutral | Attacks entities the owner has hit |
| Hostile | Targets hostile mobs |
| Passive | Follows without attacking |
| Custom Attack | Targets a named player |

Right-click a guard to open its control GUI. Sneak + right-click to manage all guards together. When Order Toggle is enabled, `gstop` pauses attacks and `gattack` resumes them.

## Runtime data

The plugin saves guard contract data in `guards.yml` inside its plugin data directory. Runtime state and spawned entity restoration have known issues; see [Known issues](docs/KNOWN-ISSUES.md) before relying on restart persistence.

## Repository layout

```
.
├── .github/workflows/       # Java 21 build validation
├── Plugin/
│   └── 1.21-1.21.11-paper/
│       ├── pom.xml
│       └── src/main/
│           ├── java/com/opsbodyguard/
│           │   ├── commands/
│           │   ├── guard/
│           │   ├── gui/
│           │   ├── listeners/
│           │   ├── manager/
│           │   └── utils/
│           └── resources/   # plugin.yml, config.yml, shipped GUIDE.txt
├── docs/                    # Architecture, development, known issues
├── bin/legacy/              # Superseded standalone manual
├── .gitignore
├── LICENSE
└── README.md
```

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Development and validation](docs/DEVELOPMENT.md)
- [Known issues and audit findings](docs/KNOWN-ISSUES.md)
- [Packaged player/server guide](Plugin/1.21-1.21.11-paper/src/main/resources/GUIDE.txt)

## License

All rights reserved. See [LICENSE](LICENSE).
