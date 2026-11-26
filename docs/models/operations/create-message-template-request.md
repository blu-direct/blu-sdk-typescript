# CreateMessageTemplateRequest

## Example Usage

```typescript
import { CreateMessageTemplateRequest } from "@blu-direct/sdk/models/operations";

let value: CreateMessageTemplateRequest = {
  phoneNumber: "pn_8f3aK1",
  body: {
    name: "<value>",
    category: "marketing",
    body: "Oi {{name}}, sua consulta é amanhã às 14h.",
  },
};
```

## Fields

| Field                                                                                                          | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    | Example                                                                                                        |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `phoneNumber`                                                                                                  | *string*                                                                                                       | :heavy_check_mark:                                                                                             | N/A                                                                                                            | pn_8f3aK1                                                                                                      |
| `body`                                                                                                         | [operations.CreateMessageTemplateRequestBody](../../models/operations/create-message-template-request-body.md) | :heavy_check_mark:                                                                                             | N/A                                                                                                            |                                                                                                                |