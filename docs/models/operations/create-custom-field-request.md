# CreateCustomFieldRequest

## Example Usage

```typescript
import { CreateCustomFieldRequest } from "@blu-direct/sdk/models/operations";

let value: CreateCustomFieldRequest = {
  label: "<value>",
  type: "select",
};
```

## Fields

| Field                                                       | Type                                                        | Required                                                    | Description                                                 |
| ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- |
| `label`                                                     | *string*                                                    | :heavy_check_mark:                                          | N/A                                                         |
| `type`                                                      | [models.CustomFieldType](../../models/custom-field-type.md) | :heavy_check_mark:                                          | N/A                                                         |
| `options`                                                   | *string*[]                                                  | :heavy_minus_sign:                                          | As opções de um campo `select`.                             |