# ReorderStagesRequest

## Example Usage

```typescript
import { ReorderStagesRequest } from "@blu-direct/sdk/models/operations";

let value: ReorderStagesRequest = {
  pipeline: "pipe_5a1c9e3d-2b7f-4c8a-9e6d-0f1b2c3d4e5f",
  body: {
    ids: [
      "<value 1>",
    ],
  },
};
```

## Fields

| Field                                              | Type                                               | Required                                           | Description                                        | Example                                            |
| -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- |
| `pipeline`                                         | *string*                                           | :heavy_check_mark:                                 | N/A                                                | pipe_5a1c9e3d-2b7f-4c8a-9e6d-0f1b2c3d4e5f          |
| `body`                                             | [models.OrderParams](../../models/order-params.md) | :heavy_check_mark:                                 | N/A                                                |                                                    |