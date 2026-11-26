# CreateStageResponse

## Example Usage

```typescript
import { CreateStageResponse } from "@blu-direct/sdk/models/operations";

let value: CreateStageResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    id: "<id>",
    object: "stage",
    pipeline: "<value>",
    name: "<value>",
    color: "mint green",
    position: 515773,
  },
};
```

## Fields

| Field                                 | Type                                  | Required                              | Description                           |
| ------------------------------------- | ------------------------------------- | ------------------------------------- | ------------------------------------- |
| `headers`                             | Record<string, *string*[]>            | :heavy_check_mark:                    | N/A                                   |
| `result`                              | [models.Stage](../../models/stage.md) | :heavy_check_mark:                    | N/A                                   |