# StageList

## Example Usage

```typescript
import { StageList } from "@blu-direct/sdk/models";

let value: StageList = {
  object: "list",
  data: [
    {
      id: "<id>",
      object: "stage",
      pipeline: "<value>",
      name: "<value>",
      color: "salmon",
      position: 847845,
    },
  ],
  hasMore: true,
  url: "/v1/chats",
};
```

## Fields

| Field                                | Type                                 | Required                             | Description                          | Example                              |
| ------------------------------------ | ------------------------------------ | ------------------------------------ | ------------------------------------ | ------------------------------------ |
| `object`                             | *"list"*                             | :heavy_check_mark:                   | N/A                                  |                                      |
| `data`                               | [models.Stage](../models/stage.md)[] | :heavy_check_mark:                   | N/A                                  |                                      |
| `hasMore`                            | *boolean*                            | :heavy_check_mark:                   | N/A                                  |                                      |
| `url`                                | *string*                             | :heavy_check_mark:                   | N/A                                  | /v1/chats                            |