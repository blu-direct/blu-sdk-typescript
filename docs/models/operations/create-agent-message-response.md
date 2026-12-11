# CreateAgentMessageResponse

## Example Usage

```typescript
import { CreateAgentMessageResponse } from "@blu-direct/sdk/models/operations";

let value: CreateAgentMessageResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
    ],
    "key2": [
      "<value 1>",
    ],
  },
  result: {
    id: "amsg_3f9c0d2a1b4e5f6a7b8c9d0e",
    object: "agent_message",
    chat: "<value>",
    phoneNumber: "338.785.8952 x89272",
    status: "pending",
    instruction: "<value>",
    verbatim: {
      "key": "<value>",
    },
    followUp: false,
    fallbackText: "<value>",
    text: "<value>",
    messages: [
      "<value 1>",
    ],
    usedFallback: false,
    skipReason: "agent_off",
    failureReason: "phone_number_disconnected",
    sendAt: 1760190012,
    sentAt: 1760190012,
    created: 1760190012,
  },
};
```

## Fields

| Field                                                | Type                                                 | Required                                             | Description                                          |
| ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- |
| `headers`                                            | Record<string, *string*[]>                           | :heavy_check_mark:                                   | N/A                                                  |
| `result`                                             | [models.AgentMessage](../../models/agent-message.md) | :heavy_check_mark:                                   | N/A                                                  |