# GetAccountResponse

## Example Usage

```typescript
import { GetAccountResponse } from "@blu-direct/sdk/models/operations";

let value: GetAccountResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
  },
  result: {
    id: "acct_1Nv0",
    object: "account",
    name: "<value>",
    created: 1760190012,
  },
};
```

## Fields

| Field                                     | Type                                      | Required                                  | Description                               |
| ----------------------------------------- | ----------------------------------------- | ----------------------------------------- | ----------------------------------------- |
| `headers`                                 | Record<string, *string*[]>                | :heavy_check_mark:                        | N/A                                       |
| `result`                                  | [models.Account](../../models/account.md) | :heavy_check_mark:                        | N/A                                       |