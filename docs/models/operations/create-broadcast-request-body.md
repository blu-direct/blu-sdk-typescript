# CreateBroadcastRequestBody

## Example Usage

```typescript
import { CreateBroadcastRequestBody } from "@blu-direct/sdk/models/operations";

let value: CreateBroadcastRequestBody = {
  template: "<value>",
  recipients: [
    {
      phone: "288-290-7681 x828",
    },
  ],
};
```

## Fields

| Field                                                                             | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `template`                                                                        | *string*                                                                          | :heavy_check_mark:                                                                | Um modelo aprovado da conta do WhatsApp Business do número.                       |
| `recipients`                                                                      | [models.BroadcastRecipientsParams](../../models/broadcast-recipients-params.md)[] | :heavy_check_mark:                                                                | Os destinatários. Um número não pode se repetir.                                  |