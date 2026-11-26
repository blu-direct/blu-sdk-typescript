# CreateAgentResponse

## Example Usage

```typescript
import { CreateAgentResponse } from "@blu-direct/sdk/models/operations";

let value: CreateAgentResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key1": [
      "<value 1>",
    ],
    "key2": [
      "<value 1>",
      "<value 2>",
    ],
  },
  result: {
    id: "agent_12Rf",
    object: "agent",
    name: "<value>",
    instructions: "<value>",
    faq: [],
    pauseDurationSeconds: 617522,
    replyDelaySeconds: 7747.96,
    followUp: {
      enabled: false,
    },
    scheduleMessage: {
      enabled: false,
    },
    files: [],
    media: [
      {
        url: "https://general-pendant.net",
        type: "video",
        description: "and rapid desecrate till utterly however out lively",
      },
    ],
    phoneNumbers: [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    created: 239960,
  },
};
```

## Fields

| Field                                 | Type                                  | Required                              | Description                           |
| ------------------------------------- | ------------------------------------- | ------------------------------------- | ------------------------------------- |
| `headers`                             | Record<string, *string*[]>            | :heavy_check_mark:                    | N/A                                   |
| `result`                              | [models.Agent](../../models/agent.md) | :heavy_check_mark:                    | N/A                                   |