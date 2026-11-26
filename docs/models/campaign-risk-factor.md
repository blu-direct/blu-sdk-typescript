# CampaignRiskFactor

- `recipients`: destinatários demais para o número.
- `number_failed_before`: campanhas anteriores do número foram interrompidas.
- `last_campaign_failed`: a última campanha do número foi interrompida.
- `first_campaign`: é a primeira campanha do número.
- `organization_failures`: campanhas recentes da conta foram interrompidas.


## Example Usage

```typescript
import { CampaignRiskFactor } from "@blu-direct/sdk/models";

let value: CampaignRiskFactor = {
  code: "number_failed_before",
};
```

## Fields

| Field                                                                                       | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `code`                                                                                      | [models.Code](../models/code.md)                                                            | :heavy_check_mark:                                                                          | N/A                                                                                         |
| `recipients`                                                                                | *number*                                                                                    | :heavy_minus_sign:                                                                          | Em `recipients`.                                                                            |
| `safeRecipients`                                                                            | *number*                                                                                    | :heavy_minus_sign:                                                                          | Em `recipients`.                                                                            |
| `failed`                                                                                    | *number*                                                                                    | :heavy_minus_sign:                                                                          | Em `number_failed_before` e `organization_failures`, quantas campanhas foram interrompidas. |
| `campaigns`                                                                                 | *number*                                                                                    | :heavy_minus_sign:                                                                          | Em `number_failed_before` e `organization_failures`, quantas campanhas foram contadas.      |