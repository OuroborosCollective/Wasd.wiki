# Areloria WASD Module Map

> Auto-generated module overview

## Module Summary

| Layer | Module Count |
|-------|-------------|
| Server | 1016 |
| Client 2D | 212 |
| Shared | 41 |

## System Graph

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

## Server Modules

### server/src

| Module | Path |
|--------|------|
| A I Service | `/server/src/ai/services/AIService.ts` |
| Oracle Endpoint | `/server/src/api/OracleEndpoint.ts` |
| Editor Routes | `/server/src/api/admin/editorRoutes.ts` |
| Admin Content Route | `/server/src/api/adminContentRoute.ts` |
| Admin Route | `/server/src/api/adminRoute.ts` |
| Agora Route | `/server/src/api/agoraRoute.ts` |
| Are Oracle Route | `/server/src/api/areOracleRoute.ts` |
| Are Replay Route | `/server/src/api/areReplayRoute.ts` |
| Are Shadow Log Route | `/server/src/api/areShadowLogRoute.ts` |
| Are Validation Route | `/server/src/api/areValidationRoute.ts` |
| Asset Brain Route | `/server/src/api/assetBrainRoute.ts` |
| Asset Pipeline Route | `/server/src/api/assetPipelineRoute.ts` |
| Auction Route | `/server/src/api/auctionRoute.ts` |
| Auth Route | `/server/src/api/authRoute.ts` |
| Character Route | `/server/src/api/characterRoute.ts` |

*... and 1001 more modules*

---

**Generated:** 2026-06-06T13:55:28.356Z
