# CampaignRisk

## Example Usage

```typescript
import { CampaignRisk } from "@blu-direct/sdk/models";

let value: CampaignRisk = {
  object: "campaign_risk",
  phoneNumber: "766.778.6033 x7941",
  probability: 0.42,
  level: "low",
  recipients: 242252,
  safeRecipients: 367896,
  factors: [],
};
```

## Fields

| Field                                                                                                  | Type                                                                                                   | Required                                                                                               | Description                                                                                            | Example                                                                                                |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `object`                                                                                               | *"campaign_risk"*                                                                                      | :heavy_check_mark:                                                                                     | N/A                                                                                                    |                                                                                                        |
| `phoneNumber`                                                                                          | *string*                                                                                               | :heavy_check_mark:                                                                                     | N/A                                                                                                    |                                                                                                        |
| `probability`                                                                                          | *number*                                                                                               | :heavy_check_mark:                                                                                     | A chance de o número ser desconectado, de 0 a 1.                                                       | 0.42                                                                                                   |
| `level`                                                                                                | [models.Level](../models/level.md)                                                                     | :heavy_check_mark:                                                                                     | N/A                                                                                                    |                                                                                                        |
| `recipients`                                                                                           | *number*                                                                                               | :heavy_check_mark:                                                                                     | N/A                                                                                                    |                                                                                                        |
| `safeRecipients`                                                                                       | *number*                                                                                               | :heavy_check_mark:                                                                                     | Quantos destinatários o número aguenta mantendo o risco baixo. `0` quando até um envio já é arriscado. |                                                                                                        |
| `factors`                                                                                              | [models.CampaignRiskFactor](../models/campaign-risk-factor.md)[]                                       | :heavy_check_mark:                                                                                     | O que mais pesa na estimativa, do mais forte para o mais fraco.                                        |                                                                                                        |