# CustomField

## Example Usage

```typescript
import { CustomField } from "@blu-direct/sdk/models";

let value: CustomField = {
  id: "<id>",
  object: "custom_field",
  label: "<value>",
  type: "select",
  options: [
    "<value 1>",
    "<value 2>",
  ],
  position: 350845,
};
```

## Fields

| Field                                                    | Type                                                     | Required                                                 | Description                                              |
| -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- |
| `id`                                                     | *string*                                                 | :heavy_check_mark:                                       | N/A                                                      |
| `object`                                                 | *"custom_field"*                                         | :heavy_check_mark:                                       | N/A                                                      |
| `label`                                                  | *string*                                                 | :heavy_check_mark:                                       | N/A                                                      |
| `type`                                                   | [models.CustomFieldType](../models/custom-field-type.md) | :heavy_check_mark:                                       | N/A                                                      |
| `options`                                                | *string*[]                                               | :heavy_check_mark:                                       | N/A                                                      |
| `position`                                               | *number*                                                 | :heavy_check_mark:                                       | N/A                                                      |