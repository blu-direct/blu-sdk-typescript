# ScheduledMessageList

## Example Usage

```typescript
import { ScheduledMessageList } from "@blu-direct/sdk/models";

let value: ScheduledMessageList = {
  object: "list",
  data: [],
  hasMore: true,
  url: "/v1/chats",
};
```

## Fields

| Field                                                       | Type                                                        | Required                                                    | Description                                                 | Example                                                     |
| ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- |
| `object`                                                    | *"list"*                                                    | :heavy_check_mark:                                          | N/A                                                         |                                                             |
| `data`                                                      | [models.ScheduledMessage](../models/scheduled-message.md)[] | :heavy_check_mark:                                          | N/A                                                         |                                                             |
| `hasMore`                                                   | *boolean*                                                   | :heavy_check_mark:                                          | N/A                                                         |                                                             |
| `url`                                                       | *string*                                                    | :heavy_check_mark:                                          | N/A                                                         | /v1/chats                                                   |