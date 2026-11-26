# UpdatePipelineRequestBody

## Example Usage

```typescript
import { UpdatePipelineRequestBody } from "@blu-direct/sdk/models/operations";

let value: UpdatePipelineRequestBody = {
  conditions: [
    {
      field: "source",
      op: "set",
    },
  ],
};
```

## Fields

| Field                                                                                                                                      | Type                                                                                                                                       | Required                                                                                                                                   | Description                                                                                                                                |
| ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `phoneNumbers`                                                                                                                             | *string*[]                                                                                                                                 | :heavy_minus_sign:                                                                                                                         | Os números cujos contatos entram no funil. Vazio para todos os números;<br/>uma chave restrita a alguns números precisa informar ao menos um.<br/> |
| `conditions`                                                                                                                               | [models.PipelineCondition](../../models/pipeline-condition.md)[]                                                                           | :heavy_minus_sign:                                                                                                                         | Todas precisam ser cumpridas.                                                                                                              |
| `name`                                                                                                                                     | *string*                                                                                                                                   | :heavy_minus_sign:                                                                                                                         | N/A                                                                                                                                        |