# ListWebhookEndpointsRequest

## Example Usage

```typescript
import { ListWebhookEndpointsRequest } from "@blu-direct/sdk/models/operations";

let value: ListWebhookEndpointsRequest = {
  phoneNumber: "pn_8f3aK1",
};
```

## Fields

| Field                                            | Type                                             | Required                                         | Description                                      | Example                                          |
| ------------------------------------------------ | ------------------------------------------------ | ------------------------------------------------ | ------------------------------------------------ | ------------------------------------------------ |
| `phoneNumber`                                    | *string*                                         | :heavy_check_mark:                               | N/A                                              | pn_8f3aK1                                        |
| `limit`                                          | *number*                                         | :heavy_minus_sign:                               | Quantos objetos devolver.                        |                                                  |
| `startingAfter`                                  | *string*                                         | :heavy_minus_sign:                               | O id de um objeto. Devolve a página depois dele. |                                                  |
| `endingBefore`                                   | *string*                                         | :heavy_minus_sign:                               | O id de um objeto. Devolve a página antes dele.  |                                                  |