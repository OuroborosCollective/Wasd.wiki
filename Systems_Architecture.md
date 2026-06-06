# Areloria WASD Systems Architecture

> Auto-generated architecture overview

## System Diagram

```mermaid
graph TD
    subgraph "Server (@wasd/server)"
        S_AIService["A I Service"]
        S_OracleEndpoint["Oracle Endpoint"]
        S_EditorRoutes["Editor Routes"]
        S_AdminContentRoute["Admin Content Route"]
        S_AdminRoute["Admin Route"]
        S_AgoraRoute["Agora Route"]
        S_AreOracleRoute["Are Oracle Route"]
        S_AreReplayRoute["Are Replay Route"]
        S_AreShadowLogRoute["Are Shadow Log Route"]
        S_AreValidationRoute["Are Validation Route"]
        S_AssetBrainRoute["Asset Brain Route"]
        S_AssetPipelineRoute["Asset Pipeline Route"]
        S_AuctionRoute["Auction Route"]
        S_AuthRoute["Auth Route"]
        S_CharacterRoute["Character Route"]
        S_ChatRoute["Chat Route"]
        S_Client2dAssetUploadRoute["Client2d Asset Upload Route"]
        S_CollectiveIngressRoute["Collective Ingress Route"]
        S_EditorRoutes["Editor Routes"]
        S_FinanceRoute["Finance Route"]
    end

    subgraph "Client 2D (@wasd/client-2d)"
        C_AREHeartbeatPanel["A R E Heartbeat Panel"]
        C_App["App"]
        C_ArelorianStitchHud["Arelorian Stitch Hud"]
        C_CyberZenLoginGate["Cyber Zen Login Gate"]
        C_DeterministicWorldIsoApp["Deterministic World Iso App"]
        C_KenneyUiLiveSkinBadge["Kenney Ui Live Skin Badge"]
        C_LiveRealityBridge["Live Reality Bridge"]
        C_MobileMovePad["Mobile Move Pad"]
        C_ModuleRegistry["Module Registry"]
        C_ModuleRegistryPanel["Module Registry Panel"]
        C_PixiModuleInspector["Pixi Module Inspector"]
        C_SelfHealWorkshopPanel["Self Heal Workshop Panel"]
        C_ViewportController["Viewport Controller"]
        C_WorldHeartMonitor["World Heart Monitor"]
        C_AssetManifest["Asset Manifest"]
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
        P_FixedPoint["Fixed Point"]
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
| Server | 1019 |
| Client 2D | 213 |
| Shared | 41 |

### Server Architecture

#### /server

| Module | Exports |
|--------|---------|
| A I Service | 1 |
| Oracle Endpoint | 0 |
| Editor Routes | 1 |
| Admin Content Route | 1 |
| Admin Route | 1 |
| Agora Route | 1 |
| Are Oracle Route | 1 |
| Are Replay Route | 1 |
| Are Shadow Log Route | 1 |
| Are Validation Route | 1 |

*... and 1009 more*

---

**Generated**: 2026-06-06T19:56:46.577Z
