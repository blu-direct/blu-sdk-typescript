# PhoneNumberStatus

`connecting` está conectando ou reconectando. `connected` pode enviar e
receber. `disconnected` precisa ser conectado de novo no painel.


## Example Usage

```typescript
import { PhoneNumberStatus } from "@blu-direct/sdk/models";

let value: PhoneNumberStatus = "disconnected";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"connecting" | "connected" | "disconnected" | Unrecognized<string>
```