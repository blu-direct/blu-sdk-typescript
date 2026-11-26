# Costs

## Example Usage

```typescript
import { Costs } from "@blu-direct/sdk/models";

let value: Costs = {
  object: "costs",
  start: 1760190012,
  end: 1760190012,
  accounts: [],
  unavailable: 874942,
};
```

## Fields

| Field                                                           | Type                                                            | Required                                                        | Description                                                     | Example                                                         |
| --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
| `object`                                                        | *"costs"*                                                       | :heavy_check_mark:                                              | N/A                                                             |                                                                 |
| `start`                                                         | *number*                                                        | :heavy_check_mark:                                              | Horário Unix em segundos.                                       | 1760190012                                                      |
| `end`                                                           | *number*                                                        | :heavy_check_mark:                                              | Horário Unix em segundos.                                       | 1760190012                                                      |
| `accounts`                                                      | [models.CostsAccount](../models/costs-account.md)[]             | :heavy_check_mark:                                              | Uma entrada por conta do WhatsApp Business conectada.           |                                                                 |
| `unavailable`                                                   | *number*                                                        | :heavy_check_mark:                                              | Contas que a Meta não informou agora. Tente de novo mais tarde. |                                                                 |