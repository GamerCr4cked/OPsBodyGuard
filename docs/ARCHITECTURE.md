# Architecture

## Product boundary

OPsBodyGuard is one Paper plugin and one Maven build. The versioned component directory `Plugin/1.21-1.21.11-paper/` is the only independently deployable component. The root contains project metadata, CI, and documentation.

The existing Java package structure is already a reasonable separation of concerns. Do not split it into Maven submodules unless a second deployable artifact or independently versioned component is introduced.

## Source layout

```
src/main/java/com/opsbodyguard/
├── OPsBodyGuard.java  # Plugin lifecycle, Vault setup, scheduled tasks, command/listener registration
├── commands/          # Shop, control, cancel, help, and reload commands
├── guard/             # Guard state, behavior modes, and payment types
├── gui/               # Inventory GUI creation and per-player GUI session state
├── listeners/         # Player interaction, GUI, and chat input events
├── manager/           # Guard lifecycle/persistence and Vault economy operations
└── utils/             # Shared message formatting and logging

src/main/resources/
├── plugin.yml         # Plugin metadata, Vault dependency, commands, permissions
├── config.yml         # Default runtime configuration
└── GUIDE.txt          # Packaged user guide copied into the plugin data directory
```

## Runtime flow

1. Paper loads the plugin and its declared hard dependency on Vault.
2. The plugin saves default configuration and the packaged guide.
3. Vault's registered economy provider is resolved; the plugin disables itself if unavailable.
4. Guard and economy managers are initialized and saved guard contracts are loaded.
5. Commands and listeners are registered.
6. Scheduled tasks process Minecraft-day payments and update guard behavior.
7. On disable, guard data is saved.

## External integrations

- **Paper API:** entity lifecycle, events, GUIs, scheduling, and configuration.
- **Vault:** economy abstraction. The actual economy provider is supplied by another server plugin.

## Persistence and runtime boundaries

Guard contract records are written to `guards.yml` in the plugin data directory. Spawned golems are runtime entities. The existing audit notes a restart restoration defect involving persisted entity UUIDs; this must be fixed and tested before relying on long-running production persistence.

The shipped `GUIDE.txt` is a functional resource: the plugin copies it to its data directory on enable. Keep it in `src/main/resources/` and keep its command/configuration details synchronized with the implementation.

## Build boundary

The Maven component targets Java 21 and Paper API. Vault is a provided server dependency and is not bundled into the plugin JAR.
