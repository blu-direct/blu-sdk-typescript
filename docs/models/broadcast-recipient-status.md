# BroadcastRecipientStatus

`pending` ainda não foi enviada. `sending` está sendo enviada. `sent`,
`delivered` e `read` mostram até onde a mensagem chegou. `failed` falhou.
`skipped` foi pulada, como quando o contato pediu para não receber
mensagens. `not_sent` não foi enviada porque a campanha parou antes.
`unknown` não tem resultado, como nas campanhas `session` já iniciadas.


## Example Usage

```typescript
import { BroadcastRecipientStatus } from "@blu-direct/sdk/models";

let value: BroadcastRecipientStatus = "read";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"pending" | "sending" | "sent" | "delivered" | "read" | "failed" | "unknown" | "skipped" | "not_sent" | Unrecognized<string>
```