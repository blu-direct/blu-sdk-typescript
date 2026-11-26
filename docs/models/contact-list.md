# ContactList

## Example Usage

```typescript
import { ContactList } from "@blu-direct/sdk/models";

let value: ContactList = {
  object: "list",
  data: [
    {
      id: "cont_0b6f9a52-6a1e-4c1f-9d55-2f0b7e4c8a11",
      object: "contact",
      waId: "5511988887777",
      name: "<value>",
      notes: "<value>",
      customFields: {},
      phoneNumbers: [
        "<value 1>",
        "<value 2>",
        "<value 3>",
      ],
      optedOut: true,
      optedOutAt: 467501,
      sources: [],
      lastCampaignAt: 514422,
      updated: 1760190012,
      created: 1760190012,
    },
  ],
  hasMore: false,
  url: "/v1/chats",
  total: 809481,
};
```

## Fields

| Field                                    | Type                                     | Required                                 | Description                              | Example                                  |
| ---------------------------------------- | ---------------------------------------- | ---------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| `object`                                 | *"list"*                                 | :heavy_check_mark:                       | N/A                                      |                                          |
| `data`                                   | [models.Contact](../models/contact.md)[] | :heavy_check_mark:                       | N/A                                      |                                          |
| `hasMore`                                | *boolean*                                | :heavy_check_mark:                       | N/A                                      |                                          |
| `url`                                    | *string*                                 | :heavy_check_mark:                       | N/A                                      | /v1/chats                                |
| `total`                                  | *number*                                 | :heavy_check_mark:                       | Quantos contatos atendem aos filtros.    |                                          |