# CreateBroadcastRequestBody

## Example Usage

```typescript
import { CreateBroadcastRequestBody } from "@blu-direct/sdk/models/operations";

let value: CreateBroadcastRequestBody = {
  template: "<value>",
  recipients: [
    {
      phone: "(980) 907-6818",
    },
  ],
};
```

## Fields

| Field                                                       | Type                                                        | Required                                                    | Description                                                 |
| ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- |
| `template`                                                  | *string*                                                    | :heavy_check_mark:                                          | Um modelo aprovado da conta do WhatsApp Business do número. |
| `recipients`                                                | *models.BroadcastRecipientsParamsUnion*[]                   | :heavy_check_mark:                                          | Os destinatários. Um número não pode se repetir.            |