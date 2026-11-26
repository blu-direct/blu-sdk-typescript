# AgentMedia

Uma imagem ou um vídeo que o agente pode enviar.

## Example Usage

```typescript
import { AgentMedia } from "@blu-direct/sdk/models";

let value: AgentMedia = {
  url: "https://taut-pearl.name/",
  type: "video",
  description: "diligently sew exhaust awful consequently instantly stained",
};
```

## Fields

| Field                                                  | Type                                                   | Required                                               | Description                                            |
| ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ |
| `id`                                                   | *string*                                               | :heavy_minus_sign:                                     | Gerado quando não é enviado.                           |
| `url`                                                  | *string*                                               | :heavy_check_mark:                                     | Um link HTTPS público.                                 |
| `type`                                                 | [models.AgentMediaType](../models/agent-media-type.md) | :heavy_check_mark:                                     | N/A                                                    |
| `description`                                          | *string*                                               | :heavy_check_mark:                                     | Quando o agente deve enviar a mídia.                   |