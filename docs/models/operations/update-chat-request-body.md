# UpdateChatRequestBody

Envie ao menos um dos campos.

## Example Usage

```typescript
import { UpdateChatRequestBody } from "@blu-direct/sdk/models/operations";

let value: UpdateChatRequestBody = {};
```

## Fields

| Field                                                                                           | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `aiPaused`                                                                                      | *boolean*                                                                                       | :heavy_minus_sign:                                                                              | `true` pausa o agente nesta conversa; `false` encerra o atendimento e deixa o agente responder. |
| `lastReadAt`                                                                                    | *number*                                                                                        | :heavy_minus_sign:                                                                              | Até quando a conversa foi lida, em segundos Unix.                                               |