# ChatList

## Example Usage

```typescript
import { ChatList } from "@blu-direct/sdk/models";

let value: ChatList = {
  object: "list",
  data: [],
  hasMore: false,
  url: "/v1/chats",
};
```

## Fields

| Field                              | Type                               | Required                           | Description                        | Example                            |
| ---------------------------------- | ---------------------------------- | ---------------------------------- | ---------------------------------- | ---------------------------------- |
| `object`                           | *"list"*                           | :heavy_check_mark:                 | N/A                                |                                    |
| `data`                             | [models.Chat](../models/chat.md)[] | :heavy_check_mark:                 | N/A                                |                                    |
| `hasMore`                          | *boolean*                          | :heavy_check_mark:                 | N/A                                |                                    |
| `url`                              | *string*                           | :heavy_check_mark:                 | N/A                                | /v1/chats                          |