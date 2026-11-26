# GetCostsResponse

## Example Usage

```typescript
import { GetCostsResponse } from "@blu-direct/sdk/models/operations";

let value: GetCostsResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
    ],
    "key2": [
      "<value 1>",
      "<value 2>",
    ],
  },
  result: {
    object: "costs",
    start: 1760190012,
    end: 1760190012,
    accounts: [
      {
        object: "cost_account",
        wabaId: "<id>",
        currency: "Cape Verde Escudo",
        data: [],
      },
    ],
    unavailable: 953281,
  },
};
```

## Fields

| Field                                 | Type                                  | Required                              | Description                           |
| ------------------------------------- | ------------------------------------- | ------------------------------------- | ------------------------------------- |
| `headers`                             | Record<string, *string*[]>            | :heavy_check_mark:                    | N/A                                   |
| `result`                              | [models.Costs](../../models/costs.md) | :heavy_check_mark:                    | N/A                                   |