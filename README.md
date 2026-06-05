# TurboQuant Core

Quantum-classical hybrid scoring engine for the Sovereign Prediction Engine.

## Role
Provides quantum-enhanced scoring for:
- Credit/tradeline scoring (via WealthBridge Tradeline MCP)
- ICP Caffeine Agent prediction input
- Portfolio risk scoring
- CBI Insights correlation engine

## Port: 7770

## Architecture
```
Input Data → Classical Preprocessing → Quantum Circuit → Classical Postprocessing → Score
```

## SAP Integration
Node ID: `turboqaunt-core`
Managed by: DeepFlex Supervisor (port 8000)
Feeds into: qre-agent-platform (ICP Caffeine Agent)
