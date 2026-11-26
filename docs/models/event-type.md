# EventType

- `message.received`: chegou uma mensagem. `data.object` é a mensagem.

Também podem ser assinados, mas ainda não são enviados:
`message.updated`, `phone_number.connected`,
`phone_number.disconnected`, `broadcast.completed` e `broadcast.failed`.


## Example Usage

```typescript
import { EventType } from "@blu-direct/sdk/models";

let value: EventType = "phone_number.connected";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"message.received" | "message.updated" | "phone_number.connected" | "phone_number.disconnected" | "broadcast.completed" | "broadcast.failed" | Unrecognized<string>
```