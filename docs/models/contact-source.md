# ContactSource

`chat` veio de uma conversa, `csv` de uma importação e `phone` da agenda do celular.

## Example Usage

```typescript
import { ContactSource } from "@blu-direct/sdk/models";

let value: ContactSource = "phone";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"chat" | "csv" | "phone" | Unrecognized<string>
```