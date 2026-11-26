# GetCampaignRiskResponse

## Example Usage

```typescript
import { GetCampaignRiskResponse } from "@blu-direct/sdk/models/operations";

let value: GetCampaignRiskResponse = {
  headers: {},
  result: {
    object: "campaign_risk",
    phoneNumber: "294-892-3533 x595",
    probability: 0.42,
    level: "high",
    recipients: 984779,
    safeRecipients: 222978,
    factors: [],
  },
};
```

## Fields

| Field                                                | Type                                                 | Required                                             | Description                                          |
| ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- |
| `headers`                                            | Record<string, *string*[]>                           | :heavy_check_mark:                                   | N/A                                                  |
| `result`                                             | [models.CampaignRisk](../../models/campaign-risk.md) | :heavy_check_mark:                                   | N/A                                                  |