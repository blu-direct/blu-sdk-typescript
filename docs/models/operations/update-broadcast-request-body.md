# UpdateBroadcastRequestBody

Envie ao menos um dos campos.

## Example Usage

```typescript
import { UpdateBroadcastRequestBody } from "@blu-direct/sdk/models/operations";

let value: UpdateBroadcastRequestBody = {};
```

## Fields

| Field                                                                                  | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `template`                                                                             | *string*                                                                               | :heavy_minus_sign:                                                                     | Um modelo aprovado da conta do WhatsApp Business do número.                            |
| `recipients`                                                                           | *models.BroadcastRecipientsParamsUnion*[]                                              | :heavy_minus_sign:                                                                     | Os destinatários. Um número não pode se repetir.                                       |
| `status`                                                                               | [operations.UpdateBroadcastStatus](../../models/operations/update-broadcast-status.md) | :heavy_minus_sign:                                                                     | N/A                                                                                    |
| `consentConfirmed`                                                                     | *boolean*                                                                              | :heavy_minus_sign:                                                                     | Confirma que os destinatários aceitaram receber estas mensagens.                       |