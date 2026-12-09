# ListBroadcastsResponse

## Example Usage

```typescript
import { ListBroadcastsResponse } from "@blu-direct/sdk/models/operations";

let value: ListBroadcastsResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    object: "list",
    data: [
      {
        id: "bcast_9c2M",
        object: "broadcast",
        phoneNumber: "969-613-6255 x46278",
        transport: "official",
        status: "completed",
        template: "<value>",
        text: "<value>",
        consentConfirmed: true,
        stats: {
          total: 942535,
          sent: 832032,
          delivered: 825863,
          read: 692328,
          replied: 312292,
          failed: 490401,
          notSent: 655010,
          skipped: 146817,
        },
        failureReasons: {},
        failureReason: "<value>",
        created: 1760190012,
      },
    ],
    hasMore: false,
    url: "/v1/chats",
  },
};
```

## Fields

| Field                                                  | Type                                                   | Required                                               | Description                                            |
| ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ |
| `headers`                                              | Record<string, *string*[]>                             | :heavy_check_mark:                                     | N/A                                                    |
| `result`                                               | [models.BroadcastList](../../models/broadcast-list.md) | :heavy_check_mark:                                     | N/A                                                    |