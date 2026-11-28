# BroadcastRecipientsParams

## Example Usage

```typescript
import { BroadcastRecipientsParams } from "@blu-direct/sdk/models";

let value: BroadcastRecipientsParams = {
  phone: "902-232-8721 x2402",
};
```

## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `phone`                                                                            | *string*                                                                           | :heavy_check_mark:                                                                 | Um número no formato E.164.                                                        |
| `variables`                                                                        | Record<string, *string*>                                                           | :heavy_minus_sign:                                                                 | Os parâmetros do modelo para este destinatário, pelo nome. Todos são obrigatórios. |