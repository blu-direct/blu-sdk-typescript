# CreateTagResponse

## Example Usage

```typescript
import { CreateTagResponse } from "@blu-direct/sdk/models/operations";

let value: CreateTagResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
    "key1": [],
    "key2": [
      "<value 1>",
      "<value 2>",
    ],
  },
  result: {
    id: "<id>",
    object: "tag",
    pipeline: "<value>",
    name: "<value>",
    color: "mint green",
    position: 781337,
  },
};
```

## Fields

| Field                             | Type                              | Required                          | Description                       |
| --------------------------------- | --------------------------------- | --------------------------------- | --------------------------------- |
| `headers`                         | Record<string, *string*[]>        | :heavy_check_mark:                | N/A                               |
| `result`                          | [models.Tag](../../models/tag.md) | :heavy_check_mark:                | N/A                               |