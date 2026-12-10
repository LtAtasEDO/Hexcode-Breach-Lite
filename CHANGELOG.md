# Changelog

## 1.2.3 — 2026-12-09
- Gated `DialogV2` usage to Foundry VTT v13+ (`game.release.generation >= 13`) so Foundry v12 uses native V1 `Dialog` without hitting v12's early `DialogV2` callback/layout regressions.
- **Foundry v13 RollTable reward fix (`drawData`):** Prevents `You must provide an _id for every object in the update data Array` errors when drawing from cloned RollTables on v13 by forcing `replacement: true` and a valid fallback `formula` on the in-memory clone, with a safe fallback to `sourceTable.roll({ recursive: true })`.
- **Removed v13 `TableResult#getChatText` deprecation warning:** Reads `result.description` / `result.name` / `result.text` cleanly on Foundry v13+ while keeping the `getChatText()` fallback on Foundry v12.

## 1.2.2 — 2026-12-09

- Added Foundry VTT v13 (verified 13.351) and Cyberpunk RED Core 0.93.0 compatibility while preserving Foundry v12 support.
- Updated `getSceneControlButtons` to support Foundry v13's object-based scene controls (`tokens` / `onChange`) alongside v12's array format.
- Migrated the RollTable test dialog and GM confirmation prompts (`Save Scope Move`, `Delete Breach`, `Reset Reward Claims`) to `DialogV2` (with v12 fallback), fixed v13 checkbox rendering, and preserved `HBLPlayerApp` / `closeHBLPlayerApp` outcome contracts for CitiNET Terminal.
- Updated `documentFromDrop` to prefer `foundry.applications.ux.TextEditor.implementation.getDragEventData`, and updated `drawData` to clone/reset RollTables before rolling and read v13 `TableResult.description` fields.
- Hardened CPR 0.93.0 Item reward delivery in `awardItem` by stripping stale `cprInstallTree` flags and passing `{ createInstalled: false, CPRsplitStack: true }`.
- Updated `module.json` compatibility to Foundry `12`–`13` (`13.351`), CPR `0.93.0`, and Monk's Active Tile Triggers `13.06` (removing the `12.02` maximum cap).

## 1.2.1 — stable — 2026-09-10

Dependency-free GM push workflow; no breach-engine changes. Promoted after live GM/player validation.

- Added **Save + Push to Player** to GM Config. The loaded puzzle is saved, then the GM chooses an eligible online player/Netrunner and Hexcode opens the normal live breach UI directly on that player's client.
- Added a generated universal **Hexcode Breach — Push to Player** Script Macro. It opens a selector for any saved Scene-local or Portable puzzle plus an eligible online target; no puzzle ID is hard-coded into the Macro.
- Push targeting only includes active non-GM users and eligible Netrunner Actors they own. Current-scene owned Netrunner tokens are preferred, then the player's assigned character; owned world Netrunners are only scanned as a fallback to avoid an unnecessarily long selector.
- Added a native package-socket push request/acknowledgement path. The receiving client re-validates the sending GM, Actor ownership, Netrunner role, puzzle scope, and puzzle existence before opening.
- Scene-local pushes carry the source Scene ID so the recipient does not need to be viewing the same canvas for puzzle lookup. Existing `openPuzzle()` calls remain unchanged unless a `sceneId` is explicitly supplied.
- Monk's Active Tile Triggers remains **recommended**, not required. Existing bound-Tile helper behavior is unchanged.
- Preserved v1.2.0 matrix generation, overlapping-sequence handling, hard Buffer capacity, Emergency Reset, rewards, serialized one-time claims, Portable storage, Tile bindings, and `closeHBLPlayerApp` outcome metadata without migration.
- Live dependency audit recorded for recommended Monk's Active Tile Triggers: minimum `12.01`, verified `12.02`, maximum `12.02`.

## 1.2.0 — 2026-09-06

Overlapping-sequence and solvability hardening after live testing and audit.

- **Overlapping sequences resolve in one legal buffer, like Cyberpunk 2077.** A walk such as `1C-55-1C` cracks both `1C-55` and `55-1C` in the same breach. Sequence matching remains synchronous and supports shared hexes naturally.
- Restored the **Buffer filled** hard stop from v1.1.0. The configured 4–14 slots are again a real gameplay capacity rather than a sliding display window.
- Reworked live-attempt matrix generation to be **buffer-aware**. For normal puzzle sizes, Hexcode computes an exact shortest overlap cover and embeds a legal route only within the configured buffer. If all sequences cannot fit together, the best planned partial route is embedded instead of granting extra inputs.
- Replaced the randomized 64-retry snake finder with deterministic legal-route backtracking, then randomizes its row/column placement. This removes the rare valid-route-but-generator-gave-up failure mode while keeping attempt layouts fresh.
- Serialized GM-authoritative reward request processing. Multiple sequences that crack on the same click can no longer race the one-time reward claim ledger through concurrent read/modify/write cycles.
- GM preview and GM editor sample matrices remain plain-random previews by design.
- Preserved the v1.1.0 outcome and integration contracts: `success` / `partial` / `failure` / `aborted`, `closeHBLPlayerApp`, Portable (World) puzzles, one-time claims, Repeatable payloads, Reset Reward Claims, package sockets, and player-account reward delivery.
- Updated Cyberpunk RED compatibility metadata to remain minimum `0.92.1` and verified through `0.92.4`.
- No puzzle, binding, storage, or reward-claim migration is required from v1.1.0.

## 1.1.0 — 2026-09-05

Stable release promoted after live Gamemaster and player-account validation.

- Added optional **Portable (World)** breach puzzles for stolen laptops, carried devices, recurring props, and other mobile breach targets while keeping Scene-local storage as the default.
- Preserved existing v1.0.5 Scene-local puzzles and bindings without forced migration.
- Added confirmed Scene-local ↔ Portable conversion with binding cleanup/migration and reward-claim migration.
- Portable Tile bindings remain valid when copied/duplicated across Scenes when their flags are preserved; deleting a Portable puzzle removes its portable bindings across all Scenes.
- Every live breach attempt now receives one fresh runtime-randomized matrix; the GM matrix is a preview/sample, and Emergency Reset randomizes again.
- Added GM-authoritative **one-time reward claims** to stop repeated loot farming, plus per-sequence **Repeatable payload** and GM **Reset Reward Claims** controls.
- GM Preview remains non-destructive and neither grants nor consumes rewards.
- Restored the proven v1.0.5 player matrix interaction architecture after beta testing: click → validate → update path/buffer → detect sequences → normal Foundry render. Reward/socket bookkeeping remains outside the path-selection loop.
- Enabled Foundry package sockets with `"socket": true` so player-account reward requests reliably reach an active GM. Reward requests include Actor UUID and Actor ID, with GM-side Actor fallback resolution.
- Confirmed live player-account Item reward delivery to the Cyberpunk RED Actor sheet.
- Preserved Netrunner-only live access, explicit `success` / `partial` / `failure` / `aborted` outcomes, and CitiNet/companion-module close-hook metadata including puzzle scope and Scene ID.
- Added GitHub-oriented Quick Start, Portable workflow, install/upgrade guidance, API examples, and troubleshooting documentation.

## 1.1.0-beta.6 — 2026-09-05

- Fixed player-account Item/Eurobuck/data reward delivery introduced by the GM-authoritative one-time reward system.
- Added `"socket": true` to `module.json`, which requests Foundry's `module.hexcode-breach-lite` package socket namespace so reward requests are actually relayed between player and GM clients.
- Added `actorId` alongside `actorUuid` to reward requests and a GM-side world-Actor fallback when UUID resolution is unavailable.
- GM-side reward writes now allow GM authority directly instead of requiring the target Actor's client-facing `isOwner` flag.
- Kept reward settlement outside the matrix path-selection loop; no beta.5 gameplay-loop behavior was changed.
- A full Foundry restart is required after installing this build because the socket namespace is declared by the package manifest at startup.
- No puzzle, binding, storage, or reward-claim migration is required from beta.5.

## 1.1.0-beta.5 — 2026-09-05

- Rolled the player matrix interaction engine back to the proven v1.0.5 architecture instead of continuing to patch beta.2–beta.4 UI/race symptoms.
- Removed the beta.3 click Promise queue and beta.4 direct matrix-DOM synchronization/disabled-cell gate.
- Each breach now receives one finalized runtime puzzle snapshot before the player Application begins rendering; the fresh randomized matrix is generated once per attempt and is not regenerated by `getData()` or later renders.
- Matrix selection is again a simple Foundry click → `isAllowed()` validation → buffer/path update → synchronous sequence detection → normal Application render.
- GM-authoritative one-time reward verification and chat posting now settle asynchronously after a sequence is marked cracked, so network/chat latency cannot block or reorder the next legal row/column selection.
- Sequence crack chat is posted immediately; payload settlement is posted separately when the GM-authoritative reward result returns.
- Portable storage, saved-puzzle scope conversion, binding migration/cleanup, fresh matrices, repeatable payloads, reward-claim reset, Netrunner enforcement, and CitiNet outcome metadata are unchanged.
- No puzzle, binding, storage, or reward-claim migration is required from beta.4.

## 1.1.0-beta.4 — 2026-09-05

- Hardened the player matrix against stale cyan-path UI after beta.3 live testing.
- The visible matrix route is now synchronized directly in the current DOM immediately after every accepted selection instead of relying on Foundry's asynchronous Application rerender to catch up.
- Cells outside the authoritative legal route are disabled and cannot enter the matrix click queue; stale/invalid UI clicks are ignored instead of generating a misleading `Invalid breach path` warning.
- Buffer slots update synchronously with the same path state, while the normal render still refreshes solved-sequence/reward presentation after asynchronous work completes.
- No puzzle, binding, reward-claim, or storage migration is required from beta.3.

## 1.1.0-beta.3 — 2026-09-05

- Fixed a matrix input race where a correct next row/column selection could be rejected as **Invalid breach path** while the previous click was still waiting on asynchronous chat or GM-authoritative reward verification.
- Matrix clicks are now serialized in input order, so rapid player clicks cannot overtake one another.
- The first selected hex now advances timer/path state immediately; breach-start chat posting no longer blocks that state change.
- The matrix re-renders immediately after each accepted selection, before reward/chat settlement, keeping cyan allowed-cell highlighting synchronized with the authoritative path validator.
- No puzzle, binding, reward-claim, or storage migration is required from beta.2.

## 1.1.0-beta.2 — 2026-09-05

- Fixed saved-puzzle Storage Scope conversion. A loaded puzzle now keeps its persisted scope separate from its pending target scope until Save confirms the move.
- Added an explicit confirmation when moving Scene-local → Portable or Portable → Scene-local; one-time reward claims migrate with the puzzle.
- Every live breach attempt now receives a fresh runtime-generated matrix. The matrix saved in GM Config is a preview/sample; Emergency Reset still rebuilds it again.
- Added GM-authoritative one-time reward claims to prevent repeatedly reopening the same breach for duplicate Eurobucks, Items, or RollTable data.
- Added a per-sequence **Repeatable payload** option for intentionally reusable rewards/data. Existing sequences default to one-time rewards.
- GM Preview is now non-destructive for rewards: it neither grants payloads nor consumes one-time claims.
- Added **Reset Reward Claims** and claim counters to the GM editor for deliberate re-arming/testing.
- Portable reward claims follow the puzzle across Scenes; Scene-local claims remain tied to their Scene. Deleting a puzzle also cleans its stored claims.
- Added `sceneId` to the `closeHBLPlayerApp` result payload.
- Kept v1.0.5 compatibility: existing puzzles normalize cleanly and old Tile bindings remain Scene-local unless explicitly moved.

## 1.1.0-beta.1 — 2026-09-05

- Added **Portable (World)** breach puzzles for laptops, carried devices, recurring props, and other breaches that need to move between Scenes.
- Scene-local storage remains the default and existing v1.0.5 puzzles/bindings remain scene-local without migration.
- Added a hidden world-level puzzle library backed by a Foundry world setting.
- Added **Storage Scope** controls to the GM editor and combined Scene/Portable library browsing.
- Portable Tile bindings no longer reject activation after a Scene change.
- Binding flags now record `scope` and use binding version 3.
- Changing a saved puzzle from Scene-local to Portable migrates matching bindings to world scope.
- Changing a Portable puzzle back to Scene-local keeps bindings on the active Scene and removes off-scene portable bindings.
- Deleting a Portable puzzle removes its portable bindings across all Scenes.
- Added `listWorldPuzzles()` and explicit `{ scope: "world" }` support to the public API.
- Added `puzzleScope` to the `closeHBLPlayerApp` result payload for CitiNet/companion-module integrations.
- Reworked README into a GitHub-oriented Quick Start with portable-device workflow, install/update guidance, troubleshooting, rules, API, and hook documentation.

## 1.0.5 — 2026-08-28

Verification candidate for the CitiNet/companion-module close-hook integration.

- Added explicit player-run outcomes: `success`, `partial`, `failure`, and `aborted`.
- Cracking one or more but not all sequences is now reported as **partial success**; cracking every sequence is **full success**. The established rule that one cracked sequence secures its payload/reward remains unchanged.
- Manual close after securing at least one sequence reports `partial`; manual close before securing a sequence reports `aborted`.
- `closeHBLPlayerApp` now fires after `super.close()` completes rather than before the Foundry window closes.
- The hook still passes the app instance first for compatibility and now passes a second `resultData` argument containing outcome, reason, puzzle/actor identifiers, solved counts/IDs, and GM-preview state.
- Added a one-shot guard so the close hook cannot fire twice for the same player app instance.
- Added `relationships.systems` for `cyberpunk-red-core` with minimum/verified `0.92.1`, plus a recommendation for Monk's Active Tile Triggers.
- Synchronized the manifest and README to v1.0.5 verification-candidate status.
- No puzzle-data or Tile-binding migration is required.

## 1.0.4 — 2026-08-14

Helper Macro icon path hotfix.

- Replaced the nonexistent `icons/svg/circuit.svg` helper Macro image with `systems/cyberpunk-red-core/icons/compendium/gear/computer.svg`.
- The GM **Create Helper Macro** button now displays the same Cyberpunk RED computer icon for consistency.
- Pressing **Create Helper Macro** also updates the image on an existing helper Macro, so no Macro deletion is required.
- No puzzle-data or Tile-binding migration is required.

## 1.0.3 — 2026-08-11

Stable Monk's Active Tile Triggers helper compatibility repair.

- The generated helper no longer depends on the `game.hexcodebreach` compatibility alias.
- The helper now calls `game.modules.get("hexcode-breach-lite").api.openBound(...)` directly, matching the proven helper pattern used by the user's other Foundry modules.
- The helper forwards Monk's `tile`, `token`, `actor`, and `args` values and does not use top-level `await`.
- Retains `game.hexcodebreach` only as a backwards-compatibility alias.
- If an older helper Macro is already malformed, delete it once and recreate it from the GM Config window.
- No puzzle-data or Tile-binding migration is required.

## 1.0.2 — 2026-08-11

Stable Monk's Active Tile Triggers v12 helper repair.

- Replaced the generated multiline helper with a validator-safe one-line Script Macro.
- Uses Monk's v12 named Macro scope (`tile`, `token`, `actor`, `args`) instead of treating `args` as the trigger context.
- Added an API-ready guard and a clear warning when the helper is run outside Monk's Active Tile Triggers.
- Exposes `module.api`, `window.HexcodeBreachLite`, and `game.hexcodebreach` during both `init` and `ready` to avoid startup-order gaps.
- Removed automatic opening of the helper Macro sheet after creation/update.
- Added repair error handling for an already-corrupted helper Macro.
- No puzzle-data or Tile-binding migration is required from v1.0.0/v1.0.1.

## 1.0.1 — 2026-08-09

Stable hotfix for Monk's Active Tile Triggers integration.

- Fixed the generated helper Macro failing with `Hexcode Breach could not identify the triggering tile.`
- The helper now forwards Monk's `tile` context directly, alongside `args`, `token`, and `actor` when available.
- Made triggering-Tile resolution recursive so nested Monk's payload/context shapes can still resolve the bound Tile.
- Preserved scene-local binding and Netrunner-only live access.
- No puzzle-data migration is required from v1.0.0.

## 1.0.0 — 2026-08-02

First stable release.

- Promoted after successful separate Gamemaster and player-account testing.
- Supports custom 4×4–8×8 matrices and 4–14-slot buffers.
- Includes scene-local puzzle libraries and Tile bindings.
- Enforces Netrunner-only live entry with a GM Preview exception.
- Supports ordered sequences with repeated hexcodes.
- Includes one audited Emergency Reset that halves remaining time.
- Supports Eurobuck, Item, and RollTable rewards with player-visible payload names.
- Includes reliable puzzle, sequence, and stale binding deletion.

## 0.4.0-beta.1 — 2026-08-02

- First beta build.
- Added configurable 4×4–8×8 grids and 4–14 buffers.

## 0.3.4

- Corrected puzzle, sequence, and Tile-binding deletion.
- Added player-visible reward names.

## 0.3.3

- Enforced Netrunner access on all live entry points.
- Reserved role bypass for Save + GM Preview.
- Improved loaded reward visibility.

## 0.3.2

- Restored repeated hexcodes in sequences.

## 0.3.1

- Made sequence controls the source of the derived Hex Pool.

## 0.3.0

- Added clickable Hex Pool controls, scene puzzle library, reward browsers, Netrunner role checks, and Emergency Reset tracking.

## 0.2.x

- Added editable templates, timer-on-first-hex behavior, one-sequence success, Eurobuck rewards, RollTable data, and scene-bound Tile support.

## 0.1.x

- Initial Foundry-native proof of concept.
