# ImportContactsResponse

## Example Usage

```typescript
import { ImportContactsResponse } from "@blu-direct/sdk/models/operations";

let value: ImportContactsResponse = {
  headers: {
    "key": [],
  },
  result: {
    object: "contact_import",
    phoneNumber: "401-951-6904",
    created: 298519,
    updated: 693949,
    skipped: 531881,
    errors: [
      {
        row: 227454,
        field: "<value>",
      },
    ],
  },
};
```

## Fields

| Field                                                  | Type                                                   | Required                                               | Description                                            |
| ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ |
| `headers`                                              | Record<string, *string*[]>                             | :heavy_check_mark:                                     | N/A                                                    |
| `result`                                               | [models.ContactImport](../../models/contact-import.md) | :heavy_check_mark:                                     | N/A                                                    |