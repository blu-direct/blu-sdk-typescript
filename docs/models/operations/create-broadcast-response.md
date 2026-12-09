# CreateBroadcastResponse

## Example Usage

```typescript
import { CreateBroadcastResponse } from "@blu-direct/sdk/models/operations";

let value: CreateBroadcastResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key1": [
      "<value 1>",
    ],
    "key2": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    id: "bcast_9c2M",
    object: "broadcast",
    phoneNumber: "855.262.7368 x9640",
    transport: "session",
    status: "sending",
    template: "<value>",
    text: "<value>",
    consentConfirmed: false,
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
};
```

## Fields

| Field                                         | Type                                          | Required                                      | Description                                   |
| --------------------------------------------- | --------------------------------------------- | --------------------------------------------- | --------------------------------------------- |
| `headers`                                     | Record<string, *string*[]>                    | :heavy_check_mark:                            | N/A                                           |
| `result`                                      | [models.Broadcast](../../models/broadcast.md) | :heavy_check_mark:                            | N/A                                           |