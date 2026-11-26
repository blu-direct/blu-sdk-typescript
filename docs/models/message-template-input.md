# MessageTemplateInput

## Example Usage

```typescript
import { MessageTemplateInput } from "@blu-direct/sdk/models";

let value: MessageTemplateInput = {
  id: "<id>",
};
```

## Fields

| Field                                                                                     | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `id`                                                                                      | *string*                                                                                  | :heavy_check_mark:                                                                        | N/A                                                                                       |
| `parameters`                                                                              | Record<string, *string*>                                                                  | :heavy_minus_sign:                                                                        | Valores para os parâmetros do modelo, pelo nome, como `{{name}}`. Todos são obrigatórios. |