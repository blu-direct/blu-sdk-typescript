# MessageList

## Example Usage

```typescript
import { MessageList } from "@blu-direct/sdk/models";

let value: MessageList = {
  object: "list",
  data: [
    {
      type: "contacts",
      contacts: [],
      id: "msg_3EB0C431C26A1916E2",
      object: "message",
      chat: "<value>",
      direction: "outbound",
      status: "received",
      context: null,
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
  ],
  hasMore: true,
  url: "/v1/chats",
};
```

## Fields

| Field                    | Type                     | Required                 | Description              | Example                  |
| ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ |
| `object`                 | *"list"*                 | :heavy_check_mark:       | N/A                      |                          |
| `data`                   | *models.MessageOutput*[] | :heavy_check_mark:       | N/A                      |                          |
| `hasMore`                | *boolean*                | :heavy_check_mark:       | N/A                      |                          |
| `url`                    | *string*                 | :heavy_check_mark:       | N/A                      | /v1/chats                |