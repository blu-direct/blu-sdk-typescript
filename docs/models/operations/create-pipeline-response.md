# CreatePipelineResponse

## Example Usage

```typescript
import { CreatePipelineResponse } from "@blu-direct/sdk/models/operations";

let value: CreatePipelineResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key1": [],
  },
  result: {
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
    stages: [
      {
        id: "<id>",
        object: "stage",
        pipeline: "<value>",
        name: "<value>",
        color: "silver",
        position: 294053,
      },
    ],
    tags: [
      {
        id: "<id>",
        object: "tag",
        pipeline: "<value>",
        name: "<value>",
        color: null,
        position: 919900,
      },
    ],
    created: 1760190012,
  },
};
```

## Fields

| Field                                       | Type                                        | Required                                    | Description                                 |
| ------------------------------------------- | ------------------------------------------- | ------------------------------------------- | ------------------------------------------- |
| `headers`                                   | Record<string, *string*[]>                  | :heavy_check_mark:                          | N/A                                         |
| `result`                                    | [models.Pipeline](../../models/pipeline.md) | :heavy_check_mark:                          | N/A                                         |