# GetContactResponse

## Example Usage

```typescript
import { GetContactResponse } from "@blu-direct/sdk/models/operations";

let value: GetContactResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key1": [],
  },
  result: {
    id: "cont_0b6f9a52-6a1e-4c1f-9d55-2f0b7e4c8a11",
    object: "contact",
    waId: "5511988887777",
    name: "<value>",
    notes: "<value>",
    customFields: {},
    phoneNumbers: [
      "<value 1>",
    ],
    optedOut: true,
    optedOutAt: 743009,
    sources: [],
    lastCampaignAt: 914140,
    updated: 1760190012,
    created: 1760190012,
  },
};
```

## Fields

| Field                                     | Type                                      | Required                                  | Description                               |
| ----------------------------------------- | ----------------------------------------- | ----------------------------------------- | ----------------------------------------- |
| `headers`                                 | Record<string, *string*[]>                | :heavy_check_mark:                        | N/A                                       |
| `result`                                  | [models.Contact](../../models/contact.md) | :heavy_check_mark:                        | N/A                                       |