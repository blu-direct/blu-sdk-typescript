# CreateCardRequest

## Example Usage

```typescript
import { CreateCardRequest } from "@blu-direct/sdk/models/operations";

let value: CreateCardRequest = {
  pipeline: "pipe_5a1c9e3d-2b7f-4c8a-9e6d-0f1b2c3d4e5f",
  body: {
    contact: "<value>",
    stage: "<value>",
  },
};
```

## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             | Example                                                                                 |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `pipeline`                                                                              | *string*                                                                                | :heavy_check_mark:                                                                      | N/A                                                                                     | pipe_5a1c9e3d-2b7f-4c8a-9e6d-0f1b2c3d4e5f                                               |
| `body`                                                                                  | [operations.CreateCardRequestBody](../../models/operations/create-card-request-body.md) | :heavy_check_mark:                                                                      | N/A                                                                                     |                                                                                         |