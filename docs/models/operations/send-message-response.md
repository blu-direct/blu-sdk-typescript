# SendMessageResponse

## Example Usage

```typescript
import { SendMessageResponse } from "@blu-direct/sdk/models/operations";

let value: SendMessageResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key1": [
      "<value 1>",
    ],
  },
  result: {
    type: "video",
    video: {},
    id: "msg_3EB0C431C26A1916E2",
    object: "message",
    chat: "<value>",
    direction: "inbound",
    status: "received",
    context: {
      messageId: "<id>",
    },
    from: null,
    mentions: [
      "<value 1>",
      "<value 2>",
    ],
    whatsappMessageId: "<id>",
    created: 1760190012,
  },
};
```

## Fields

| Field                      | Type                       | Required                   | Description                |
| -------------------------- | -------------------------- | -------------------------- | -------------------------- |
| `headers`                  | Record<string, *string*[]> | :heavy_check_mark:         | N/A                        |
| `result`                   | *models.MessageOutput*     | :heavy_check_mark:         | N/A                        |