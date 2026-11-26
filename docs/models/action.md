# Action

## Example Usage

```typescript
import { Action } from "@blu-direct/sdk/models";

let value: Action = {
  tool: "<value>",
  input: "<value>",
  webhook: "<value>",
};
```

## Fields

| Field                                                          | Type                                                           | Required                                                       | Description                                                    |
| -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- |
| `tool`                                                         | *string*                                                       | :heavy_check_mark:                                             | N/A                                                            |
| `input`                                                        | *any*                                                          | :heavy_check_mark:                                             | O que o agente passaria para a ferramenta.                     |
| `webhook`                                                      | *string*                                                       | :heavy_check_mark:                                             | O nome do webhook, quando a ferramenta é um webhook do agente. |