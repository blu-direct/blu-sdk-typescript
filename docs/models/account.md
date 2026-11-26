# Account

## Example Usage

```typescript
import { Account } from "@blu-direct/sdk/models";

let value: Account = {
  id: "acct_1Nv0",
  object: "account",
  name: "<value>",
  created: 1760190012,
};
```

## Fields

| Field                     | Type                      | Required                  | Description               | Example                   |
| ------------------------- | ------------------------- | ------------------------- | ------------------------- | ------------------------- |
| `id`                      | *string*                  | :heavy_check_mark:        | N/A                       | acct_1Nv0                 |
| `object`                  | *"account"*               | :heavy_check_mark:        | N/A                       |                           |
| `name`                    | *string*                  | :heavy_check_mark:        | N/A                       |                           |
| `created`                 | *number*                  | :heavy_check_mark:        | Horário Unix em segundos. | 1760190012                |