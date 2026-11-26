# ListContactsResponse

## Example Usage

```typescript
import { ListContactsResponse } from "@blu-direct/sdk/models/operations";

let value: ListContactsResponse = {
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
  },
  result: {
    object: "list",
    data: [],
    hasMore: false,
    url: "/v1/chats",
    total: 780112,
  },
};
```

## Fields

| Field                                              | Type                                               | Required                                           | Description                                        |
| -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- |
| `headers`                                          | Record<string, *string*[]>                         | :heavy_check_mark:                                 | N/A                                                |
| `result`                                           | [models.ContactList](../../models/contact-list.md) | :heavy_check_mark:                                 | N/A                                                |