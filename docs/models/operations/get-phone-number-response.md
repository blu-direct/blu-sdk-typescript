# GetPhoneNumberResponse

## Example Usage

```typescript
import { GetPhoneNumberResponse } from "@blu-direct/sdk/models/operations";

let value: GetPhoneNumberResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
    ],
    "key2": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    id: "pn_8f3aK1",
    object: "phone_number",
    name: "<value>",
    displayPhoneNumber: "+55 11 99999-8888",
    waId: "5511999998888",
    verifiedName: null,
    platformType: "cloud_api",
    status: "connecting",
    qualityRating: "GREEN",
    messagingLimit: "TIER_2K",
    canSend: "AVAILABLE",
    healthIssues: [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    alerts: {
      "key": {
        severity: "<value>",
        description: "meanwhile even hastily till",
      },
    },
    capabilities: {
      freeformMessaging: false,
      templates: true,
      groups: true,
    },
    agent: "<value>",
    flow: "<value>",
    operators: [
      "<value 1>",
    ],
    created: 1760190012,
  },
};
```

## Fields

| Field                                              | Type                                               | Required                                           | Description                                        |
| -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- |
| `headers`                                          | Record<string, *string*[]>                         | :heavy_check_mark:                                 | N/A                                                |
| `result`                                           | [models.PhoneNumber](../../models/phone-number.md) | :heavy_check_mark:                                 | N/A                                                |