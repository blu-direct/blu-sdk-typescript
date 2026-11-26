# MessageCreateParamsTemplateMessage

Envia um modelo de mensagem `approved` pela API do WhatsApp Cloud. É a
única forma de falar com um contato fora da janela de atendimento em
números `cloud_api`.


## Example Usage

```typescript
import { MessageCreateParamsTemplateMessage } from "@blu-direct/sdk/models";

let value: MessageCreateParamsTemplateMessage = {
  type: "template",
  template: {
    id: "<id>",
  },
};
```

## Fields

| Field                                                                             | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `type`                                                                            | *"template"*                                                                      | :heavy_check_mark:                                                                | N/A                                                                               |
| `template`                                                                        | [models.MessageCreateParamsTemplate](../models/message-create-params-template.md) | :heavy_check_mark:                                                                | N/A                                                                               |
| `context`                                                                         | [models.MessageContext](../models/message-context.md)                             | :heavy_minus_sign:                                                                | N/A                                                                               |