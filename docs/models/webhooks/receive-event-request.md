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
    phoneNumber: "1-309-207-9589",
    apiVersion: "2026-10-11",
    data: {
      object: {
        type: "unsupported",
        unsupported: {},
        id: "msg_3EB0C431C26A1916E2",
        object: "message",
        chat: "<value>",
        direction: "inbound",
        status: "sent",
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