# EventType

`message.received`: chegou uma mensagem. `data.object` é a mensagem.

## Example Usage

```typescript
import { EventType } from "@blu-direct/sdk/models";

let value: EventType = "message.received";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"message.received" | Unrecognized<string>
```