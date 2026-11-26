# ListMessagesResponse

## Example Usage

```typescript
import { ListMessagesResponse } from "@blu-direct/sdk/models/operations";

let value: ListMessagesResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
  },
  result: {
    object: "list",
    data: [],
    hasMore: true,
    url: "/v1/chats",
  },
};
```

## Fields

| Field                                              | Type                                               | Required                                           | Description                                        |
| -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- |
| `headers`                                          | Record<string, *string*[]>                         | :heavy_check_mark:                                 | N/A                                                |
| `result`                                           | [models.MessageList](../../models/message-list.md) | :heavy_check_mark:                                 | N/A                                                |