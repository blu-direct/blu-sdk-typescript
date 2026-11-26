# MessageReaction

## Example Usage

```typescript
import { MessageReaction } from "@blu-direct/sdk/models";

let value: MessageReaction = {
  messageId: "<id>",
  emoji: "<value>",
};
```

## Fields

| Field                           | Type                            | Required                        | Description                     |
| ------------------------------- | ------------------------------- | ------------------------------- | ------------------------------- |
| `messageId`                     | *string*                        | :heavy_check_mark:              | A mensagem que recebe a reação. |
| `emoji`                         | *string*                        | :heavy_check_mark:              | Um texto vazio remove a reação. |