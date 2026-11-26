# MessageSender

## Example Usage

```typescript
import { MessageSender } from "@blu-direct/sdk/models";

let value: MessageSender = {
  waId: "5511988887777",
  name: "<value>",
};
```

## Fields

| Field                                        | Type                                         | Required                                     | Description                                  | Example                                      |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| `waId`                                       | *string*                                     | :heavy_check_mark:                           | Quem enviou. Em grupos, o participante.      | 5511988887777                                |
| `name`                                       | *string*                                     | :heavy_check_mark:                           | O nome de perfil no WhatsApp de quem enviou. |                                              |