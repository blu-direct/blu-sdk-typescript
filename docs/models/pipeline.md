# Pipeline

## Example Usage

```typescript
import { Pipeline } from "@blu-direct/sdk/models";

let value: Pipeline = {
  id: "<id>",
  object: "pipeline",
  name: "<value>",
  phoneNumbers: [
    "<value 1>",
    "<value 2>",
  ],
  conditions: [
    {
      field: "source",
      op: "set",
    },
  ],
  stages: [],
  tags: [
    {
      id: "<id>",
      object: "tag",
      pipeline: "<value>",
      name: "<value>",
      color: null,
      position: 919900,
    },
  ],
  created: 1760190012,
};
```

## Fields

| Field                                                                                                                                      | Type                                                                                                                                       | Required                                                                                                                                   | Description                                                                                                                                | Example                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `id`                                                                                                                                       | *string*                                                                                                                                   | :heavy_check_mark:                                                                                                                         | N/A                                                                                                                                        |                                                                                                                                            |
| `object`                                                                                                                                   | *"pipeline"*                                                                                                                               | :heavy_check_mark:                                                                                                                         | N/A                                                                                                                                        |                                                                                                                                            |
| `name`                                                                                                                                     | *string*                                                                                                                                   | :heavy_check_mark:                                                                                                                         | N/A                                                                                                                                        |                                                                                                                                            |
| `phoneNumbers`                                                                                                                             | *string*[]                                                                                                                                 | :heavy_check_mark:                                                                                                                         | Os números cujos contatos entram no funil. Vazio para todos os números;<br/>uma chave restrita a alguns números precisa informar ao menos um.<br/> |                                                                                                                                            |
| `conditions`                                                                                                                               | [models.PipelineCondition](../models/pipeline-condition.md)[]                                                                              | :heavy_check_mark:                                                                                                                         | Todas precisam ser cumpridas.                                                                                                              |                                                                                                                                            |
| `stages`                                                                                                                                   | [models.Stage](../models/stage.md)[]                                                                                                       | :heavy_check_mark:                                                                                                                         | Na ordem do funil.                                                                                                                         |                                                                                                                                            |
| `tags`                                                                                                                                     | [models.Tag](../models/tag.md)[]                                                                                                           | :heavy_check_mark:                                                                                                                         | N/A                                                                                                                                        |                                                                                                                                            |
| `created`                                                                                                                                  | *number*                                                                                                                                   | :heavy_check_mark:                                                                                                                         | Horário Unix em segundos.                                                                                                                  | 1760190012                                                                                                                                 |