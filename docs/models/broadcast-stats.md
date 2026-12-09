# BroadcastStats

## Example Usage

```typescript
import { BroadcastStats } from "@blu-direct/sdk/models";

let value: BroadcastStats = {
  total: 76103,
  sent: 333532,
  delivered: 915045,
  read: 520969,
  replied: 188397,
  failed: 185360,
  notSent: 865145,
  skipped: 884973,
};
```

## Fields

| Field                                                                   | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `total`                                                                 | *number*                                                                | :heavy_check_mark:                                                      | Destinatários da campanha.                                              |
| `sent`                                                                  | *number*                                                                | :heavy_check_mark:                                                      | N/A                                                                     |
| `delivered`                                                             | *number*                                                                | :heavy_check_mark:                                                      | N/A                                                                     |
| `read`                                                                  | *number*                                                                | :heavy_check_mark:                                                      | N/A                                                                     |
| `replied`                                                               | *number*                                                                | :heavy_check_mark:                                                      | Destinatários que enviaram uma mensagem nos 30 dias depois da campanha. |
| `failed`                                                                | *number*                                                                | :heavy_check_mark:                                                      | Mensagens que falharam, incluindo `not_sent`.                           |
| `notSent`                                                               | *number*                                                                | :heavy_check_mark:                                                      | Mensagens que a Meta recusou no envio.                                  |
| `skipped`                                                               | *number*                                                                | :heavy_check_mark:                                                      | Destinatários pulados, como os que pediram para não receber mensagens.  |