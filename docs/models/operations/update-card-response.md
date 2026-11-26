# UpdateCardResponse

## Example Usage

```typescript
import { UpdateCardResponse } from "@blu-direct/sdk/models/operations";

let value: UpdateCardResponse = {
  headers: {
    "key": [],
    "key1": [
      "<value 1>",
    ],
  },
  result: {
    id: "<id>",
    object: "card",
    pipeline: "<value>",
    stage: "<value>",
    tag: "<value>",
    position: 3590.28,
    contact: "<value>",
    chat: null,
    updated: 1760190012,
  },
};
```

## Fields

| Field                               | Type                                | Required                            | Description                         |
| ----------------------------------- | ----------------------------------- | ----------------------------------- | ----------------------------------- |
| `headers`                           | Record<string, *string*[]>          | :heavy_check_mark:                  | N/A                                 |
| `result`                            | [models.Card](../../models/card.md) | :heavy_check_mark:                  | N/A                                 |