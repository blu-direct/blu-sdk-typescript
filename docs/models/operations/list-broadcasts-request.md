# ListBroadcastsRequest

## Example Usage

```typescript
import { ListBroadcastsRequest } from "@blu-direct/sdk/models/operations";

let value: ListBroadcastsRequest = {};
```

## Fields

| Field                                                                                        | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `limit`                                                                                      | *number*                                                                                     | :heavy_minus_sign:                                                                           | Quantos objetos devolver.                                                                    |
| `startingAfter`                                                                              | *string*                                                                                     | :heavy_minus_sign:                                                                           | O id de um objeto. Devolve a página depois dele.                                             |
| `endingBefore`                                                                               | *string*                                                                                     | :heavy_minus_sign:                                                                           | O id de um objeto. Devolve a página antes dele.                                              |
| `phoneNumber`                                                                                | *string*[]                                                                                   | :heavy_minus_sign:                                                                           | Só os deste número. Repita para vários, como `phone_number=pn_a&phone_number=pn_b`.          |
| `status`                                                                                     | [models.BroadcastStatus](../../models/broadcast-status.md)[]                                 | :heavy_minus_sign:                                                                           | Repita para vários.                                                                          |
| `transport`                                                                                  | [models.BroadcastTransport](../../models/broadcast-transport.md)                             | :heavy_minus_sign:                                                                           | `official` envia pela API do WhatsApp Cloud; `session`, pelo WhatsApp conectado por QR code. |