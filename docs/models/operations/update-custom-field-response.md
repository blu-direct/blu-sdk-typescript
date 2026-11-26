# UpdateCustomFieldResponse

## Example Usage

```typescript
import { UpdateCustomFieldResponse } from "@blu-direct/sdk/models/operations";

let value: UpdateCustomFieldResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
  },
  result: {
    id: "<id>",
    object: "custom_field",
    label: "<value>",
    type: "number",
    options: [],
    position: 544068,
  },
};
```

## Fields

| Field                                              | Type                                               | Required                                           | Description                                        |
| -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- |
| `headers`                                          | Record<string, *string*[]>                         | :heavy_check_mark:                                 | N/A                                                |
| `result`                                           | [models.CustomField](../../models/custom-field.md) | :heavy_check_mark:                                 | N/A                                                |