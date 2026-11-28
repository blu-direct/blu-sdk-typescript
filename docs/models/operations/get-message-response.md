# GetMessageResponse

## Example Usage

```typescript
import { GetMessageResponse } from "@blu-direct/sdk/models/operations";

let value: GetMessageResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
    ],
    "key2": [
      "<value 1>",
      "<value 2>",
    ],
  },
  result: {
    type: "unsupported",
    unsupported: {},
    id: "msg_3EB0C431C26A1916E2",
    object: "message",
    chat: "<value>",
    direction: "outbound",
    status: "received",
    context: {
      messageId: "<id>",
    },
    from: {
      waId: "5511988887777",
      name: "<value>",
    },
    mentions: [
      "<value 1>",
      "<value 2>",
      "<value 3>",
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