# MessageCreateParamsLocationMessage

## Example Usage

```typescript
import { MessageCreateParamsLocationMessage } from "@blu-direct/sdk/models";

let value: MessageCreateParamsLocationMessage = {
  type: "location",
  location: {
    latitude: 5896.91,
    longitude: 5687.89,
  },
};
```

## Fields

| Field                                                                             | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `type`                                                                            | *"location"*                                                                      | :heavy_check_mark:                                                                | N/A                                                                               |
| `location`                                                                        | [models.MessageCreateParamsLocation](../models/message-create-params-location.md) | :heavy_check_mark:                                                                | N/A                                                                               |
| `context`                                                                         | [models.MessageContext](../models/message-context.md)                             | :heavy_minus_sign:                                                                | N/A                                                                               |