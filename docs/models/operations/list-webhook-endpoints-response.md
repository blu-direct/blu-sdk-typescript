# ListWebhookEndpointsResponse

## Example Usage

```typescript
import { ListWebhookEndpointsResponse } from "@blu-direct/sdk/models/operations";

let value: ListWebhookEndpointsResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
    "key1": [
      "<value 1>",
    ],
    "key2": [
      "<value 1>",
      "<value 2>",
    ],
  },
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
        status: "disabled",
        description:
          "normal justly observe pushy fast tentacle sandbar wherever",
        secret: "whsec_7f2b…",
        apiVersion: "<value>",
        created: 1760190012,
      },
    ],
    hasMore: false,
    url: "/v1/chats",
  },
};
```

## Fields

| Field                                                               | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `headers`                                                           | Record<string, *string*[]>                                          | :heavy_check_mark:                                                  | N/A                                                                 |
| `result`                                                            | [models.WebhookEndpointList](../../models/webhook-endpoint-list.md) | :heavy_check_mark:                                                  | N/A                                                                 |