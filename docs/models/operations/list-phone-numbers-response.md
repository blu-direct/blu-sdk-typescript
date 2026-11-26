# ListPhoneNumbersResponse

## Example Usage

```typescript
import { ListPhoneNumbersResponse } from "@blu-direct/sdk/models/operations";

let value: ListPhoneNumbersResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
    ],
  },
  result: {
    object: "list",
    data: [
      {
        id: "pn_8f3aK1",
        object: "phone_number",
        name: "<value>",
        displayPhoneNumber: "+55 11 99999-8888",
        waId: "5511999998888",
        verifiedName: "<value>",
        platformType: "cloud_api",
        status: "disconnected",
        qualityRating: "GREEN",
        messagingLimit: "TIER_2K",
        canSend: "BLOCKED",
        healthIssues: [],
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
          "<value 2>",
        ],
        created: 1760190012,
      },
    ],
    hasMore: false,
    url: "/v1/chats",
  },
};
```

## Fields

| Field                                                       | Type                                                        | Required                                                    | Description                                                 |
| ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- |
| `headers`                                                   | Record<string, *string*[]>                                  | :heavy_check_mark:                                          | N/A                                                         |
| `result`                                                    | [models.PhoneNumberList](../../models/phone-number-list.md) | :heavy_check_mark:                                          | N/A                                                         |