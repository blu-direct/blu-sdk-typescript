# ListMessageTemplatesRequest

## Example Usage

```typescript
import { ListMessageTemplatesRequest } from "@blu-direct/sdk/models/operations";

let value: ListMessageTemplatesRequest = {
  phoneNumber: "pn_8f3aK1",
};
```

## Fields

| Field                                                                                             | Type                                                                                              | Required                                                                                          | Description                                                                                       | Example                                                                                           |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `phoneNumber`                                                                                     | *string*                                                                                          | :heavy_check_mark:                                                                                | N/A                                                                                               | pn_8f3aK1                                                                                         |
| `limit`                                                                                           | *number*                                                                                          | :heavy_minus_sign:                                                                                | Quantos objetos devolver.                                                                         |                                                                                                   |
| `startingAfter`                                                                                   | *string*                                                                                          | :heavy_minus_sign:                                                                                | O id de um objeto. Devolve a página depois dele.                                                  |                                                                                                   |
| `endingBefore`                                                                                    | *string*                                                                                          | :heavy_minus_sign:                                                                                | O id de um objeto. Devolve a página antes dele.                                                   |                                                                                                   |
| `status`                                                                                          | [operations.ListMessageTemplatesStatus](../../models/operations/list-message-templates-status.md) | :heavy_minus_sign:                                                                                | N/A                                                                                               |                                                                                                   |