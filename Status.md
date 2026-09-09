# System Status

> Live status from PROJECT_STATUS_2026.md

| Item | Status |
|------|--------|
| Monorepo layout | `client/` (Vite + Babylon.js), `apps/client-2d/` (PixiJS v7 + React), `server/` (Express + WebSocket), `game-data/` (authoritative JSON content) |
| Main server loop | `server/src/core/are/WorldTickThinShell.ts` owns the authoritative 100 ms / 10 Hz cadence and executes `TickSystemRegistry` |
| 10 Hz failure-family evidence | `TickFailureFamilyRuntime` derives bounded runtime-source/system/state/determinism/persistence/ordering families at their real tick origin; same-context execution reruns are default-denied and only explicit retry-safe diagnostic systems may opt in |
| Main client entry | `client/src/main.ts` |
| 2D client entry | `apps/client-2d/src/App.tsx` |
| Primary rendering (3D) | Babylon.js (`@babylonjs/core` + loaders + materials + addons) |
| Primary rendering (2D) | PixiJS v7 + React UI. Active `/2d` uses `LiveAuthoritativeWorld2D`: live actors come from server heartbeat/tick state; static terrain/roads/buildings/props use `LiveAssetWorldSurface` with the real merged manifest and server-seeded `OuroborosWorldDirectorV1` projection provenance from `/health/world-projection`. |
| Networking | WebSocket (`ws`) via `server/src/networking/WebSocketServer.ts` |
| Manifest System | Deterministic server-authoritative state via hash chain in `server/src/core/manifest/`; client divergence detection in `apps/client-2d/src/manifest/`; resync API at `/api/manifest/*` |
| Data content root | `game-data/` by default, optional published pack via `USE_PUBLISHED_CONTENT` / `CONTENT_PACK_DIR` |

| Item | Status |
|------|--------|
| Server auth verification | Supabase JWT flow with guest/dev toggles. Public release lockdown tracked by #2040. |
| Client auth provider | `VITE_AUTH_PROVIDER` supports `supabase` or `none`; auto mode resolves to Supabase if configured. |
| Persistence drivers | `PERSISTENCE_DRIVER`: `auto` / `postgres` / `file`. Backup/restore proof tracked by #2039. |
| JSON fallback | `PLAYER_SAVE_FILE` default under `data/`. |
| Redis usage | Optional (`ioredis`) for cache/chat relay paths, graceful fallback when unset. |
| Health endpoint | `GET /health` includes auth, persistence, playtester, self-healing and content-root summary. Release observability tracked by #2049. |

| Domain | Live status |
|--------|-------------|
| Players/combat | Movement, target selection, attack handling, skill usage, cooldown/mana flow, death/respawn are wired. Balance/UI hardening remains open. |
| Inventory/equipment/loot | Inventory stacks, equip/unequip, loot drop + pickup and sync are active. |
| Canonical loot truth | Production path is `LootDirector -> ProceduralLootMachine -> loot_delta`. Inventory-Consumption trägt persistente Loot-Origins; bei vollständig abgelehntem Inventar-Delta übernimmt ausschließlich der serverseitige WorldDrop-Consumer. Ein Defeat→Delta→Inventory→Restart-Replay-Test deckt den Pfad ab. Legacy `LootSystem` ist quarantined. |
| Player Stats Sync | Server-authoritative XP/level tracking via `PlayerStatsDirector`; `player_stats_snapshot` broadcast via WebSocket. Draft PR #2579 unifies skill progression on an exact cap-free integer core with schema-2 decimal-string persistence and preserves the documented `floor(50 * level^1.4)` curve. This remains a tested candidate, not production truth, until merge plus revision-bound runtime readback. |
| Quest system | Quest start/progression/sync and talk/collect/combat updates are active. |
| Questline system | Questline engine + bridge and unlock propagation are wired. |
| NPC runtime | `NPCSystem`, memory cache/persistence, relationships, proactive chat and game-data loading are wired. |
| Living Duden / NPC speech | Runtime language content loads from `game-data/language`; 2D NPC interaction emits runtime dialogue packets. |
| Lineage runtime | FamilyHouseRegistry, birth journal, replay, LineageTickRunner, snapshot bridge and visible-POI runtime provider exist. |
| Lineage worldSurface | Server projects houses/nodes into `liveGameplaySnapshot.worldSurface`; 2D renders markers; PR #2484 verbindet dieselben read-only Fakten mit Babylon-Minimap und 3D-Objekten. Browser-Paritätsevidence bleibt als Abschluss von #2046 erforderlich. |
| Ouroboros agents | `OuroborosEngine` is instantiated and ticked from the ARE tick registry. |
| World systems | Chunks, observers, world objects, weather/time and terrain adapters are wired. |
| Resource entities | Deterministic resource nodes and chunk coordinates are wired; remaining deterministic audit cleanup tracked by #2041. |
| Storage system | `StorageEntity` entities with inventory, `open_storage`/`transfer_item` handlers in WorldTick. |
| Warfront | `WarfrontSystem` lifecycle, status pushes and reward claims are wired. |
| World boss | `WorldBossDungeonSystem` encounter flow and ranking summaries are wired. |
| Vote system | Vote banner/session/status and reward claims are wired. |
| Crafting | Server-authoritative starter crafting loop is wired and visible in snapshots/UI. |
| Admin content tools | `/api/admin/content/*` routes + `/admin-content.html` are active. |

| Integration | Status | Authority boundary |
|---|---|---|
| Amplitude | AIM-130 integration candidate on a dedicated branch. The observer consumes immutable `ServerCanonicalIntent` projections only after `CanonicalIntentIntake.record()`, pseudonymizes actor identity, uses a bounded queue and reports sent/failed/dropped diagnostics. Live ingestion is **not yet proven**; connected Amplitude currently exposes only the auto-created `default` project (`850948`) with no WASD events. | No telemetry value may affect TickSystem, canonical ordering, reducers, manifests, persistence or world hash. Missing credentials disable the observer. |
| QuickNode | AIM-131 pending. Connector authentication currently fails with HTTP 403, so no endpoint/runtime claim exists. | Planned read-only attestation side-channel only (`eth_chainId`, `eth_blockNumber`); no signing, transaction submission or gameplay authority. |
| WASD → Aurion source ledger | `.github/workflows/wasd-aurion-source-ledger.yml` hashes the exact `server/src` source revision on a six-hour cadence and can be called by Aurion as a reusable workflow. The output is source evidence only, not a migration success claim. | The workflow has `contents: read`, opens no production database connection, performs no data/schema writes, and explicitly requires a separate owner-approved Aurion plan for backfills, journal repair, schema application, or deployment. |
| Aurion NPC memory source (AIM-292) | WASD owns the migrated NPC/merchant rules and bounded working, episodic, semantic and procedural memory. The exact-commit capsule bundles validation, strict declarations, source hashes and output hashes. | AIM-292 consumer, production migration/readback and authenticated AX1 gates are complete. AIM-293 source work adds a rule-gated action intent/lease contract; its Aurion transaction, consent and browser evidence remain separate. See [contract](AURION_NPC_MEMORY_CAPSULE.md). |

| Issue | Purpose |
|---:|---|
| #2038 | Repeatable production deploy and live verification gate |
| #2039 | Persistence backup and restore proof |
| #2040 | Production auth and session hardening |
| #2041 | Remaining deterministic audit violations |
| #2042 | Mobile and browser performance budget |
| #2043 | Player-facing UI coverage for critical gameplay |
| #2044 | Audited release content pack and asset license proof |
| #2045 | Required full-loop E2E and release smoke gate |
| #2046 | Render lineage worldSurface in the 3D client; der aktuelle serverautoritativ abgeleitete Adapterpfad liegt in PR #2484, finale Browser-Paritätsevidence bleibt offen |
| #2050 | Runtime civic state from tick and house data |
| #2047 | Runtime market pricing from resource state |
| #2048 | Item provenance, trading and anti-duplication audit |
| #2049 | Runtime observability and release SLO dashboard |

---

**Last Updated:** 2026-09-09
**Commit:** `b54eb964`
