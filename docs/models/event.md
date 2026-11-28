# Event

## Example Usage

```typescript
import { Event } from "@blu-direct/sdk/models";

let value: Event = {
  id: "evt_5Tq0",
  object: "event",
  type: "message.received",
  phoneNumber: "(637) 635-3519",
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
};
```

## Fields

| Field                                                                | Type                                                                 | Required                                                             | Description                                                          | Example                                                              |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `id`                                                                 | *string*                                                             | :heavy_check_mark:                                                   | N/A                                                                  | evt_5Tq0                                                             |
| `object`                                                             | *"event"*                                                            | :heavy_check_mark:                                                   | N/A                                                                  |                                                                      |
| `type`                                                               | [models.EventType](../models/event-type.md)                          | :heavy_check_mark:                                                   | `message.received`: chegou uma mensagem. `data.object` é a mensagem. |                                                                      |
| `phoneNumber`                                                        | *string*                                                             | :heavy_check_mark:                                                   | O número em que o evento aconteceu.                                  |                                                                      |
| `apiVersion`                                                         | *string*                                                             | :heavy_check_mark:                                                   | A versão da API usada para montar `data`.                            | 2026-10-11                                                           |
| `data`                                                               | [models.EventData](../models/event-data.md)                          | :heavy_check_mark:                                                   | N/A                                                                  |                                                                      |
| `created`                                                            | *number*                                                             | :heavy_check_mark:                                                   | Horário Unix em segundos.                                            | 1760190012                                                           |