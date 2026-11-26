# Memory

Algo que o agente de IA guardou sobre o contato da conversa.

## Example Usage

```typescript
import { Memory } from "@blu-direct/sdk/models";

let value: Memory = {
  id: "ba04debe-0775-48a1-907a-f10a37e09a65",
  object: "memory",
  chat: "<value>",
  content: "<value>",
  created: 1760190012,
};
```

## Fields

| Field                     | Type                      | Required                  | Description               | Example                   |
| ------------------------- | ------------------------- | ------------------------- | ------------------------- | ------------------------- |
| `id`                      | *string*                  | :heavy_check_mark:        | N/A                       |                           |
| `object`                  | *"memory"*                | :heavy_check_mark:        | N/A                       |                           |
| `chat`                    | *string*                  | :heavy_check_mark:        | N/A                       |                           |
| `content`                 | *string*                  | :heavy_check_mark:        | N/A                       |                           |
| `created`                 | *number*                  | :heavy_check_mark:        | Horário Unix em segundos. | 1760190012                |