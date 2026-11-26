# BroadcastRecipientsParams1

## Example Usage

```typescript
import { BroadcastRecipientsParams1 } from "@blu-direct/sdk/models";

let value: BroadcastRecipientsParams1 = {
  phone: "(843) 419-4879 x070",
};
```

## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `phone`                                                                            | *string*                                                                           | :heavy_check_mark:                                                                 | Um número no formato E.164.                                                        |
| `contact`                                                                          | *string*                                                                           | :heavy_minus_sign:                                                                 | Um contato com número, de um número que a chave pode usar.                         |
| `variables`                                                                        | Record<string, *string*>                                                           | :heavy_minus_sign:                                                                 | Os parâmetros do modelo para este destinatário, pelo nome. Todos são obrigatórios. |