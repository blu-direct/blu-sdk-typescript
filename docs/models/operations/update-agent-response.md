# UpdateAgentResponse

## Example Usage

```typescript
import { UpdateAgentResponse } from "@blu-direct/sdk/models/operations";

let value: UpdateAgentResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
  },
  result: {
    id: "agent_12Rf",
    object: "agent",
    name: "<value>",
    instructions: "<value>",
    faq: [
      {
        question: "<value>",
        answer: "<value>",
      },
    ],
    pauseDurationSeconds: 953707,
    replyDelaySeconds: 5865.65,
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
    created: 730002,
  },
};
```

## Fields

| Field                                 | Type                                  | Required                              | Description                           |
| ------------------------------------- | ------------------------------------- | ------------------------------------- | ------------------------------------- |
| `headers`                             | Record<string, *string*[]>            | :heavy_check_mark:                    | N/A                                   |
| `result`                              | [models.Agent](../../models/agent.md) | :heavy_check_mark:                    | N/A                                   |