# AgentMessageStatus

`sent` enviada; `skipped` o agente não enviou (veja `skip_reason`).


## Example Usage

```typescript
import { AgentMessageStatus } from "@blu-direct/sdk/models";

let value: AgentMessageStatus = "skipped";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"sent" | "skipped" | Unrecognized<string>
```