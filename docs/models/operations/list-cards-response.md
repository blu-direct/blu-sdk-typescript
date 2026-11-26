# ListCardsResponse

## Example Usage

```typescript
import { ListCardsResponse } from "@blu-direct/sdk/models/operations";

let value: ListCardsResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
    "key1": [],
  },
  result: {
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
  },
};
```

## Fields

| Field                                        | Type                                         | Required                                     | Description                                  |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| `headers`                                    | Record<string, *string*[]>                   | :heavy_check_mark:                           | N/A                                          |
| `result`                                     | [models.CardList](../../models/card-list.md) | :heavy_check_mark:                           | N/A                                          |