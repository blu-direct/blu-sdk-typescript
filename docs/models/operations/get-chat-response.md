# GetChatResponse

## Example Usage

```typescript
import { GetChatResponse } from "@blu-direct/sdk/models/operations";

let value: GetChatResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    id: "chat_Q8x2",
    object: "chat",
    phoneNumber: "876.739.0386 x66404",
    waId: "5511988887777",
    type: "group",
    name: "<value>",
    contact: "<value>",
    lastMessageAt: 955349,
    lastReadAt: 805563,
    aiPaused: false,
    serviceWindowExpiresAt: 684366,
    created: 1760190012,
  },
};
```

## Fields

| Field                               | Type                                | Required                            | Description                         |
| ----------------------------------- | ----------------------------------- | ----------------------------------- | ----------------------------------- |
| `headers`                           | Record<string, *string*[]>          | :heavy_check_mark:                  | N/A                                 |
| `result`                            | [models.Chat](../../models/chat.md) | :heavy_check_mark:                  | N/A                                 |