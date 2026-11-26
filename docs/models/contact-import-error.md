# ContactImportError

## Example Usage

```typescript
import { ContactImportError } from "@blu-direct/sdk/models";

let value: ContactImportError = {
  row: 168009,
  field: "<value>",
};
```

## Fields

| Field                                            | Type                                             | Required                                         | Description                                      |
| ------------------------------------------------ | ------------------------------------------------ | ------------------------------------------------ | ------------------------------------------------ |
| `row`                                            | *number*                                         | :heavy_check_mark:                               | A posição da linha em `rows`, a partir de 0.     |
| `field`                                          | *string*                                         | :heavy_check_mark:                               | `phone`, ou o id do campo personalizado (`cf_`). |