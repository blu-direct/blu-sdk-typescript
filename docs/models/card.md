# Card

Um contato em um funil.

## Example Usage

```typescript
import { Card } from "@blu-direct/sdk/models";

let value: Card = {
  id: "<id>",
  object: "card",
  pipeline: "<value>",
  stage: "<value>",
  tag: "<value>",
  position: 3064.58,
  contact: "<value>",
  chat: "<value>",
  updated: 1760190012,
};
```

## Fields

| Field                                                                         | Type                                                                          | Required                                                                      | Description                                                                   | Example                                                                       |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `id`                                                                          | *string*                                                                      | :heavy_check_mark:                                                            | N/A                                                                           |                                                                               |
| `object`                                                                      | *"card"*                                                                      | :heavy_check_mark:                                                            | N/A                                                                           |                                                                               |
| `pipeline`                                                                    | *string*                                                                      | :heavy_check_mark:                                                            | N/A                                                                           |                                                                               |
| `stage`                                                                       | *string*                                                                      | :heavy_check_mark:                                                            | N/A                                                                           |                                                                               |
| `tag`                                                                         | *string*                                                                      | :heavy_check_mark:                                                            | N/A                                                                           |                                                                               |
| `position`                                                                    | *number*                                                                      | :heavy_check_mark:                                                            | A posição dentro da etapa.                                                    |                                                                               |
| `contact`                                                                     | *string*                                                                      | :heavy_check_mark:                                                            | N/A                                                                           |                                                                               |
| `chat`                                                                        | *string*                                                                      | :heavy_check_mark:                                                            | A conversa do card. Nula quando ela é de um número que a chave não pode usar. |                                                                               |
| `updated`                                                                     | *number*                                                                      | :heavy_check_mark:                                                            | Horário Unix em segundos.                                                     | 1760190012                                                                    |