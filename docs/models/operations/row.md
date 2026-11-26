# Row

## Example Usage

```typescript
import { Row } from "@blu-direct/sdk/models/operations";

let value: Row = {
  phone: "(536) 904-1846 x071",
};
```

## Fields

| Field                                                                                                            | Type                                                                                                             | Required                                                                                                         | Description                                                                                                      |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `phone`                                                                                                          | *string*                                                                                                         | :heavy_check_mark:                                                                                               | O número no formato E.164 ou um `wa_id`.                                                                         |
| `name`                                                                                                           | *string*                                                                                                         | :heavy_minus_sign:                                                                                               | N/A                                                                                                              |
| `notes`                                                                                                          | *string*                                                                                                         | :heavy_minus_sign:                                                                                               | N/A                                                                                                              |
| `customFields`                                                                                                   | Record<string, *operations.CustomFields*>                                                                        | :heavy_minus_sign:                                                                                               | Valores por id de campo (`cf_`), como as células de uma planilha. O tipo do campo decide como cada valor é lido. |