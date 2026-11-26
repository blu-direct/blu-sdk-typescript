# ListAgentsRequest

## Example Usage

```typescript
import { ListAgentsRequest } from "@blu-direct/sdk/models/operations";

let value: ListAgentsRequest = {};
```

## Fields

| Field                                            | Type                                             | Required                                         | Description                                      |
| ------------------------------------------------ | ------------------------------------------------ | ------------------------------------------------ | ------------------------------------------------ |
| `limit`                                          | *number*                                         | :heavy_minus_sign:                               | Quantos objetos devolver.                        |
| `startingAfter`                                  | *string*                                         | :heavy_minus_sign:                               | O id de um objeto. Devolve a página depois dele. |
| `endingBefore`                                   | *string*                                         | :heavy_minus_sign:                               | O id de um objeto. Devolve a página antes dele.  |