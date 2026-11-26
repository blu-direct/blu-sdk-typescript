# Contact

## Example Usage

```typescript
import { Contact } from "@blu-direct/sdk/models";

let value: Contact = {
  id: "cont_0b6f9a52-6a1e-4c1f-9d55-2f0b7e4c8a11",
  object: "contact",
  waId: "5511988887777",
  name: "<value>",
  notes: "<value>",
  customFields: {},
  phoneNumbers: [
    "<value 1>",
    "<value 2>",
  ],
  optedOut: true,
  optedOutAt: 424144,
  sources: [
    "csv",
  ],
  lastCampaignAt: 32607,
  updated: 1760190012,
  created: 1760190012,
};
```

## Fields

| Field                                                                                               | Type                                                                                                | Required                                                                                            | Description                                                                                         | Example                                                                                             |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `id`                                                                                                | *string*                                                                                            | :heavy_check_mark:                                                                                  | N/A                                                                                                 | cont_0b6f9a52-6a1e-4c1f-9d55-2f0b7e4c8a11                                                           |
| `object`                                                                                            | *"contact"*                                                                                         | :heavy_check_mark:                                                                                  | N/A                                                                                                 |                                                                                                     |
| `waId`                                                                                              | *string*                                                                                            | :heavy_check_mark:                                                                                  | O número da pessoa. Nulo quando o WhatsApp não informou o número.                                   | 5511988887777                                                                                       |
| `name`                                                                                              | *string*                                                                                            | :heavy_check_mark:                                                                                  | N/A                                                                                                 |                                                                                                     |
| `notes`                                                                                             | *string*                                                                                            | :heavy_check_mark:                                                                                  | N/A                                                                                                 |                                                                                                     |
| `customFields`                                                                                      | Record<string, *models.CustomFields*>                                                               | :heavy_check_mark:                                                                                  | Os valores por id de campo (`cf_`).                                                                 |                                                                                                     |
| `phoneNumbers`                                                                                      | *string*[]                                                                                          | :heavy_check_mark:                                                                                  | Os seus números de que a pessoa é contato, entre os que a chave pode usar.                          |                                                                                                     |
| `optedOut`                                                                                          | *boolean*                                                                                           | :heavy_check_mark:                                                                                  | O contato pediu para não receber mensagens. Modelos de mensagem e campanhas da API oficial o pulam. |                                                                                                     |
| `optedOutAt`                                                                                        | *number*                                                                                            | :heavy_check_mark:                                                                                  | N/A                                                                                                 |                                                                                                     |
| `sources`                                                                                           | [models.ContactSource](../models/contact-source.md)[]                                               | :heavy_check_mark:                                                                                  | N/A                                                                                                 |                                                                                                     |
| `lastCampaignAt`                                                                                    | *number*                                                                                            | :heavy_check_mark:                                                                                  | N/A                                                                                                 |                                                                                                     |
| `updated`                                                                                           | *number*                                                                                            | :heavy_check_mark:                                                                                  | Horário Unix em segundos.                                                                           | 1760190012                                                                                          |
| `created`                                                                                           | *number*                                                                                            | :heavy_check_mark:                                                                                  | Horário Unix em segundos.                                                                           | 1760190012                                                                                          |