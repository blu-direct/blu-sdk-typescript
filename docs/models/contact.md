# Contact

## Example Usage

```typescript
import { Contact } from "@blu-direct/sdk/models";

let value: Contact = {
  name: {
    formattedName: "<value>",
  },
  phones: [
    {
      phone: "364-445-4409 x178",
      waId: "<id>",
    },
  ],
};
```

## Fields

| Field                                | Type                                 | Required                             | Description                          |
| ------------------------------------ | ------------------------------------ | ------------------------------------ | ------------------------------------ |
| `name`                               | [models.Name](../models/name.md)     | :heavy_check_mark:                   | N/A                                  |
| `phones`                             | [models.Phone](../models/phone.md)[] | :heavy_check_mark:                   | N/A                                  |