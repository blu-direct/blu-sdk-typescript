# ListPipelinesResponse

## Example Usage

```typescript
import { ListPipelinesResponse } from "@blu-direct/sdk/models/operations";

let value: ListPipelinesResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
  },
  result: {
    object: "list",
    data: [
      {
        id: "<id>",
        object: "pipeline",
        name: "<value>",
        phoneNumbers: [
          "<value 1>",
          "<value 2>",
          "<value 3>",
        ],
        conditions: [
          {
            field: "source",
            op: "set",
          },
        ],
        stages: [],
        tags: [],
        created: 1760190012,
      },
    ],
    hasMore: false,
    url: "/v1/chats",
  },
};
```

## Fields

| Field                                                | Type                                                 | Required                                             | Description                                          |
| ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- |
| `headers`                                            | Record<string, *string*[]>                           | :heavy_check_mark:                                   | N/A                                                  |
| `result`                                             | [models.PipelineList](../../models/pipeline-list.md) | :heavy_check_mark:                                   | N/A                                                  |