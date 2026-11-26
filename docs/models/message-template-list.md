# MessageTemplateList

## Example Usage

```typescript
import { MessageTemplateList } from "@blu-direct/sdk/models";

let value: MessageTemplateList = {
  object: "list",
  data: [
    {
      id: "tmpl_4Ld8",
      object: "message_template",
      phoneNumber: "(930) 681-3955 x8508",
      wabaId: "<id>",
      name: "<value>",
      metaName: "<value>",
      language: "pt_BR",
      category: "utility",
      status: "paused",
      quality: "<value>",
      rejectedReason: null,
      unsupported: "<value>",
      header: "<value>",
      body: "<value>",
      footer: "<value>",
      media: "<value>",
      buttons: [],
      parameters: [
        "name",
      ],
      parameterFormat: "positional",
      created: 1760190012,
    },
  ],
  hasMore: false,
  url: "/v1/chats",
};
```

## Fields

| Field                                                     | Type                                                      | Required                                                  | Description                                               | Example                                                   |
| --------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------- |
| `object`                                                  | *"list"*                                                  | :heavy_check_mark:                                        | N/A                                                       |                                                           |
| `data`                                                    | [models.MessageTemplate](../models/message-template.md)[] | :heavy_check_mark:                                        | N/A                                                       |                                                           |
| `hasMore`                                                 | *boolean*                                                 | :heavy_check_mark:                                        | N/A                                                       |                                                           |
| `url`                                                     | *string*                                                  | :heavy_check_mark:                                        | N/A                                                       | /v1/chats                                                 |