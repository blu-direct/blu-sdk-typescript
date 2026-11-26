# ReorderStagesResponse

## Example Usage

```typescript
import { ReorderStagesResponse } from "@blu-direct/sdk/models/operations";

let value: ReorderStagesResponse = {
  headers: {},
  result: {
    object: "list",
    data: [],
    hasMore: false,
    url: "/v1/chats",
  },
};
```

## Fields

| Field                                          | Type                                           | Required                                       | Description                                    |
| ---------------------------------------------- | ---------------------------------------------- | ---------------------------------------------- | ---------------------------------------------- |
| `headers`                                      | Record<string, *string*[]>                     | :heavy_check_mark:                             | N/A                                            |
| `result`                                       | [models.StageList](../../models/stage-list.md) | :heavy_check_mark:                             | N/A                                            |