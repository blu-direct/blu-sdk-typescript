# CustomFieldList

## Example Usage

```typescript
import { CustomFieldList } from "@blu-direct/sdk/models";

let value: CustomFieldList = {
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
};
```

## Fields

| Field                                             | Type                                              | Required                                          | Description                                       | Example                                           |
| ------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------- |
| `object`                                          | *"list"*                                          | :heavy_check_mark:                                | N/A                                               |                                                   |
| `data`                                            | [models.CustomField](../models/custom-field.md)[] | :heavy_check_mark:                                | N/A                                               |                                                   |
| `hasMore`                                         | *boolean*                                         | :heavy_check_mark:                                | N/A                                               |                                                   |
| `url`                                             | *string*                                          | :heavy_check_mark:                                | N/A                                               | /v1/chats                                         |