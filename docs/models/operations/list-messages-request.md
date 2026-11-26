# ListMessagesRequest

## Example Usage

```typescript
import { ListMessagesRequest } from "@blu-direct/sdk/models/operations";

let value: ListMessagesRequest = {
  chat: "chat_Q8x2",
};
```

## Fields

| Field                                                        | Type                                                         | Required                                                     | Description                                                  | Example                                                      |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `chat`                                                       | *string*                                                     | :heavy_check_mark:                                           | N/A                                                          | chat_Q8x2                                                    |
| `limit`                                                      | *number*                                                     | :heavy_minus_sign:                                           | Quantos objetos devolver.                                    |                                                              |
| `startingAfter`                                              | *string*                                                     | :heavy_minus_sign:                                           | O id de um objeto. Devolve a página depois dele.             |                                                              |
| `endingBefore`                                               | *string*                                                     | :heavy_minus_sign:                                           | O id de um objeto. Devolve a página antes dele.              |                                                              |
| `direction`                                                  | [models.MessageDirection](../../models/message-direction.md) | :heavy_minus_sign:                                           | N/A                                                          |                                                              |