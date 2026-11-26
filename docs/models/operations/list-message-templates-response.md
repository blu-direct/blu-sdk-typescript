# ListMessageTemplatesResponse

## Example Usage

```typescript
import { ListMessageTemplatesResponse } from "@blu-direct/sdk/models/operations";

let value: ListMessageTemplatesResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key2": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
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

| Field                                                               | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `headers`                                                           | Record<string, *string*[]>                                          | :heavy_check_mark:                                                  | N/A                                                                 |
| `result`                                                            | [models.MessageTemplateList](../../models/message-template-list.md) | :heavy_check_mark:                                                  | N/A                                                                 |