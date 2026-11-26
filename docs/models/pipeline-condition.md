# PipelineCondition

Uma regra que o contato precisa cumprir para entrar no funil. `field` é
`source` ou o id de um campo personalizado (`cf_`); `op` depende do tipo:

- `source`: `in`, com uma lista de origens.
- `select`: `in`, com uma lista de opções, ou `set`.
- `text`: `contains` ou `set`.
- `number`: `eq`, `gt`, `gte`, `lt`, `lte` ou `set`.
- `date`: `before` ou `after`, com uma data `AAAA-MM-DD`, ou `set`.

`set` exige só que o campo tenha um valor, sem `value`.


## Example Usage

```typescript
import { PipelineCondition } from "@blu-direct/sdk/models";

let value: PipelineCondition = {
  field: "source",
  op: "lt",
};
```

## Fields

| Field                        | Type                         | Required                     | Description                  | Example                      |
| ---------------------------- | ---------------------------- | ---------------------------- | ---------------------------- | ---------------------------- |
| `field`                      | *string*                     | :heavy_check_mark:           | N/A                          | source                       |
| `op`                         | [models.Op](../models/op.md) | :heavy_check_mark:           | N/A                          |                              |
| `value`                      | *models.Value*               | :heavy_minus_sign:           | N/A                          |                              |