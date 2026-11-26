# MessageTemplate1

## Example Usage

```typescript
import { MessageTemplate1 } from "@blu-direct/sdk/models";

let value: MessageTemplate1 = {
  id: "<id>",
  language: "pt_BR",
};
```

## Fields

| Field                                                                                     | Type                                                                                      | Required                                                                                  | Description                                                                               | Example                                                                                   |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `id`                                                                                      | *string*                                                                                  | :heavy_check_mark:                                                                        | N/A                                                                                       |                                                                                           |
| `name`                                                                                    | *string*                                                                                  | :heavy_minus_sign:                                                                        | O nome do modelo na Meta.                                                                 |                                                                                           |
| `language`                                                                                | *string*                                                                                  | :heavy_minus_sign:                                                                        | N/A                                                                                       | pt_BR                                                                                     |
| `parameters`                                                                              | Record<string, *string*>                                                                  | :heavy_minus_sign:                                                                        | Valores para os parâmetros do modelo, pelo nome, como `{{name}}`. Todos são obrigatórios. |                                                                                           |