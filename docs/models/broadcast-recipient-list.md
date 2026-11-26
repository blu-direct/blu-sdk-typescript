# BroadcastRecipientList

## Example Usage

```typescript
import { BroadcastRecipientList } from "@blu-direct/sdk/models";

let value: BroadcastRecipientList = {
  object: "list",
  data: [],
  hasMore: false,
  url: "/v1/chats",
  total: 981108,
};
```

## Fields

| Field                                                           | Type                                                            | Required                                                        | Description                                                     | Example                                                         |
| --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
| `object`                                                        | *"list"*                                                        | :heavy_check_mark:                                              | N/A                                                             |                                                                 |
| `data`                                                          | [models.BroadcastRecipient](../models/broadcast-recipient.md)[] | :heavy_check_mark:                                              | N/A                                                             |                                                                 |
| `hasMore`                                                       | *boolean*                                                       | :heavy_check_mark:                                              | N/A                                                             |                                                                 |
| `url`                                                           | *string*                                                        | :heavy_check_mark:                                              | N/A                                                             | /v1/chats                                                       |
| `total`                                                         | *number*                                                        | :heavy_check_mark:                                              | Quantos destinatários atendem ao filtro.                        |                                                                 |