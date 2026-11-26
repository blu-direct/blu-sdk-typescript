# Message

## Example Usage

```typescript
import { Message } from "@blu-direct/sdk/models/operations";

let value: Message = {
  role: "agent",
  content: "<value>",
};
```

## Fields

| Field                                                                                           | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `role`                                                                                          | [operations.Role](../../models/operations/role.md)                                              | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `content`                                                                                       | *string*                                                                                        | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `sentAt`                                                                                        | *number*                                                                                        | :heavy_minus_sign:                                                                              | Quando a mensagem foi enviada. Sem ele, as mensagens ficam a um minuto uma da outra, até agora. |