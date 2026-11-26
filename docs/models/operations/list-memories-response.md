# ListMemoriesResponse

## Example Usage

```typescript
import { ListMemoriesResponse } from "@blu-direct/sdk/models/operations";

let value: ListMemoriesResponse = {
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
    "key2": [],
  },
  result: {
    object: "list",
    data: [
      {
        id: "b50f3840-3aa0-438e-a621-2c95adf4387c",
        object: "memory",
        chat: "<value>",
        content: "<value>",
        created: 1760190012,
      },
    ],
    hasMore: false,
    url: "/v1/chats",
  },
};
```

## Fields

| Field                                            | Type                                             | Required                                         | Description                                      |
| ------------------------------------------------ | ------------------------------------------------ | ------------------------------------------------ | ------------------------------------------------ |
| `headers`                                        | Record<string, *string*[]>                       | :heavy_check_mark:                               | N/A                                              |
| `result`                                         | [models.MemoryList](../../models/memory-list.md) | :heavy_check_mark:                               | N/A                                              |