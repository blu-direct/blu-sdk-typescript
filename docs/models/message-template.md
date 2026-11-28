# MessageTemplate

## Example Usage

```typescript
import { MessageTemplate } from "@blu-direct/sdk/models";

let value: MessageTemplate = {
  id: "tmpl_4Ld8",
  object: "message_template",
  phoneNumber: "397.773.7061 x81255",
  wabaId: "<id>",
  name: "<value>",
  metaName: "<value>",
  language: "pt_BR",
  category: "utility",
  status: null,
  quality: "<value>",
  rejectedReason: "<value>",
  unsupported: "<value>",
  header: "<value>",
  body: "<value>",
  footer: "<value>",
  media: "<value>",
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
};
```

## Fields

| Field                                                                                            | Type                                                                                             | Required                                                                                         | Description                                                                                      | Example                                                                                          |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `id`                                                                                             | *string*                                                                                         | :heavy_check_mark:                                                                               | N/A                                                                                              | tmpl_4Ld8                                                                                        |
| `object`                                                                                         | *"message_template"*                                                                             | :heavy_check_mark:                                                                               | N/A                                                                                              |                                                                                                  |
| `phoneNumber`                                                                                    | *string*                                                                                         | :heavy_check_mark:                                                                               | O número da lista. Nulo ao consultar um modelo pelo id.                                          |                                                                                                  |
| `wabaId`                                                                                         | *string*                                                                                         | :heavy_check_mark:                                                                               | A conta do WhatsApp Business do modelo.                                                          |                                                                                                  |
| `name`                                                                                           | *string*                                                                                         | :heavy_check_mark:                                                                               | N/A                                                                                              |                                                                                                  |
| `metaName`                                                                                       | *string*                                                                                         | :heavy_check_mark:                                                                               | O nome do modelo na Meta.                                                                        |                                                                                                  |
| `language`                                                                                       | *string*                                                                                         | :heavy_check_mark:                                                                               | N/A                                                                                              | pt_BR                                                                                            |
| `category`                                                                                       | [models.Category](../models/category.md)                                                         | :heavy_check_mark:                                                                               | N/A                                                                                              |                                                                                                  |
| `status`                                                                                         | [models.MessageTemplateStatus](../models/message-template-status.md)                             | :heavy_check_mark:                                                                               | O status da análise da Meta. Só modelos `approved` podem ser enviados.                           |                                                                                                  |
| `quality`                                                                                        | *string*                                                                                         | :heavy_check_mark:                                                                               | A classificação de qualidade da Meta, como `GREEN`, `YELLOW` ou `RED`.                           |                                                                                                  |
| `rejectedReason`                                                                                 | *string*                                                                                         | :heavy_check_mark:                                                                               | N/A                                                                                              |                                                                                                  |
| `unsupported`                                                                                    | *string*                                                                                         | :heavy_check_mark:                                                                               | Por que o blü ainda não envia este modelo, criado fora do blü. Nulo quando ele pode ser enviado. |                                                                                                  |
| `header`                                                                                         | *string*                                                                                         | :heavy_check_mark:                                                                               | O texto acima da mensagem.                                                                       |                                                                                                  |
| `body`                                                                                           | *string*                                                                                         | :heavy_check_mark:                                                                               | Pode conter parâmetros, como `{{name}}`.                                                         |                                                                                                  |
| `footer`                                                                                         | *string*                                                                                         | :heavy_check_mark:                                                                               | N/A                                                                                              |                                                                                                  |
| `media`                                                                                          | *string*                                                                                         | :heavy_check_mark:                                                                               | A URL da mídia do cabeçalho.                                                                     |                                                                                                  |
| `buttons`                                                                                        | [models.Button](../models/button.md)[]                                                           | :heavy_check_mark:                                                                               | N/A                                                                                              |                                                                                                  |
| `parameters`                                                                                     | *string*[]                                                                                       | :heavy_check_mark:                                                                               | Os parâmetros do texto, na ordem.                                                                | [<br/>"name"<br/>]                                                                               |
| `parameterFormat`                                                                                | [models.ParameterFormat](../models/parameter-format.md)                                          | :heavy_check_mark:                                                                               | `named` usa parâmetros como `{{name}}`; `positional`, como `{{1}}`.                              |                                                                                                  |
| `created`                                                                                        | *number*                                                                                         | :heavy_check_mark:                                                                               | Horário Unix em segundos.                                                                        | 1760190012                                                                                       |