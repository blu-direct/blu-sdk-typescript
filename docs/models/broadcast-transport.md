# BroadcastTransport

`official` envia pela API do WhatsApp Cloud; `session`, pelo WhatsApp conectado por QR code.

## Example Usage

```typescript
import { BroadcastTransport } from "@blu-direct/sdk/models";

let value: BroadcastTransport = "session";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"official" | "session" | Unrecognized<string>
```