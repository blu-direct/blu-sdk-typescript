# CostsData

## Example Usage

```typescript
import { CostsData } from "@blu-direct/sdk/models";

let value: CostsData = {
  start: 1760190012,
  end: 1760190012,
  phoneNumber: "394.308.3024 x80128",
  displayPhoneNumber: "<value>",
  category: "<value>",
  volume: 296005,
  cost: 4052.09,
};
```

## Fields

| Field                                                                                     | Type                                                                                      | Required                                                                                  | Description                                                                               | Example                                                                                   |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `start`                                                                                   | *number*                                                                                  | :heavy_check_mark:                                                                        | Horário Unix em segundos.                                                                 | 1760190012                                                                                |
| `end`                                                                                     | *number*                                                                                  | :heavy_check_mark:                                                                        | Horário Unix em segundos.                                                                 | 1760190012                                                                                |
| `phoneNumber`                                                                             | *string*                                                                                  | :heavy_check_mark:                                                                        | O seu número, quando a Meta informa um que está no blü.                                   |                                                                                           |
| `displayPhoneNumber`                                                                      | *string*                                                                                  | :heavy_check_mark:                                                                        | N/A                                                                                       |                                                                                           |
| `category`                                                                                | *string*                                                                                  | :heavy_check_mark:                                                                        | A categoria de preço da Meta, como `marketing`, `utility`, `authentication` ou `service`. |                                                                                           |
| `volume`                                                                                  | *number*                                                                                  | :heavy_check_mark:                                                                        | Quantas mensagens foram entregues. As gratuitas vêm em linhas com `cost` 0.               |                                                                                           |
| `cost`                                                                                    | *number*                                                                                  | :heavy_check_mark:                                                                        | O custo estimado pela tabela de preços da Meta, sem impostos, na moeda da conta.          |                                                                                           |