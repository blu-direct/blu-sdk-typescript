# EventData

## Example Usage

```typescript
import { EventData } from "@blu-direct/sdk/models";

let value: EventData = {
  object: {
    type: "video",
    video: {
      viewOnce: false,
    },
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
    mentions: [],
    whatsappMessageId: "<id>",
    created: 1760190012,
  },
};
```

## Fields

| Field                 | Type                  | Required              | Description           |
| --------------------- | --------------------- | --------------------- | --------------------- |
| `object`              | *models.MessageInput* | :heavy_check_mark:    | N/A                   |