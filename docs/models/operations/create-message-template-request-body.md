# CreateMessageTemplateRequestBody

## Example Usage

```typescript
import { CreateMessageTemplateRequestBody } from "@blu-direct/sdk/models/operations";

let value: CreateMessageTemplateRequestBody = {
  name: "<value>",
  category: "utility",
  body: "Oi {{name}}, sua consulta é amanhã às 14h.",
};
```

## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              | Example                                                                  |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `name`                                                                   | *string*                                                                 | :heavy_check_mark:                                                       | N/A                                                                      |                                                                          |
| `category`                                                               | [operations.Category](../../models/operations/category.md)               | :heavy_check_mark:                                                       | N/A                                                                      |                                                                          |
| `language`                                                               | *string*                                                                 | :heavy_minus_sign:                                                       | N/A                                                                      |                                                                          |
| `header`                                                                 | *string*                                                                 | :heavy_minus_sign:                                                       | Um texto acima da mensagem, sem parâmetros.                              |                                                                          |
| `body`                                                                   | *string*                                                                 | :heavy_check_mark:                                                       | N/A                                                                      | Oi {{name}}, sua consulta é amanhã às 14h.                               |
| `footer`                                                                 | *string*                                                                 | :heavy_minus_sign:                                                       | N/A                                                                      |                                                                          |
| `buttons`                                                                | [operations.Button](../../models/operations/button.md)[]                 | :heavy_minus_sign:                                                       | Botões de resposta rápida, ou com `url` ou `phone_number` (um dos dois). |                                                                          |