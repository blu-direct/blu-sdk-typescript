# UpdateWebhookEndpointRequestBody

## Example Usage

```typescript
import { UpdateWebhookEndpointRequestBody } from "@blu-direct/sdk/models/operations";

let value: UpdateWebhookEndpointRequestBody = {};
```

## Fields

| Field                                                                                               | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `url`                                                                                               | *string*                                                                                            | :heavy_minus_sign:                                                                                  | N/A                                                                                                 |
| `enabledEvents`                                                                                     | *models.EnabledEvents*[]                                                                            | :heavy_minus_sign:                                                                                  | Tipos de evento a enviar, ou `["*"]` para todos.                                                    |
| `description`                                                                                       | *string*                                                                                            | :heavy_minus_sign:                                                                                  | N/A                                                                                                 |
| `status`                                                                                            | [operations.UpdateWebhookEndpointStatus](../../models/operations/update-webhook-endpoint-status.md) | :heavy_minus_sign:                                                                                  | `disabled` para de enviar eventos ao endpoint sem excluí-lo.                                        |