# MessageStatus

`accepted`: a mensagem que você acabou de enviar foi aceita para envio.
`sent`: uma mensagem enviada pelo seu número. `received`: uma mensagem
recebida.


## Example Usage

```typescript
import { MessageStatus } from "@blu-direct/sdk/models";

let value: MessageStatus = "received";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"accepted" | "sent" | "received" | Unrecognized<string>
```