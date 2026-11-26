# MessageCreateParamsTextMessage

## Example Usage

```typescript
import { MessageCreateParamsTextMessage } from "@blu-direct/sdk/models";

let value: MessageCreateParamsTextMessage = {
  type: "text",
  text: {
    body: "<value>",
  },
};
```

## Fields

| Field                                                                     | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `type`                                                                    | *"text"*                                                                  | :heavy_check_mark:                                                        | N/A                                                                       |
| `text`                                                                    | [models.MessageCreateParamsText](../models/message-create-params-text.md) | :heavy_check_mark:                                                        | N/A                                                                       |
| `context`                                                                 | [models.MessageContext](../models/message-context.md)                     | :heavy_minus_sign:                                                        | N/A                                                                       |