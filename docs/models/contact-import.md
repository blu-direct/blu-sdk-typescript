# ContactImport

## Example Usage

```typescript
import { ContactImport } from "@blu-direct/sdk/models";

let value: ContactImport = {
  object: "contact_import",
  phoneNumber: "(423) 676-5416 x988",
  created: 377787,
  updated: 37783,
  skipped: 917786,
  errors: [
    {
      row: 227454,
      field: "<value>",
    },
  ],
};
```

## Fields

| Field                                                                  | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `object`                                                               | *"contact_import"*                                                     | :heavy_check_mark:                                                     | N/A                                                                    |
| `phoneNumber`                                                          | *string*                                                               | :heavy_check_mark:                                                     | N/A                                                                    |
| `created`                                                              | *number*                                                               | :heavy_check_mark:                                                     | N/A                                                                    |
| `updated`                                                              | *number*                                                               | :heavy_check_mark:                                                     | N/A                                                                    |
| `skipped`                                                              | *number*                                                               | :heavy_check_mark:                                                     | Linhas de números que não eram contatos, com `create` igual a `false`. |
| `errors`                                                               | [models.ContactImportError](../models/contact-import-error.md)[]       | :heavy_check_mark:                                                     | Os valores deixados de fora por serem inválidos.                       |