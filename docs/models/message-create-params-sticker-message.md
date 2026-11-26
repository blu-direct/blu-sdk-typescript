# MessageCreateParamsStickerMessage

## Example Usage

```typescript
import { MessageCreateParamsStickerMessage } from "@blu-direct/sdk/models";

let value: MessageCreateParamsStickerMessage = {
  type: "sticker",
  sticker: {},
};
```

## Fields

| Field                                                                                                                                  | Type                                                                                                                                   | Required                                                                                                                               | Description                                                                                                                            |
| -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `type`                                                                                                                                 | *"sticker"*                                                                                                                            | :heavy_check_mark:                                                                                                                     | N/A                                                                                                                                    |
| `sticker`                                                                                                                              | [models.MediaSource](../models/media-source.md)                                                                                        | :heavy_check_mark:                                                                                                                     | Ao enviar, um id de `media` vindo de `POST /v1/media` ou um `link` HTTPS<br/>público, um dos dois. Mensagens devolvidas trazem o `media`.<br/> |
| `context`                                                                                                                              | [models.MessageContext](../models/message-context.md)                                                                                  | :heavy_minus_sign:                                                                                                                     | N/A                                                                                                                                    |