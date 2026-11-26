# MessageCreateParamsVideo

Ao enviar, um id de `media` vindo de `POST /v1/media` ou um `link` HTTPS
público, um dos dois. Mensagens devolvidas trazem o `media`.


## Example Usage

```typescript
import { MessageCreateParamsVideo } from "@blu-direct/sdk/models";

let value: MessageCreateParamsVideo = {};
```

## Fields

| Field                                         | Type                                          | Required                                      | Description                                   |
| --------------------------------------------- | --------------------------------------------- | --------------------------------------------- | --------------------------------------------- |
| `media`                                       | *string*                                      | :heavy_minus_sign:                            | N/A                                           |
| `link`                                        | *string*                                      | :heavy_minus_sign:                            | N/A                                           |
| `caption`                                     | *string*                                      | :heavy_minus_sign:                            | N/A                                           |
| `viewOnce`                                    | *boolean*                                     | :heavy_minus_sign:                            | Ao enviar, o vídeo só pode ser visto uma vez. |