# SimulateAgentResponse

## Example Usage

```typescript
import { SimulateAgentResponse } from "@blu-direct/sdk/models/operations";

let value: SimulateAgentResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
    "key1": [],
  },
  result: {
    object: "agent_simulation",
    agent: "<value>",
    tier: "enterprise",
    reply: "<value>",
    actions: [
      {
        tool: "<value>",
        input: "<value>",
        webhook: null,
      },
    ],
  },
};
```

## Fields

| Field                                                      | Type                                                       | Required                                                   | Description                                                |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| `headers`                                                  | Record<string, *string*[]>                                 | :heavy_check_mark:                                         | N/A                                                        |
| `result`                                                   | [models.AgentSimulation](../../models/agent-simulation.md) | :heavy_check_mark:                                         | N/A                                                        |