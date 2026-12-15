# Development

## Requirements

- JDK 21
- Maven 3.9+
- Paper 1.21.x
- Vault and a working economy provider for runtime testing

## Build

From the repository root:

```bash
mvn --batch-mode --no-transfer-progress clean verify -f Plugin/1.21-1.21.11-paper/pom.xml
```

Expected artifact:

`Plugin/1.21-1.21.11-paper/target/OPsBodyGuard.jar`

Vault is provided by the server and is not packaged into the plugin.

## Automated validation

GitHub Actions runs Maven `clean verify` on JDK 21 for relevant pull requests and pushes to `main`, then uploads the plugin JAR as a workflow artifact.

There are currently no automated unit or Paper integration tests. A successful Maven build validates compilation, resource processing, and packaging only. It does not validate entity AI, economy transactions, player session cleanup, or persistence behavior.

## Runtime validation checklist

Use a disposable Paper server with Vault and a test economy provider. Verify:

- Plugin enable/disable with Vault present and absent.
- First-run generation of `config.yml` and `GUIDE.txt`.
- Shop purchase and balance deduction for per-day and custom-day contracts.
- Payment processing on Minecraft day changes, including offline owners and insufficient funds.
- Guard spawn, follow, teleport, death, despawn, and respawn.
- All five guard modes and custom attack targeting.
- Single-guard and all-guards GUI interactions.
- Order Toggle chat inputs.
- Player quit while custom-day/custom-attack input is pending, then reconnect and chat.
- Owner and target world changes while guards are active.
- Plugin/server restart and entity restoration without orphaned golems.
- Configuration reload and guard limits.

## Known issues

The current audit is tracked in [KNOWN-ISSUES.md](KNOWN-ISSUES.md). Several issues are functional and should be fixed before production deployment. Keep findings visible until each is reproduced, fixed, and verified.

## Change guidelines

- Keep this as one Maven component while it produces one plugin JAR.
- Keep the packaged guide in `src/main/resources/`; it is copied to the server data folder at runtime.
- Keep generated output under `target/` and server data out of Git.
- Update README, config comments, and the shipped guide when command or behavior changes.
