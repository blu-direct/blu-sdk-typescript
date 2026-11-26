# ImportContactsRequestBody

## Example Usage

```typescript
import { ImportContactsRequestBody } from "@blu-direct/sdk/models/operations";

let value: ImportContactsRequestBody = {
  rows: [
    {
      phone: "245-260-3784",
    },
  ],
};
```

## Fields

| Field                                              | Type                                               | Required                                           | Description                                        |
| -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- |
| `rows`                                             | [operations.Row](../../models/operations/row.md)[] | :heavy_check_mark:                                 | N/A                                                |
| `create`                                           | *boolean*                                          | :heavy_minus_sign:                                 | `false` só atualiza os contatos que já existem.    |