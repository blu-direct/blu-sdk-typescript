# ListChatsResponse

## Example Usage

```typescript
import { ListChatsResponse } from "@blu-direct/sdk/models/operations";

let value: ListChatsResponse = {
  headers: {
    "key": [],
    "key1": [],
  },
  result: {
    object: "list",
    data: [],
    hasMore: false,
    url: "/v1/chats",
  },
};
```

## Fields

| Field                                        | Type                                         | Required                                     | Description                                  |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| `headers`                                    | Record<string, *string*[]>                   | :heavy_check_mark:                           | N/A                                          |
| `result`                                     | [models.ChatList](../../models/chat-list.md) | :heavy_check_mark:                           | N/A                                          |