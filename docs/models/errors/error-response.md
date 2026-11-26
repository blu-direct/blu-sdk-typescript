# ErrorResponse

A requisição falhou. Códigos de status: `400` requisição inválida, `401`
chave de API inválida, `403` a chave não tem permissão, `404` não
encontrado, `409` conflito com o estado atual (como alterar uma campanha
que já foi iniciada), `422` uma regra do WhatsApp recusou a requisição,
`429` limite de requisições atingido, `5xx` erro do lado do blü ou do
WhatsApp; `503` pode ser repetido.


## Example Usage

```typescript
import { ErrorResponse } from "@blu-direct/sdk/models/errors";

// No examples available for this model
```

## Fields

| Field                                    | Type                                     | Required                                 | Description                              |
| ---------------------------------------- | ---------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| `error`                                  | [models.ErrorT](../../models/error-t.md) | :heavy_check_mark:                       | N/A                                      |