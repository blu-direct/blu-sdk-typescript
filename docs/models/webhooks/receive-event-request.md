# ReceiveEventRequest

## Example Usage

```typescript
import { ReceiveEventRequest } from "@blu-direct/sdk/models/webhooks";

let value: ReceiveEventRequest = {
  bluSignature:
    "t=1760190012,v1=5257a869e7ecebeda32affa62cdca3fa51cad7e77a0e56ff536d0ce8e108d8bd",
  body: {
    id: "evt_5Tq0",
    object: "event",
    type: "message.received",
    phoneNumber: "1-290-279-5896",
    apiVersion: "2026-10-11",
    data: {
      object: {
        type: "reaction",
        reaction: {
          messageId: "<id>",
          emoji: "<value>",
        },
        id: "msg_3EB0C431C26A1916E2",
        object: "message",
        chat: "<value>",
        direction: "outbound",
        status: "received",
        errors: [],
        context: {
          messageId: "<id>",
        },
        from: {
          waId: "5511988887777",
          name: "<value>",
        },
        mentions: [
          "<value 1>",
          "<value 2>",
        ],
        broadcast: null,
        pricing: {
          billable: true,
          category: "marketing",
        },
        whatsappMessageId: "<id>",
        created: 1760190012,
      },
    },
    created: 1760190012,
  },
};
```

## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      | Example                                                                          |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `bluSignature`                                                                   | *string*                                                                         | :heavy_check_mark:                                                               | N/A                                                                              | t=1760190012,v1=5257a869e7ecebeda32affa62cdca3fa51cad7e77a0e56ff536d0ce8e108d8bd |
| `body`                                                                           | [models.Event](../../models/event.md)                                            | :heavy_check_mark:                                                               | N/A                                                                              |                                                                                  |