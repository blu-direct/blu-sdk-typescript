# BroadcastList

## Example Usage

```typescript
import { BroadcastList } from "@blu-direct/sdk/models";

let value: BroadcastList = {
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
        failed: 312292,
        notSent: 490401,
        skipped: 655010,
      },
      failureReasons: {},
      failureReason: "<value>",
      created: 1760190012,
    },
  ],
  hasMore: false,
  url: "/v1/chats",
};
```

## Fields

| Field                                        | Type                                         | Required                                     | Description                                  | Example                                      |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| `object`                                     | *"list"*                                     | :heavy_check_mark:                           | N/A                                          |                                              |
| `data`                                       | [models.Broadcast](../models/broadcast.md)[] | :heavy_check_mark:                           | N/A                                          |                                              |
| `hasMore`                                    | *boolean*                                    | :heavy_check_mark:                           | N/A                                          |                                              |
| `url`                                        | *string*                                     | :heavy_check_mark:                           | N/A                                          | /v1/chats                                    |