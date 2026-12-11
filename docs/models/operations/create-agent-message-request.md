# CreateAgentMessageRequest

## Example Usage

```typescript
import { CreateAgentMessageRequest } from "@blu-direct/sdk/models/operations";

let value: CreateAgentMessageRequest = {
  chat: "chat_Q8x2",
  body: {
    instruction:
      "O checkout do plano Plus expirou sem pagamento. Ofereça ajuda para concluir e envie o link.",
    verbatim: {
      "recovery_url": "https://checkout.example.com/r/c_9f2",
    },
  },
};
```

## Fields

| Field                                                                                                    | Type                                                                                                     | Required                                                                                                 | Description                                                                                              | Example                                                                                                  |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `chat`                                                                                                   | *string*                                                                                                 | :heavy_check_mark:                                                                                       | N/A                                                                                                      | chat_Q8x2                                                                                                |
| `body`                                                                                                   | [operations.CreateAgentMessageRequestBody](../../models/operations/create-agent-message-request-body.md) | :heavy_check_mark:                                                                                       | N/A                                                                                                      |                                                                                                          |