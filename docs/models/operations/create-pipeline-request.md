# CreatePipelineRequest

## Example Usage

```typescript
import { CreatePipelineRequest } from "@blu-direct/sdk/models/operations";

let value: CreatePipelineRequest = {
  name: "<value>",
  stages: [],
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
| `name`                                                                                                                                     | *string*                                                                                                                                   | :heavy_check_mark:                                                                                                                         | N/A                                                                                                                                        |
| `stages`                                                                                                                                   | [models.StageParams](../../models/stage-params.md)[]                                                                                       | :heavy_check_mark:                                                                                                                         | As etapas, na ordem.                                                                                                                       |
| `phoneNumbers`                                                                                                                             | *string*[]                                                                                                                                 | :heavy_minus_sign:                                                                                                                         | Os números cujos contatos entram no funil. Vazio para todos os números;<br/>uma chave restrita a alguns números precisa informar ao menos um.<br/> |
| `conditions`                                                                                                                               | [models.PipelineCondition](../../models/pipeline-condition.md)[]                                                                           | :heavy_minus_sign:                                                                                                                         | Todas precisam ser cumpridas.                                                                                                              |