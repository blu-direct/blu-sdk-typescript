# BroadcastStatus

`draft` ainda pode mudar. `sending` está enviando. `completed` terminou.
`failed` parou antes de terminar. `canceled` foi cancelada antes de começar.


## Example Usage

```typescript
import { BroadcastStatus } from "@blu-direct/sdk/models";

let value: BroadcastStatus = "canceled";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"draft" | "sending" | "completed" | "failed" | "canceled" | Unrecognized<string>
```