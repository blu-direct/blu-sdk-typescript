# AgentMessageStatus

`pending` até o agente escrever e enviar; `sent` enviada; `skipped` o
agente não enviou (veja `skip_reason`); `failed` não foi possível enviar
(veja `failure_reason`).


## Example Usage

```typescript
import { AgentMessageStatus } from "@blu-direct/sdk/models";

let value: AgentMessageStatus = "failed";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"pending" | "sent" | "skipped" | "failed" | Unrecognized<string>
```