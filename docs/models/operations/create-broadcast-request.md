# CreateBroadcastRequest

## Example Usage

```typescript
import { CreateBroadcastRequest } from "@blu-direct/sdk/models/operations";

let value: CreateBroadcastRequest = {
  phoneNumber: "pn_8f3aK1",
  body: {
    template: "<value>",
    recipients: [],
  },
};
```

## Fields

| Field                                                                                             | Type                                                                                              | Required                                                                                          | Description                                                                                       | Example                                                                                           |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `phoneNumber`                                                                                     | *string*                                                                                          | :heavy_check_mark:                                                                                | N/A                                                                                               | pn_8f3aK1                                                                                         |
| `body`                                                                                            | [operations.CreateBroadcastRequestBody](../../models/operations/create-broadcast-request-body.md) | :heavy_check_mark:                                                                                | N/A                                                                                               |                                                                                                   |