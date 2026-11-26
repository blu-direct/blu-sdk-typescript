# MessageTemplateStatus

O status da análise da Meta. Só modelos `approved` podem ser enviados.

## Example Usage

```typescript
import { MessageTemplateStatus } from "@blu-direct/sdk/models";

let value: MessageTemplateStatus = "rejected";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"pending" | "approved" | "rejected" | "paused" | "disabled" | Unrecognized<string>
```