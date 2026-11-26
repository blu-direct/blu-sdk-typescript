# AgentSimulation

## Example Usage

```typescript
import { AgentSimulation } from "@blu-direct/sdk/models";

let value: AgentSimulation = {
  object: "agent_simulation",
  agent: "<value>",
  tier: "avancado",
  reply: "<value>",
  actions: [
    {
      tool: "<value>",
      input: "<value>",
      webhook: null,
    },
  ],
};
```

## Fields

| Field                                                                                                 | Type                                                                                                  | Required                                                                                              | Description                                                                                           |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `object`                                                                                              | *"agent_simulation"*                                                                                  | :heavy_check_mark:                                                                                    | N/A                                                                                                   |
| `agent`                                                                                               | *string*                                                                                              | :heavy_check_mark:                                                                                    | N/A                                                                                                   |
| `tier`                                                                                                | [models.Tier](../models/tier.md)                                                                      | :heavy_check_mark:                                                                                    | O nível do agente usado na simulação, que decide os recursos dele.                                    |
| `reply`                                                                                               | *string*                                                                                              | :heavy_check_mark:                                                                                    | A resposta. Nula quando o agente não responderia.                                                     |
| `actions`                                                                                             | [models.Action](../models/action.md)[]                                                                | :heavy_check_mark:                                                                                    | As ferramentas que o agente usaria, como agendar uma mensagem ou chamar um webhook. Nada é executado. |