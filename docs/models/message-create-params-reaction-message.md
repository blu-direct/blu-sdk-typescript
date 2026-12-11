# MessageCreateParamsReactionMessage

## Example Usage

```typescript
import { MessageCreateParamsReactionMessage } from "@blu-direct/sdk/models";

let value: MessageCreateParamsReactionMessage = {
  type: "reaction",
  reaction: {
    messageId: "<id>",
    emoji: "<value>",
  },
};
```

## Fields

| Field                                                                                                                                                         | Type                                                                                                                                                          | Required                                                                                                                                                      | Description                                                                                                                                                   |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `type`                                                                                                                                                        | *"reaction"*                                                                                                                                                  | :heavy_check_mark:                                                                                                                                            | N/A                                                                                                                                                           |
| `reaction`                                                                                                                                                    | [models.MessageCreateParamsReaction](../models/message-create-params-reaction.md)                                                                             | :heavy_check_mark:                                                                                                                                            | N/A                                                                                                                                                           |
| `context`                                                                                                                                                     | [models.MessageContext](../models/message-context.md)                                                                                                         | :heavy_minus_sign:                                                                                                                                            | N/A                                                                                                                                                           |
| `followUp`                                                                                                                                                    | *boolean*                                                                                                                                                     | :heavy_minus_sign:                                                                                                                                            | `true` envia como mensagem do agente de IA do número: ela não pausa o agente,<br/>e ele faz o acompanhamento (follow-up) configurado se o contato não responder.<br/> |