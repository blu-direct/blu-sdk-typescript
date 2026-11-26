# CreateMessageTemplateResponse

## Example Usage

```typescript
import { CreateMessageTemplateResponse } from "@blu-direct/sdk/models/operations";

let value: CreateMessageTemplateResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key2": [],
  },
  result: {
    id: "tmpl_4Ld8",
    object: "message_template",
    phoneNumber: "353.772.9244 x5092",
    wabaId: "<id>",
    name: "<value>",
    metaName: "<value>",
    language: "pt_BR",
    category: null,
    status: "rejected",
    quality: "<value>",
    rejectedReason: "<value>",
    unsupported: null,
    header: "<value>",
    body: "<value>",
    footer: "<value>",
    media: null,
    buttons: [
      {
        text: "<value>",
        url: "https://unfit-disadvantage.biz/",
        phoneNumber: "299.663.4481",
      },
    ],
    parameters: [
      "name",
    ],
    parameterFormat: "named",
    created: 1760190012,
  },
};
```

## Fields

| Field                                                      | Type                                                       | Required                                                   | Description                                                |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| `headers`                                                  | Record<string, *string*[]>                                 | :heavy_check_mark:                                         | N/A                                                        |
| `result`                                                   | [models.MessageTemplate](../../models/message-template.md) | :heavy_check_mark:                                         | N/A                                                        |