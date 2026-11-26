# BroadcastRecipientsParams2

## Example Usage

```typescript
import { BroadcastRecipientsParams2 } from "@blu-direct/sdk/models";

let value: BroadcastRecipientsParams2 = {
  contact: "<value>",
};
```

## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `phone`                                                                            | *string*                                                                           | :heavy_minus_sign:                                                                 | Um número no formato E.164.                                                        |
| `contact`                                                                          | *string*                                                                           | :heavy_check_mark:                                                                 | Um contato com número, de um número que a chave pode usar.                         |
| `variables`                                                                        | Record<string, *string*>                                                           | :heavy_minus_sign:                                                                 | Os parâmetros do modelo para este destinatário, pelo nome. Todos são obrigatórios. |