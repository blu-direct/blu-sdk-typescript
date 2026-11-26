# AgentFile

Um texto que o agente consulta para responder.

## Example Usage

```typescript
import { AgentFile } from "@blu-direct/sdk/models";

let value: AgentFile = {
  name: "<value>",
  content: "<value>",
};
```

## Fields

| Field                        | Type                         | Required                     | Description                  |
| ---------------------------- | ---------------------------- | ---------------------------- | ---------------------------- |
| `id`                         | *string*                     | :heavy_minus_sign:           | Gerado quando não é enviado. |
| `name`                       | *string*                     | :heavy_check_mark:           | N/A                          |
| `content`                    | *string*                     | :heavy_check_mark:           | N/A                          |