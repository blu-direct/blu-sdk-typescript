# MessagePricing

## Example Usage

```typescript
import { MessagePricing } from "@blu-direct/sdk/models";

let value: MessagePricing = {
  billable: true,
  category: "service",
};
```

## Fields

| Field                                                                  | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `billable`                                                             | *boolean*                                                              | :heavy_check_mark:                                                     | N/A                                                                    |
| `category`                                                             | [models.MessagePricingCategory](../models/message-pricing-category.md) | :heavy_check_mark:                                                     | N/A                                                                    |