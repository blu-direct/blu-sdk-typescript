# ListScheduledMessagesResponse

## Example Usage

```typescript
import { ListScheduledMessagesResponse } from "@blu-direct/sdk/models/operations";

let value: ListScheduledMessagesResponse = {
  headers: {},
  result: {
    object: "list",
    data: [],
    hasMore: false,
    url: "/v1/chats",
  },
};
```

## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `headers`                                                             | Record<string, *string*[]>                                            | :heavy_check_mark:                                                    | N/A                                                                   |
| `result`                                                              | [models.ScheduledMessageList](../../models/scheduled-message-list.md) | :heavy_check_mark:                                                    | N/A                                                                   |