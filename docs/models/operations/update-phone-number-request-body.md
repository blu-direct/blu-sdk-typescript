# UpdatePhoneNumberRequestBody

## Example Usage

```typescript
import { UpdatePhoneNumberRequestBody } from "@blu-direct/sdk/models/operations";

let value: UpdatePhoneNumberRequestBody = {};
```

## Fields

| Field                                                                                                | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `name`                                                                                               | *string*                                                                                             | :heavy_minus_sign:                                                                                   | N/A                                                                                                  |
| `agent`                                                                                              | *string*                                                                                             | :heavy_minus_sign:                                                                                   | O agente que responde às conversas deste número, ou `null` para desvinculá-lo.                       |
| `flow`                                                                                               | *string*                                                                                             | :heavy_minus_sign:                                                                                   | O fluxo que roda neste número, ou `null` para desvinculá-lo.                                         |
| `operators`                                                                                          | *string*[]                                                                                           | :heavy_minus_sign:                                                                                   | Os membros da conta que atendem as conversas deste número, pelos ids deles. Substitui a lista atual. |