# GetMessageResponse

## Example Usage

```typescript
import { GetMessageResponse } from "@blu-direct/sdk/models/operations";

let value: GetMessageResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    type: "poll",
    poll: {
      name: "<value>",
      options: [
        "<value 1>",
        "<value 2>",
        "<value 3>",
      ],
    },
    id: "msg_3EB0C431C26A1916E2",
    object: "message",
    chat: "<value>",
    direction: "outbound",
    status: "accepted",
    errors: [
      {
        code: "<value>",
        message: "<value>",
      },
    ],
    context: {
      messageId: "<id>",
    },
    from: null,
    mentions: [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    broadcast: "<value>",
    pricing: {
      billable: true,
      category: "marketing",
    },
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