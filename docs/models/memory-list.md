# MemoryList

## Example Usage

```typescript
import { MemoryList } from "@blu-direct/sdk/models";

let value: MemoryList = {
  object: "list",
  data: [],
  hasMore: false,
  url: "/v1/chats",
};
```

## Fields

| Field                                  | Type                                   | Required                               | Description                            | Example                                |
| -------------------------------------- | -------------------------------------- | -------------------------------------- | -------------------------------------- | -------------------------------------- |
| `object`                               | *"list"*                               | :heavy_check_mark:                     | N/A                                    |                                        |
| `data`                                 | [models.Memory](../models/memory.md)[] | :heavy_check_mark:                     | N/A                                    |                                        |
| `hasMore`                              | *boolean*                              | :heavy_check_mark:                     | N/A                                    |                                        |
| `url`                                  | *string*                               | :heavy_check_mark:                     | N/A                                    | /v1/chats                              |