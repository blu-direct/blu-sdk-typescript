# SimulateAgentRequest

## Example Usage

```typescript
import { SimulateAgentRequest } from "@blu-direct/sdk/models/operations";

let value: SimulateAgentRequest = {
  agent: "agent_k3Vb7",
  body: {
    messages: [
      {
        role: "contact",
        content: "<value>",
      },
    ],
  },
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   | Example                                                                                       |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `agent`                                                                                       | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           | agent_k3Vb7                                                                                   |
| `body`                                                                                        | [operations.SimulateAgentRequestBody](../../models/operations/simulate-agent-request-body.md) | :heavy_check_mark:                                                                            | N/A                                                                                           |                                                                                               |