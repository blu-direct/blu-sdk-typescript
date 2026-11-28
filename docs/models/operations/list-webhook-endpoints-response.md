# ListWebhookEndpointsResponse

## Example Usage

```typescript
import { ListWebhookEndpointsResponse } from "@blu-direct/sdk/models/operations";

let value: ListWebhookEndpointsResponse = {
  headers: {},
  result: {
    object: "list",
    data: [
      {
        id: "we_3f9c0d2a1b4e5f6a7b8c9d0e",
        object: "webhook_endpoint",
        phoneNumber: "335-673-7479 x7207",
        url: "https://sturdy-electronics.net",
        enabledEvents: [
          "message.received",
        ],
        status: "enabled",
        description: "spirit nor excluding symbolise dull",
        secret: "whsec_7f2b…",
        apiVersion: "<value>",
        created: 1760190012,
      },
    ],
    hasMore: true,
    url: "/v1/chats",
  },
};
```

## Fields

| Field                                                               | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `headers`                                                           | Record<string, *string*[]>                                          | :heavy_check_mark:                                                  | N/A                                                                 |
| `result`                                                            | [models.WebhookEndpointList](../../models/webhook-endpoint-list.md) | :heavy_check_mark:                                                  | N/A                                                                 |