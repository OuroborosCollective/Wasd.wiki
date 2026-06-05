# System Status

> Live status from PROJECT_STATUS_2026.md

| Item | Status |
|------|--------|
| Monorepo layout | `client/` (Vite + Babylon.js), `client-2d/` (PixiJS v7 + React), `server/` (Express + WebSocket), `game-data/` (authoritative JSON content) |
| Main server loop | `server/src/core/WorldTick.ts` at ~100 ms sim tick |
| Main client entry | `client/src/main.ts` |
| 2D client entry | `apps/client-2d/src/App.tsx` |
| Primary rendering (3D) | Babylon.js (`@babylonjs/core` + loaders + materials + addons) |
| Primary rendering (2D) | PixiJS v7 + React UI (`apps/client-2d/`) |
| Networking | WebSocket (`ws`) via `server/src/networking/WebSocketServer.ts` |
| **Manifest System** | Deterministic server-authoritative state via hash chain in `server/src/core/manifest/`; client divergence detection in `apps/client-2d/src/manifest/`; resync API at `/api/manifest/*` |
| Data content root | `game-data/` by default, optional published pack via `USE_PUBLISHED_CONTENT` / `CONTENT_PACK_DIR` |

| Item | Status |
|------|--------|
| Server auth verification | Supabase JWT flow (`USE_SUPABASE_WS_LOGIN`, `REQUIRE_SUPABASE_AUTH`, guest/dev toggles) |
| Client auth provider | `VITE_AUTH_PROVIDER` supports `supabase` or `none`; auto mode resolves to Supabase if `VITE_SUPABASE_*` is configured |
| Persistence drivers | `PERSISTENCE_DRIVER`: `auto` / `postgres` / `file` (auto prefers Postgres if DB configured, else JSON fallback) |
| JSON fallback | `PLAYER_SAVE_FILE` (default under `data/`) |
| Redis usage | Optional (`ioredis`) for cache/chat relay paths, graceful fallback when unset |
| Health endpoint | `GET /health` includes auth, persistence, playtester, self-healing, and content-root summary |

| Domain | Live status |
|--------|-------------|
| Players/combat | Player movement, target selection, attack handling, skill usage, cooldown/mana flow, death/respawn are wired in `WorldTick` + combat/skill modules |
| Inventory/equipment/loot | Inventory stacks, equip/unequip, loot drop + pickup and sync are active |
| **Anti-Ninja Loot Lock** | Loot ownership with 60-second kill lock (600 ticks at 10Hz); `LootDirector` enforces causality guard via `ownerId` + `lockedUntilTick` |
| **Player Stats Sync** | Server-authoritative XP/level tracking via `PlayerStatsDirector`; RuneScape XP formula (50 × level^1.4); `player_stats_snapshot` broadcast via WebSocket |
| Quest system | Quest start/progression/sync and talk/collect/combat updates are active |
| Questline system | Questline engine + bridge and unlock propagation are wired |
| NPC runtime | `NPCSystem` + memory cache/persistence + relationships + proactive chat are wired |
| Ouroboros agents | `OuroborosEngine` is instantiated and ticked from `WorldTick` |
| World systems | Chunks, observers, world objects, weather/time, terrain adapters are wired |
| Resource entities | Deterministic RESOURCE entities with KAPPA-grid alignment via `ChunkModificationDirector` + `ResourcePopulator` |
| Storage system | `StorageEntity` entities with inventory, `open_storage`/`transfer_item` handlers in WorldTick |
| Warfront | `WarfrontSystem` lifecycle, status pushes, reward claims are wired |
| World boss | `WorldBossDungeonSystem` encounter flow and ranking summaries are wired |
| Vote system | Vote banner/session/status and reward claims are wired |
| Crafting | Crafting system is wired through server message handlers |
| Admin content tools | `/api/admin/content/*` routes + `/admin-content.html` are active |

| Item | Status |
|------|--------|
| Playtester runtime | `AutonomousPlaytester` enabled by `PLAYTESTER_ENABLED` |
| Monitor mode default | `PLAYTESTER_MONITOR_MODE=webrtc` |
| Viewer page | `/playtester-monitor.html` (lightweight stream viewer) |
| Publisher page | `/playtester-render-publisher.html` (render publisher) |
| Signaling | `PlaytesterWebRTCSignaling` at `PLAYTESTER_MONITOR_SIGNAL_PATH` |
| Legacy dev mode | Optional `?mode=local3d` path kept as dev-only fallback |

| Integration | Status |
|------------|--------|
| Quest Echo Director | Active via `GameplayFusionDirector` + `WorldTick.tickFusionIntegrations()`; generates quest echo beacons from active quest context |
| Adaptive Quest Scene Profiles | Active via `GameplayFusionDirector` adaptive profile/override logic; hooked into NPC/world object GLB resolution |
| Construction Contracts | Active contract lifecycle from admin model needs to NPC assignment/completion flow |
| Scope | Applies outside playtester as part of live autonomous NPC runtime tick |

---

**Last Updated:** 2026-06-05
**Commit:** `0605f3aa`
