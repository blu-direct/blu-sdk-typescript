# CreateCustomFieldResponse

## Example Usage

```typescript
import { CreateCustomFieldResponse } from "@blu-direct/sdk/models/operations";

let value: CreateCustomFieldResponse = {
  headers: {
    "key": [],
    "key1": [
      "<value 1>",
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