# CreateAgentMessageResponse

## Example Usage

```typescript
import { CreateAgentMessageResponse } from "@blu-direct/sdk/models/operations";

let value: CreateAgentMessageResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key1": [],
    "key2": [],
  },
  result: {
    object: "agent_message",
    chat: "<value>",
    phoneNumber: "338.785.8952 x89272",
    status: "sent",
    text: "<value>",
    messages: [
      "<value 1>",
      "<value 2>",
    ],
    usedFallback: false,
    skipReason: "operator_answering",
  },
};
```

## Fields

| Field                                                | Type                                                 | Required                                             | Description                                          |
| ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- |
| `headers`                                            | Record<string, *string*[]>                           | :heavy_check_mark:                                   | N/A                                                  |
| `result`                                             | [models.AgentMessage](../../models/agent-message.md) | :heavy_check_mark:                                   | N/A                                                  |