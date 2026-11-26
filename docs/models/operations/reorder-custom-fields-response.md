# ReorderCustomFieldsResponse

## Example Usage

```typescript
import { ReorderCustomFieldsResponse } from "@blu-direct/sdk/models/operations";

let value: ReorderCustomFieldsResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
    ],
  },
  result: {
    object: "list",
    data: [
      {
        id: "<id>",
        object: "custom_field",
        label: "<value>",
        type: "text",
        options: [
          "<value 1>",
          "<value 2>",
        ],
        position: 223548,
      },
    ],
    hasMore: false,
    url: "/v1/chats",
  },
};
```

## Fields

| Field                                                       | Type                                                        | Required                                                    | Description                                                 |
| ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- |
| `headers`                                                   | Record<string, *string*[]>                                  | :heavy_check_mark:                                          | N/A                                                         |
| `result`                                                    | [models.CustomFieldList](../../models/custom-field-list.md) | :heavy_check_mark:                                          | N/A                                                         |