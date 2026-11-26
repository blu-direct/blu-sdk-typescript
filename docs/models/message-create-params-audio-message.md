# MessageCreateParamsAudioMessage

## Example Usage

```typescript
import { MessageCreateParamsAudioMessage } from "@blu-direct/sdk/models";

let value: MessageCreateParamsAudioMessage = {
  type: "audio",
  audio: {},
};
```

## Fields

| Field                                                                                                                                  | Type                                                                                                                                   | Required                                                                                                                               | Description                                                                                                                            |
| -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `type`                                                                                                                                 | *"audio"*                                                                                                                              | :heavy_check_mark:                                                                                                                     | N/A                                                                                                                                    |
| `audio`                                                                                                                                | [models.MediaSource](../models/media-source.md)                                                                                        | :heavy_check_mark:                                                                                                                     | Ao enviar, um id de `media` vindo de `POST /v1/media` ou um `link` HTTPS<br/>público, um dos dois. Mensagens devolvidas trazem o `media`.<br/> |
| `context`                                                                                                                              | [models.MessageContext](../models/message-context.md)                                                                                  | :heavy_minus_sign:                                                                                                                     | N/A                                                                                                                                    |