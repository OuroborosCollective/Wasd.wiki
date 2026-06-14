# Project Roadmap

> Auto-generated from project documentation

**Status Document:** Project status — Areloria / Ouroboros (May 2026)

## Release Blockers

Tier A — release blockers

These block a public release tag.

| ID | Area | Release gap | Required outcome |
|---|---|---|---|
| A1 | Production deploy verification | VPS deploy is now proven healthy after the game-data mount fix, but release still needs repeatable deploy verification after each deploy. | One green deploy workflow plus one green final verification workflow against `arelorian.de`, `/`, `/portal`, `/health`, `/client-config.json`, and WebSocket upgrade. |
| A2 | Persistence + backups | Postgres migration, backup, restore, and rollback story must be operational, not only configurable. | Documented migration SOP, automated backup check, restore drill, and JSON fallback policy. |
| A3 | Auth/session hardening | Supabase is the live path, but public launch needs strict session rules and dev bypass lockdown. | Production env rejects unintended guest/dev auth; rate limits and session expiry are tested. |
| A4 | Deterministic simulation hardening | All Level A/B combat, loot, oracle, warfront, boss, and gameplay-result paths must avoid hidden wall-clock/randomness. | Determinism gate passes for simulation-critical paths; exceptions are documented and reviewed. |
| A5 | Mobile performance | Android/tablet/browser startup and runtime cost must stay stable with real assets. | Measured FPS/memory/startup budget, chunk loading budget, and fallback quality levels. |
| A6 | Player-facing UI coverage | Many systems exist server-side, but not every critical action has clear player UI. | Quest tracker, map, settings, combat log, inventory/equipment, storage, crafting, voting, warfront, boss, and death/respawn flows usable without dev knowledge. |
| A7 | Release content pack | Placeholder or broken assets must not be part of the first public impression. | Audited `published-content/current` pack with model-path audit green and asset licenses tracked. |
| A8 | Smoke/E2E release gate | Full-loop smoke coverage now exists, but release still requires it to run as a stable required gate on every release candidate. | `pnpm run build`, `pnpm run guard:all`, model audit, unit tests, E2E smoke, deploy verification, and live health checks are green on the release commit. |

---

## Major Systems

Tier B — major open work

These do not necessarily block a closed alpha, but they define whether the project feels like a real MMORPG instead of a tech demo.

| System | Current | Remaining |
|---|---|---|
| Combat and skills | Server-authoritative combat, skills, cooldown/mana, loot and respawn are wired. | Balance stamina/mana/XP curves, improve combat feedback, revive/party edge cases, boss telegraphs, and combat log clarity. |
| Quest and questlines | Quest/questline systems are active, with fusion echo hooks. | Add richer objective summaries, map pins, quest tracker, branching outcomes, and QA fixtures for multi-step chains. |
| NPC autonomy | NPC system, memory, relationships, proactive chat, personality beta, game-data loading, Living Duden speech path, and deterministic genealogy (FamilyHouseRegistry) exist. | Expand deterministic behavior scenarios, bounded shared memory, reputation effects, refusal/help rules, faction memory, and large-NPC load budgets. |
| Civilization | Bible defines guild -> village -> city -> kingdom -> nation and equal NPC/player civic rights. | Implement settlement lifecycle, law/tax/election flows, NPC/player political parity, territory/biome borders, and protected structure policies. |
| Economy and Matrix Energy | Economy/Matrix are design pillars; construction contracts are active. | Implement deterministic local markets, scarcity pricing, taxes, trade routes, Matrix Energy sinks/sources, and public works budget flow. |
| World systems | Chunks, resources, weather/time, terrain adapters, world objects, warfronts, and bosses are wired. | Expand biome depth, dungeon templates, ecological pressure, migration triggers, world boss distance constraints, and streaming boundary tests. |
| Crafting/storage/trading | Crafting and storage handlers are wired. | Finish UI, permissions, recipe discovery, item provenance, player trading, anti-duplication checks, and audit logs. |
| Admin/GM content | Admin content API, content page, model needs, publish pack, and audits are active. | Improve audit transparency, content rollback, live moderation tools, edit history, and safe publish preview. |
| Playtester monitor | WebRTC viewer/publisher and signaling are shipped. | Add stream-health dashboard, alerting, run history, deterministic scenario packs, and release-report export. |
| Self-healing/runtime safeguards | Health endpoint includes self-healing summary; liveheal docs and patterns exist. | Tie safeguards to release dashboards, quarantine broken GLB/assets, add city-layout validators, and keep repair telemetry outside simulation truth. |
| Observability | `/health` exists and live VPS verification has proven content-root visibility. | Add SLOs for tick duration, WebSocket load, manifest divergence, playtester stream health, persistence failures, and asset audit failures. |

---

---

**Source:** docs/ROADMAP_TO_RELEASE.md, docs/PROJECT_STATUS_2026.md
**Generated:** 2026-06-14T21:01:08.004Z
