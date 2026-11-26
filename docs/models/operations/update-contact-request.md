# UpdateContactRequest

## Example Usage

```typescript
import { UpdateContactRequest } from "@blu-direct/sdk/models/operations";

let value: UpdateContactRequest = {
  contact: "cont_0b6f9a52-6a1e-4c1f-9d55-2f0b7e4c8a11",
  body: {
    customFields: {
      "cf_7d1e2c34-0a6b-4f3e-9c1d-5b2a8e9f0c11": "Plano anual",
    },
  },
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   | Example                                                                                       |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `contact`                                                                                     | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           | cont_0b6f9a52-6a1e-4c1f-9d55-2f0b7e4c8a11                                                     |
| `body`                                                                                        | [operations.UpdateContactRequestBody](../../models/operations/update-contact-request-body.md) | :heavy_check_mark:                                                                            | N/A                                                                                           |                                                                                               |