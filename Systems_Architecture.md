# Areloria WASD Systems Architecture

> Auto-generated architecture overview

## System Diagram

```mermaid
graph TD
    subgraph "Server (@wasd/server)"
        S_AICommandMapper["A I Command Mapper"]
        S_AIDecisionRules["A I Decision Rules"]
        S_AIHealBridge["A I Heal Bridge"]
        S_AILocalLearningStore["A I Local Learning Store"]
        S_AIReasoningCore["A I Reasoning Core"]
        S_AISafetyFilter["A I Safety Filter"]
        S_AIService["A I Service"]
        S_AIServicetypes["A I Service.types"]
        S_AIServiceSkillTool["A I Service Skill Tool"]
        S_AutonomousBugfixAgent["Autonomous Bugfix Agent"]
        S_MiniMaxtypes["Mini Max.types"]
        S_MiniMaxClient["Mini Max Client"]
        S_Index["Index"]
        S_AIService["A I Service"]
        S_OracleEndpoint["Oracle Endpoint"]
        S_EditorRoutes["Editor Routes"]
        S_AdminContentRoute["Admin Content Route"]
        S_AdminRoute["Admin Route"]
        S_AgoraRoute["Agora Route"]
        S_ApiRouteKit["Api Route Kit"]
    end

    subgraph "Client 2D (@wasd/client-2d)"
        C_AREHeartbeatPanel["A R E Heartbeat Panel"]
        C_App["App"]
        C_ArelorianStitchHud["Arelorian Stitch Hud"]
        C_CyberZenLoginGate["Cyber Zen Login Gate"]
        C_DeterministicWorldIsoApp["Deterministic World Iso App"]
        C_DeterministicWorldIsoAppFuture["Deterministic World Iso App Future"]
        C_DeterministicWorldIsoAppHudBridge["Deterministic World Iso App Hud Bridge"]
        C_KenneyUiLiveSkinBadge["Kenney Ui Live Skin Badge"]
        C_LiveAuthoritativeWorld2D["Live Authoritative World2 D"]
        C_LiveRealityBridge["Live Reality Bridge"]
        C_MobileMovePad["Mobile Move Pad"]
        C_ModuleRegistry["Module Registry"]
        C_ModuleRegistryPanel["Module Registry Panel"]
        C_PixiModuleInspector["Pixi Module Inspector"]
        C_SelfHealWorkshopPanel["Self Heal Workshop Panel"]
    end

    subgraph "Shared (@wasd/shared)"
        P_AREEngineBox["A R E Engine Box"]
        P_FixedPoint["Fixed Point"]
        P_GuildSovereigntyEngine["Guild Sovereignty Engine"]
        P_AreTime["Are Time"]
        P_AREStateCompiler["A R E State Compiler"]
        P_Index["Index"]
        P_Constants["Constants"]
        P_AREEngineBox["A R E Engine Box"]
        P_Index["Index"]
        P_Intents["Intents"]
    end
```

## Runtime Architecture

```
Browser Client (3D/2D)
         │
         ▼
    Nginx Gateway
         │
         ▼
   WebSocket Server (10Hz)
         │
    ┌────┴────┐
    ▼         ▼
 Game Loop  Persistence
 (WorldTick) (Supabase/Redis)
```

## Key Systems

### WorldTick (10Hz Simulation)

- **File**: `server/src/core/WorldTick.ts`
- **Cadence**: 100ms per tick
- **Responsibility**: Advances simulation, processes events, broadcasts state

### ARE Determinism Gate

- **Files**: `server/src/core/determinism/*.ts`
- **Responsibility**: Enforce deterministic simulation (no Math.random, Date.now in sim paths)

### Manifest System

- **Files**: `server/src/core/manifest/*.ts`
- **Responsibility**: Deterministic state hash chain for client sync

### WebSocket Networking

- **File**: `server/src/networking/WebSocketServer.ts`
- **Responsibility**: Real-time player communication

## Module Overview

| Layer | Modules |
|-------|--------|
| Server | 1499 |
| Client 2D | 319 |
| Shared | 52 |

### Server Architecture

#### /server

| Module | Exports |
|--------|---------|
| A I Command Mapper | 2 |
| A I Decision Rules | 1 |
| A I Heal Bridge | 1 |
| A I Local Learning Store | 4 |
| A I Reasoning Core | 1 |
| A I Safety Filter | 1 |
| A I Service | 1 |
| A I Service.types | 9 |
| A I Service Skill Tool | 5 |
| Autonomous Bugfix Agent | 3 |

*... and 1489 more*

---

**Generated**: 2026-09-09T07:40:23.274Z
