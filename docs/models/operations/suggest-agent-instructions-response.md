# SuggestAgentInstructionsResponse

## Example Usage

```typescript
import { SuggestAgentInstructionsResponse } from "@blu-direct/sdk/models/operations";

let value: SuggestAgentInstructionsResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
    "key1": [
      "<value 1>",
    ],
  },
  result: {
    object: "agent_instruction_suggestions",
    agent: "<value>",
    topics: [
      {
        title: "<value>",
        body: "<value>",
        reason: "<value>",
      },
    ],
    conversations: 144619,
  },
};
```

## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `headers`                                                                           | Record<string, *string*[]>                                                          | :heavy_check_mark:                                                                  | N/A                                                                                 |
| `result`                                                                            | [models.AgentInstructionSuggestions](../../models/agent-instruction-suggestions.md) | :heavy_check_mark:                                                                  | N/A                                                                                 |