# Areloria WASD Module Map

> Auto-generated module overview

## Module Summary

| Layer | Module Count |
|-------|-------------|
| Server | 1503 |
| Client 2D | 319 |
| Shared | 52 |

## System Graph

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

## Server Modules

### server/src

| Module | Path |
|--------|------|
| A I Command Mapper | `/server/src/ai/AICommandMapper.ts` |
| A I Decision Rules | `/server/src/ai/AIDecisionRules.ts` |
| A I Heal Bridge | `/server/src/ai/AIHealBridge.ts` |
| A I Local Learning Store | `/server/src/ai/AILocalLearningStore.ts` |
| A I Reasoning Core | `/server/src/ai/AIReasoningCore.ts` |
| A I Safety Filter | `/server/src/ai/AISafetyFilter.ts` |
| A I Service | `/server/src/ai/AIService.ts` |
| A I Service.types | `/server/src/ai/AIService.types.ts` |
| A I Service Skill Tool | `/server/src/ai/AIServiceSkillTool.ts` |
| Autonomous Bugfix Agent | `/server/src/ai/AutonomousBugfixAgent.ts` |
| Mini Max.types | `/server/src/ai/MiniMax.types.ts` |
| Mini Max Client | `/server/src/ai/MiniMaxClient.ts` |
| Index | `/server/src/ai/index.ts` |
| A I Service | `/server/src/ai/services/AIService.ts` |
| Oracle Endpoint | `/server/src/api/OracleEndpoint.ts` |

*... and 1488 more modules*

---

**Generated:** 2026-09-19T19:03:09.064Z
