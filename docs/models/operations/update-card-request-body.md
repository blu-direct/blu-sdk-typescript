# UpdateCardRequestBody

## Example Usage

```typescript
import { UpdateCardRequestBody } from "@blu-direct/sdk/models/operations";

let value: UpdateCardRequestBody = {};
```

## Fields

| Field                                                                             | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `stage`                                                                           | *string*                                                                          | :heavy_minus_sign:                                                                | Uma etapa do funil do card.                                                       |
| `position`                                                                        | *number*                                                                          | :heavy_minus_sign:                                                                | A posição dentro da etapa. Os cards são ordenados por ela, do menor para o maior. |
| `tag`                                                                             | *string*                                                                          | :heavy_minus_sign:                                                                | Uma etiqueta do funil do card, ou `null` para tirar a etiqueta.                   |