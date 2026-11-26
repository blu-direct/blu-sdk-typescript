# GetCostsRequest

## Example Usage

```typescript
import { GetCostsRequest } from "@blu-direct/sdk/models/operations";

let value: GetCostsRequest = {
  start: 1790823600,
  end: 1793502000,
};
```

## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         | Example                                                                             |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `start`                                                                             | *number*                                                                            | :heavy_check_mark:                                                                  | O início do período, em segundos Unix.                                              | 1790823600                                                                          |
| `end`                                                                               | *number*                                                                            | :heavy_check_mark:                                                                  | O fim do período, em segundos Unix. Precisa ser depois de `start`.                  | 1793502000                                                                          |
| `phoneNumber`                                                                       | *string*[]                                                                          | :heavy_minus_sign:                                                                  | Só os deste número. Repita para vários, como `phone_number=pn_a&phone_number=pn_b`. |                                                                                     |