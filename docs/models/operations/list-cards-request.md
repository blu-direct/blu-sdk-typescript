# ListCardsRequest

## Example Usage

```typescript
import { ListCardsRequest } from "@blu-direct/sdk/models/operations";

let value: ListCardsRequest = {
  pipeline: "pipe_5a1c9e3d-2b7f-4c8a-9e6d-0f1b2c3d4e5f",
};
```

## Fields

| Field                                            | Type                                             | Required                                         | Description                                      | Example                                          |
| ------------------------------------------------ | ------------------------------------------------ | ------------------------------------------------ | ------------------------------------------------ | ------------------------------------------------ |
| `pipeline`                                       | *string*                                         | :heavy_check_mark:                               | N/A                                              | pipe_5a1c9e3d-2b7f-4c8a-9e6d-0f1b2c3d4e5f        |
| `limit`                                          | *number*                                         | :heavy_minus_sign:                               | Quantos objetos devolver.                        |                                                  |
| `startingAfter`                                  | *string*                                         | :heavy_minus_sign:                               | O id de um objeto. Devolve a página depois dele. |                                                  |
| `endingBefore`                                   | *string*                                         | :heavy_minus_sign:                               | O id de um objeto. Devolve a página antes dele.  |                                                  |
| `stage`                                          | *string*                                         | :heavy_minus_sign:                               | Só os cards desta etapa.                         |                                                  |