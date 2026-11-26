# MessageContact

## Example Usage

```typescript
import { MessageContact } from "@blu-direct/sdk/models";

let value: MessageContact = {
  name: {
    formattedName: "<value>",
  },
  phones: [],
};
```

## Fields

| Field                                | Type                                 | Required                             | Description                          |
| ------------------------------------ | ------------------------------------ | ------------------------------------ | ------------------------------------ |
| `name`                               | [models.Name](../models/name.md)     | :heavy_check_mark:                   | N/A                                  |
| `phones`                             | [models.Phone](../models/phone.md)[] | :heavy_check_mark:                   | N/A                                  |