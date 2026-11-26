# CreateStageRequest

## Example Usage

```typescript
import { CreateStageRequest } from "@blu-direct/sdk/models/operations";

let value: CreateStageRequest = {
  pipeline: "pipe_5a1c9e3d-2b7f-4c8a-9e6d-0f1b2c3d4e5f",
  body: {
    name: "<value>",
    color: "#2563eb",
  },
};
```

## Fields

| Field                                              | Type                                               | Required                                           | Description                                        | Example                                            |
| -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- |
| `pipeline`                                         | *string*                                           | :heavy_check_mark:                                 | N/A                                                | pipe_5a1c9e3d-2b7f-4c8a-9e6d-0f1b2c3d4e5f          |
| `body`                                             | [models.StageParams](../../models/stage-params.md) | :heavy_check_mark:                                 | N/A                                                |                                                    |