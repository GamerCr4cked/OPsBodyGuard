# Known issues and audit findings

This document preserves the source-level audit findings recorded on 2026-11-10. They have not all been revalidated against the current branch; treat them as unresolved until each is reproduced, fixed, and tested.

**Open findings:** two major functional issues and two minor issues were recorded. They concern cross-world guard behavior, GUI state cleanup on quit, persistent entity restoration across restarts, and mutation of shared state from the async chat thread.

The detailed findings and false-alarm closures from the original audit follow.

## 1. Behavior task crashes cross-world — `distance()` between entities in different worlds

- **Status:** OPEN · **Severity:** MAJOR (recurring exceptions, frozen behavior)
- **Where:** `Plugin/1.21-1.21.11-paper/src/main/java/com/opsbodyguard/manager/GuardManager.java` — `updateGuardBehaviors`: `entity.getLocation().distance(entity.getTarget().getLocation())` (target-in-range check) and `entity.getLocation().distance(owner.getLocation())` (follow check); run every 10 ticks by `OPsBodyGuard.startGuardBehaviorTask`. No world-equality check exists anywhere; `GuardListener` has no `PlayerChangedWorldEvent`/portal handling and nothing ever teleports the guard across worlds.
- **Which:** The owner changes world (nether portal, End portal, `/spawn`, respawn in another world's bed) while the golem stays in the old world — or a NEUTRAL/AGGRESSIVE-targeted player teleports cross-world. The next behavior tick computes `Location.distance()` across two different worlds, which throws `IllegalArgumentException ("Cannot measure distance between ...")`. The throw happens *before* the too-far branch that would teleport the guard, so the intended self-fix is unreachable; the task logs an uncaught exception every 10 ticks and guard behavior (following, mode logic, payment-neutral) is frozen until owner and entity share a world again.
- **How:** Guard both distance computations with a world check (`entity.getWorld().equals(owner.getWorld())`); when the owner is in another world, teleport the guard to the owner directly (like the existing too-far branch) or despawn/respawn them there. Same guard for the target distance.
- **What's the matter:** Every world change by a guard owner (an everyday event) turns into an exception loop and a dumbly-floating golem until the owner walks back. Console spam drowns real errors; behavior task is effectively dead for cross-world owners.

## 2. GUI session state is never cleared on quit — awaiting-input flags swallow all chat after rejoin

- **Status:** OPEN · **Severity:** MAJOR (functional break) + hygiene
- **Where:** `gui/GUIManager.java` — `awaitingCustomDays` (`:27`), `awaitingCustomAttack` (`:30`), `pendingPurchases`, `controllingGuard`, `allGuardsMode`, `cancelConfirmations` (all plain `HashMap`s keyed by player UUID). Flags are set in `GUIListener.handleCustomDaysGUI` (slot 22) and `GUIListener.handleGuardControlGUI` (slot 15); the **only** code that clears them is in `ChatListener` (typing `-` or a valid value). `GUIListener.onInventoryClose` removes only `openGUIs`; **there is no `PlayerQuitEvent` handler touching `GUIManager` anywhere** (`GuardListener.onQuit` only despawns golems).
- **Which:** A player clicks "Custom Days" (chat input mode) or "Custom Attack" and then quits — or disconnects — before typing anything. The flag survives. On their **next join**, `ChatListener.onPlayerChat` (`EventPriority.LOWEST`, checked before anything else) cancels **every message they type**: the days path cancels + replies "invalid days" to each message; the attack path cancels + replies "player not found". The only escapes are typing `-` (hint was shown only in the pre-quit session) or a valid value. The stale `awaitingCustomAttack` entry also keeps a `BodyGuard` reference that may already be dead/removed, and the remaining maps (`pendingPurchases`, `controllingGuard`, `cancelConfirmations` — which are never reaped even after their 30s window expires) accumulate one entry per quit.
- **How:** Add a `PlayerQuitEvent` handler (GUIListener or a small cleanup in `GuardManager.onQuit`'s neighbor) that calls `setAwaitingCustomDays(uuid, false)`, `setAwaitingCustomAttack(uuid, null)`, `removePendingPurchase(uuid)`, `setControllingGuard(uuid, null)`, `setAllGuardsMode(uuid, false)`, `removeCancelConfirmation(uuid)`, and `removeOpenGUI(uuid)`.
- **What's the matter:** Chat stays broken for a player across sessions because of a GUI click they made earlier — they see every message vanish with an unrelated error. That's the kind of bug players report as "the plugin ate my chat" and it is recoverable only via an undocumented `-` input. The map leaks are small but share the same root cause and fix.

## 3. Persistent golems are orphaned on every restart — `loadGuards` discards the saved entity UUID

- **Status:** OPEN · **Severity:** MINOR (world pollution, unbounded over restarts)
- **Where:** `GuardManager.spawnGolemEntity` (`entity.setPersistent(true)` + `setRemoveWhenFarAway(false)`); `OPsBodyGuard.onDisable` only calls `saveGuards()` — nothing despawns spawned guards; `GuardManager.loadGuards` constructs `new BodyGuard(null, ownerUUID, ...)` — the `guardUUID` persisted by `saveGuards` is **never read back**; Bukkit metadata (`"bodyguard"`) is runtime-only, so after a restart the old golem has no metadata and is invisible to every cleanup path. `GuardListener.onPlayerJoin` then respawns a fresh golem for the owner.
- **Which:** Restart sequence: golem (persistent, PersistenceRequired NBT) stays in the world; plugin reloads guard data with no entity binding; owner joins → second golem spawns. The first golem remains forever as a normal player-created iron golem that nothing identifies or removes. One orphan per saved guard per restart, accumulating indefinitely.
- **How:** Either (a) despawn all spawned guards in `onDisable` before `saveGuards()` (matching the quit flow), or (b) re-bind on load: read the saved `guardUUID`, resolve `Bukkit.getEntity(uuid)` after worlds load (`load: POSTWORLD` default) and reuse it instead of spawning a duplicate — plus optionally sweep metadata-less persistent golems. Simplest robust option is (a) combined with dropping `setPersistent(true)`, since quit already despawns.
- **What's the matter:** No crash, no exploit — but each restart silently drops a permanent extra iron golem into the world, and long-lived servers accumulate piles of stray golems that admins must clean by hand.

## 4. Chat input branches mutate shared state from the async chat thread

- **Status:** OPEN · **Severity:** MINOR (thread safety)
- **Where:** `listeners/ChatListener.java` — `onPlayerChat` runs on the **async** chat thread (paper's `AsyncPlayerChatEvent`). The custom-days branch (`guiManager.setAwaitingCustomDays(...)` calls) and the custom-attack branch (`awaitingAttack.setCustomTargetName(...)` / `setMode(...)` / `guiManager.setAwaitingCustomAttack(...)`) mutate `GUIManager`'s plain `HashMap`s and `BodyGuard` fields directly on that thread. The same handler's `gstop`/`gattack` branch correctly wraps everything in `Bukkit.getScheduler().runTask(...)` — the file demonstrates the right pattern one screen up.
- **Which:** `GUIManager`'s maps are also mutated from the main thread (`GUIListener` click handling, `onInventoryClose`), so concurrent async/main mutation of the same non-thread-safe `HashMap` can lose updates or throw `ConcurrentModificationException`; the `BodyGuard` field writes race with the main-thread behavior task reading them.
- **How:** Route the two input branches through `runTask` exactly like the gstop branch (parse input async, mutate state on main).
- **What's the matter:** Low-probability but real corruption of GUI session state; the inconsistency with the gstop branch shows the author knew the pattern — the two newer branches just missed it.

## False alarms closed during the audit

- **Permissions:** every command double-gated (`hasPermission` in code + `plugin.yml` nodes, `opsbodyguard.admin` default op, child-inherits-default); interaction listeners verify guard ownership before opening control GUIs.
- **ConcurrentModification safety:** `processMCDayPayments` and `CancelGuardCommand` iterate over copied lists before `removeGuard` mutates the underlying lists; `updateGuardBehaviors` mutates nothing during iteration.
- **Purchase integrity:** `hasEnough` + `withdraw` re-check balance inside the withdrawal; no double-charge path (all main thread); `canHaveMoreGuards` enforced at the shop entry and `spawnGuard` is only reachable through that flow.
- **Item theft:** every click inside tracked GUIs is cancelled before slot handling; title-based close heuristic matches all nine configured titles.
- **Message null-safety:** `MessageUtil.send/color` handle null (missing config keys degrade to silence, not NPEs); `loadGuards` catches per-entry and handles missing worlds (respawn at owner).
- **Economy farming:** guard death clears drops and XP (`GuardListener.onGuardDeath`); owner damage to own guard is cancelled (no self-kill to remove a guard without paying... removal costs nothing anyway — it's the *refund* direction that's safe: no refund exists by design and is stated in GUI).

## Audit coverage

Files examined (code-level, line-by-line): main class `OPsBodyGuard.java`; managers `GuardManager`, `EconomyManager`; listeners `GuardListener`, `GUIListener`, `ChatListener`; GUI `GUIManager`; guards `BodyGuard`, `GuardMode`, `PaymentType`; commands `AllGuardsCommand`, `BuyGuardCommand`, `CancelGuardCommand`, `GuardControlCommand`, `HelpCommand`, `ReloadCommand`; utils `MessageUtil`; resource `plugin.yml`. No SQL, no sockets, no custom threads beyond the two main-thread scheduler tasks (behavior @10t, day-tracker @20t).
