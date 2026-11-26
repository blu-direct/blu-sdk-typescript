# CreateWebhookEndpointRequest

## Example Usage

```typescript
import { CreateWebhookEndpointRequest } from "@blu-direct/sdk/models/operations";

let value: CreateWebhookEndpointRequest = {
  phoneNumber: "pn_8f3aK1",
  body: {
    url: "https://example.com/blu/webhooks",
    enabledEvents: [
      "broadcast.completed",
    ],
  },
};
```

## Fields

| Field                                                                                                          | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    | Example                                                                                                        |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `phoneNumber`                                                                                                  | *string*                                                                                                       | :heavy_check_mark:                                                                                             | N/A                                                                                                            | pn_8f3aK1                                                                                                      |
| `body`                                                                                                         | [operations.CreateWebhookEndpointRequestBody](../../models/operations/create-webhook-endpoint-request-body.md) | :heavy_check_mark:                                                                                             | N/A                                                                                                            |                                                                                                                |