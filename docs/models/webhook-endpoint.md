# WebhookEndpoint

## Example Usage

```typescript
import { WebhookEndpoint } from "@blu-direct/sdk/models";

let value: WebhookEndpoint = {
  id: "we_3f9c0d2a1b4e5f6a7b8c9d0e",
  object: "webhook_endpoint",
  phoneNumber: "873.735.6753 x34030",
  url: "https://formal-possession.info/",
  enabledEvents: [
    "message.received",
  ],
  status: "enabled",
  description:
    "immediate instantly ribbon inasmuch who actual subexpression colorless",
  secret: "whsec_7f2b…",
  apiVersion: "<value>",
  created: 1760190012,
};
```

## Fields

| Field                                                                | Type                                                                 | Required                                                             | Description                                                          | Example                                                              |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `id`                                                                 | *string*                                                             | :heavy_check_mark:                                                   | N/A                                                                  | we_3f9c0d2a1b4e5f6a7b8c9d0e                                          |
| `object`                                                             | *"webhook_endpoint"*                                                 | :heavy_check_mark:                                                   | N/A                                                                  |                                                                      |
| `phoneNumber`                                                        | *string*                                                             | :heavy_check_mark:                                                   | O número cujos eventos o endpoint recebe.                            |                                                                      |
| `url`                                                                | *string*                                                             | :heavy_check_mark:                                                   | N/A                                                                  |                                                                      |
| `enabledEvents`                                                      | *models.EnabledEvents*[]                                             | :heavy_check_mark:                                                   | Tipos de evento a enviar, ou `["*"]` para todos.                     |                                                                      |
| `status`                                                             | [models.WebhookEndpointStatus](../models/webhook-endpoint-status.md) | :heavy_check_mark:                                                   | N/A                                                                  |                                                                      |
| `description`                                                        | *string*                                                             | :heavy_check_mark:                                                   | N/A                                                                  |                                                                      |
| `secret`                                                             | *string*                                                             | :heavy_minus_sign:                                                   | O segredo de assinatura. Só é devolvido quando o endpoint é criado.  | whsec_7f2b…                                                          |
| `apiVersion`                                                         | *string*                                                             | :heavy_check_mark:                                                   | A versão da API usada para montar os eventos.                        |                                                                      |
| `created`                                                            | *number*                                                             | :heavy_check_mark:                                                   | Horário Unix em segundos.                                            | 1760190012                                                           |