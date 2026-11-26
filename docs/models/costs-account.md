# CostsAccount

## Example Usage

```typescript
import { CostsAccount } from "@blu-direct/sdk/models";

let value: CostsAccount = {
  object: "cost_account",
  wabaId: "<id>",
  currency: "Cayman Islands Dollar",
  data: [
    {
      start: 1760190012,
      end: 1760190012,
      phoneNumber: null,
      displayPhoneNumber: "<value>",
      category: "<value>",
      volume: 694298,
      cost: 3037.01,
    },
  ],
};
```

## Fields

| Field                                         | Type                                          | Required                                      | Description                                   |
| --------------------------------------------- | --------------------------------------------- | --------------------------------------------- | --------------------------------------------- |
| `object`                                      | *"cost_account"*                              | :heavy_check_mark:                            | N/A                                           |
| `wabaId`                                      | *string*                                      | :heavy_check_mark:                            | N/A                                           |
| `currency`                                    | *string*                                      | :heavy_check_mark:                            | A moeda da conta, como `BRL`.                 |
| `data`                                        | [models.CostsData](../models/costs-data.md)[] | :heavy_check_mark:                            | N/A                                           |