# MessageCreateParamsPollMessage

Enquete de uma escolha.

## Example Usage

```typescript
import { MessageCreateParamsPollMessage } from "@blu-direct/sdk/models";

let value: MessageCreateParamsPollMessage = {
  type: "poll",
  poll: {
    name: "<value>",
    options: [],
  },
};
```

## Fields

| Field                                                                     | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `type`                                                                    | *"poll"*                                                                  | :heavy_check_mark:                                                        | N/A                                                                       |
| `poll`                                                                    | [models.MessageCreateParamsPoll](../models/message-create-params-poll.md) | :heavy_check_mark:                                                        | N/A                                                                       |
| `context`                                                                 | [models.MessageContext](../models/message-context.md)                     | :heavy_minus_sign:                                                        | N/A                                                                       |