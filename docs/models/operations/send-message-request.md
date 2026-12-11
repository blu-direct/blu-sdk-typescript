# SendMessageRequest

## Example Usage

```typescript
import { SendMessageRequest } from "@blu-direct/sdk/models/operations";

let value: SendMessageRequest = {
  chat: "chat_Q8x2",
  body: {
    type: "template",
    template: {
      id: "<id>",
    },
    followUp: false,
  },
};
```

## Fields

| Field                        | Type                         | Required                     | Description                  | Example                      |
| ---------------------------- | ---------------------------- | ---------------------------- | ---------------------------- | ---------------------------- |
| `chat`                       | *string*                     | :heavy_check_mark:           | N/A                          | chat_Q8x2                    |
| `body`                       | *models.MessageCreateParams* | :heavy_check_mark:           | N/A                          |                              |