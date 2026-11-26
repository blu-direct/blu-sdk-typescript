# ListBroadcastRecipientsResponse

## Example Usage

```typescript
import { ListBroadcastRecipientsResponse } from "@blu-direct/sdk/models/operations";

let value: ListBroadcastRecipientsResponse = {
  headers: {},
  result: {
    object: "list",
    data: [],
    hasMore: false,
    url: "/v1/chats",
    total: 381070,
  },
};
```

## Fields

| Field                                                                     | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `headers`                                                                 | Record<string, *string*[]>                                                | :heavy_check_mark:                                                        | N/A                                                                       |
| `result`                                                                  | [models.BroadcastRecipientList](../../models/broadcast-recipient-list.md) | :heavy_check_mark:                                                        | N/A                                                                       |