# GetWebhookEndpointResponse

## Example Usage

```typescript
import { GetWebhookEndpointResponse } from "@blu-direct/sdk/models/operations";

let value: GetWebhookEndpointResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    id: "we_3f9c0d2a1b4e5f6a7b8c9d0e",
    object: "webhook_endpoint",
    phoneNumber: "(352) 299-9934 x50075",
    url: "https://awful-lid.net",
    enabledEvents: [
      "<value>",
    ],
    status: "enabled",
    description: null,
    secret: "whsec_7f2b…",
    apiVersion: "<value>",
    created: 1760190012,
  },
};
```

## Fields

| Field                                                      | Type                                                       | Required                                                   | Description                                                |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| `headers`                                                  | Record<string, *string*[]>                                 | :heavy_check_mark:                                         | N/A                                                        |
| `result`                                                   | [models.WebhookEndpoint](../../models/webhook-endpoint.md) | :heavy_check_mark:                                         | N/A                                                        |