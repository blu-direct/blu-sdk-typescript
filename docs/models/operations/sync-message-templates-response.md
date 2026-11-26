# SyncMessageTemplatesResponse

## Example Usage

```typescript
import { SyncMessageTemplatesResponse } from "@blu-direct/sdk/models/operations";

let value: SyncMessageTemplatesResponse = {
  headers: {},
  result: {
    object: "message_template_sync",
    phoneNumber: "(770) 772-7339 x36062",
    synced: true,
    imported: 673022,
    updated: 469629,
    deleted: 792938,
  },
};
```

## Fields

| Field                                                               | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `headers`                                                           | Record<string, *string*[]>                                          | :heavy_check_mark:                                                  | N/A                                                                 |
| `result`                                                            | [models.MessageTemplateSync](../../models/message-template-sync.md) | :heavy_check_mark:                                                  | N/A                                                                 |