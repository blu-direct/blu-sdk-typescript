# ListCustomFieldsResponse

## Example Usage

```typescript
import { ListCustomFieldsResponse } from "@blu-direct/sdk/models/operations";

let value: ListCustomFieldsResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key2": [
      "<value 1>",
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