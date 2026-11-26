# CardList

## Example Usage

```typescript
import { CardList } from "@blu-direct/sdk/models";

let value: CardList = {
  object: "list",
  data: [
    {
      id: "<id>",
      object: "card",
      pipeline: "<value>",
      stage: "<value>",
      tag: "<value>",
      position: 1011.24,
      contact: "<value>",
      chat: "<value>",
      updated: 1760190012,
    },
  ],
  hasMore: false,
  url: "/v1/chats",
};
```

## Fields

| Field                              | Type                               | Required                           | Description                        | Example                            |
| ---------------------------------- | ---------------------------------- | ---------------------------------- | ---------------------------------- | ---------------------------------- |
| `object`                           | *"list"*                           | :heavy_check_mark:                 | N/A                                |                                    |
| `data`                             | [models.Card](../models/card.md)[] | :heavy_check_mark:                 | N/A                                |                                    |
| `hasMore`                          | *boolean*                          | :heavy_check_mark:                 | N/A                                |                                    |
| `url`                              | *string*                           | :heavy_check_mark:                 | N/A                                | /v1/chats                          |