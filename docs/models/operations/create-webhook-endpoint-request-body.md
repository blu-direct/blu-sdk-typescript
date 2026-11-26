# CreateWebhookEndpointRequestBody

## Example Usage

```typescript
import { CreateWebhookEndpointRequestBody } from "@blu-direct/sdk/models/operations";

let value: CreateWebhookEndpointRequestBody = {
  url: "https://example.com/blu/webhooks",
  enabledEvents: [],
};
```

## Fields

| Field                                            | Type                                             | Required                                         | Description                                      | Example                                          |
| ------------------------------------------------ | ------------------------------------------------ | ------------------------------------------------ | ------------------------------------------------ | ------------------------------------------------ |
| `url`                                            | *string*                                         | :heavy_check_mark:                               | N/A                                              | https://example.com/blu/webhooks                 |
| `enabledEvents`                                  | *models.EnabledEvents*[]                         | :heavy_check_mark:                               | Tipos de evento a enviar, ou `["*"]` para todos. |                                                  |
| `description`                                    | *string*                                         | :heavy_minus_sign:                               | N/A                                              |                                                  |