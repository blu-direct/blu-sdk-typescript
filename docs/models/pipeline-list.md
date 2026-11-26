# PipelineList

## Example Usage

```typescript
import { PipelineList } from "@blu-direct/sdk/models";

let value: PipelineList = {
  object: "list",
  data: [],
  hasMore: true,
  url: "/v1/chats",
};
```

## Fields

| Field                                      | Type                                       | Required                                   | Description                                | Example                                    |
| ------------------------------------------ | ------------------------------------------ | ------------------------------------------ | ------------------------------------------ | ------------------------------------------ |
| `object`                                   | *"list"*                                   | :heavy_check_mark:                         | N/A                                        |                                            |
| `data`                                     | [models.Pipeline](../models/pipeline.md)[] | :heavy_check_mark:                         | N/A                                        |                                            |
| `hasMore`                                  | *boolean*                                  | :heavy_check_mark:                         | N/A                                        |                                            |
| `url`                                      | *string*                                   | :heavy_check_mark:                         | N/A                                        | /v1/chats                                  |